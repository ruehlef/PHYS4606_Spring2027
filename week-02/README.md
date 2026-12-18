# Week 2: Tensors and Automatic Differentiation

<p align="center"><img src="images/preview.png" alt="A rotated orthonormal basis" width="420"></p>

We turn the tensor calculus from the lecture into code. JAX computes derivatives of arbitrary Python functions exactly (automatic differentiation), which lets us check transformation laws numerically.

## What you will learn

- Numerical differentiation with finite differences
- Rotation matrices and coordinate transformations of vectors
- Jacobians with `jax.grad`, `jax.jacfwd`, and `jax.jacrev`, and when to use forward or reverse mode
- How contravariant and covariant vectors (such as gradients) transform
- Inner products, outer products, and general tensor contractions with `einsum`

## Notebooks

| Notebook | Contents | Run |
|----------|----------|:---:|
| [Week 2 - Tensors.ipynb](Week%202%20-%20Tensors.ipynb) | Numerical derivatives, tensors, and transformation laws with JAX. | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ruehlef/PHYS4606_Spring2027/blob/main/week-02/Week%202%20-%20Tensors.ipynb) |

**Reading:** Lecture notes, Chapter 1; Arfken, Weber, and Harris, Sections 4.1-4.5

[Back to the overview](../README.md)
