We would like to be able to perform operations on mathematical functions.

 - Derivative
 - Inverse

We are looking for a general syntax and architecture for this.
It is especially challenging for functions with multiple inputs and/or outputs.

## Positional arguments

`jax.grad` takes a 'positional' argument to determine on which dimensions it's taking the derivative.

https://jax.readthedocs.io/en/latest/_autosummary/jax.grad.html

## Labeled arguments

The `xarray` based tools have labeled dimensions, and these could be used instead of positional (ordered) arguments.