This wiki page is for analysis of Python libraries for representing and manipulating probability distributions, and comparing them with anticipated HARK requirements.

## Libraries

This is a list of Python libraries that represent probability distributions.

* [scipy.stats](https://docs.scipy.org/doc/scipy/reference/stats.html)
* [PyMC3](https://docs.pymc.io/en/v3/api/distributions.html) - Probabilistic programming
* [TensorFlow Probability](https://www.tensorflow.org/probability)
* [dolo.py](https://github.com/EconForge/dolo.py/blob/master/dolo/numeric/distribution.py)
* [SymPy](https://docs.sympy.org/latest/modules/stats.html)
* [pgmpy](https://pgmpy.org/index.html)
 
## Features

This is a list of features we want for our representation of distributions in HARK.

* **Discretization**. A flexible way of discretizing a continuous distribution. The resulting discretized object should know (reference) its original continuous distribution as well as its discretization method and parameters. [#1091](https://github.com/econ-ark/HARK/issues/1091)
* **Exact match sampling**. An alternative way of drawing from a distribution. Rather than sample all N points from the distribution IID, instead enforce that the histogram of the N drawn points matches the probability density function of the discretized distribution exactly. This 'exact match sample' will have the same mean as the original distribution, but a lower variance. See [#937](https://github.com/econ-ark/HARK/issues/937)
* **Expectation calculation**. We have some code in HARK for computing expectations, but it would be even better if this were provided by a library. Chris has some ideas about the best syntax for computing expectations.
* **Marginal distributions from multivariate**. For multivariate distributions, the ability to get the marginal distribution factored out. See [#1114](https://github.com/econ-ark/HARK/issues/1114)
* **Markov processes**. Some models depend on representations of Markov processes, which are essentially conditional probability distributions. Ideally, this would be an extension of the Distribution representation. See [#928](https://github.com/econ-ark/HARK/issues/928)