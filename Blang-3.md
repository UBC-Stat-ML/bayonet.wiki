## Summary

Design decisions and planning for Blang 3.


## Goals

- Program syntax and semantics close to BUGS
- Fix issues with JAGS/Stan that arise in teaching
  - Auto-initialization via annealing
  - Need custom distributions
  - Need automatic treatment of discrete variables
- Platform to disseminate new MCMC/SMC algorithms
  - Split-merge for clustering
  - Tree moves (branches resampling?, prune-regraft?, DC?, SMC?)
  - CTMC moves
  - Rejfree GMRF moves
  
  
## Relation with Blang 2  
  
- Maintain key features from Blang 2
  - Factor composition
  - Easy creation of factors and samplers
  - Open type system for variables
- Fix limitations of Blang 2
  - Add for-loop support
  - Make it easier to have transformed input parameters
  - More flexible over what is observed/not observed
  - Easier to customize experiments (move sets, monitoring options, command line options for init/observed values for variables, reading csv, etc)
  - More automated testing
  
  
## Main components

### Factors

The first graphical model concept related to Blang is that of a Factor Graph. In Blang, a ``Factor`` represents a real-valued function of some variables, say f(x, y, z)=p(x|y,z) for example. Since the arguments of this function will often themselves be functions of other variables, f(g(v, w), y, z) for example, at run-time, the fields of the implementation of this interface will be analyzed by Java Reflection to find all the variables that the factor depends on. 

Concretely, the key interface is:

```java
/**
 * A real valued function. The inputs are assumed by default to be the objects 
 * accessible by the implementation (but annotations and custom type hooks can 
 * be used to modify that default behavior). 
 */
public interface Factor {
  /**
   * Value of the factor in log scale, up to a normalization that do not depend 
   * on all the variables (in the case of a generative distribution, both the realization
   * and the parameters).
   */
  public double computeLogDensity();
}
```

A secondary concept is that of a generative process. This relates to a second graphical model concepts called a Directed Graphical Model. This consists in a partial order over simulation steps that provide another representation of a joint distribution. In Blang, this alternate view is used for testing purposes and to help assess statistical properties of estimators.

The key interface is 

```java
public interface GenerativeStep {
  public void generate();
}
```

An example of what a factor implementation looks like:

```java
public class Exponential implements Factor, GenerativeStep, ContainsChildrenFactors {

  public static interface ExponentialParams {
    public double getRate();
  }
  
  public final ExponentialParams params;
  public final Real realization;
  
  /**
   * This annotation links this constructor with the DSL presented in the next section.
   */
  @FactorDefaultConstructor
  public Exponential(@Realization Real realization, @Parameters ExponentialParams params){
    this.inputs = inputs;
    this.realization = realization;
  }
  
  public double computeLogDensity() {
    double x = realization.get();
    double rate = params.getRate();
    return Math.log(rate) - rate * x;
  }
  public void generate() {
    double rate = params.getRate();
    double sample = // sampling algorithm
    realization.set(sample);
  }
  public List<Factor> childrenFactors() {
    // additional factors to encode support restrictions
    // these are provided separately to help MCMC algorithms use better/more informed 
    // proposals
  }
}
```

Note that for an undirected model, we would simply have:

```java
public class Ising implements Factor {

  public static interface IsingInputs {
    public int getState(int i, int j);
  }
  
  public final IsingInputs inputs;
  
  @FactorDefaultConstructor
  public Exponential(@Inputs ExponentialInputs inputs){
    this.inputs = inputs;
  }
  
  public double computeLogDensity() {
    // ...
  }
}
```

### Models

Building a model consists in defining several factors linked via their arguments (variables). 