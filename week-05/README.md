# Week 5: Numerical ODE Solvers and Special Functions

<p align="center"><img src="images/ode_solvers.png" alt="Explicit and implicit Euler for a stiff equation, and an adaptive Runge-Kutta method" width="760"></p>

<p align="center"><img src="images/special_functions.png" alt="Legendre polynomials and Bessel functions" width="760"></p>

Most differential equations have no closed-form solution, so we solve them numerically. Using the parachutist from the lecture as a running example, we build up from the simplest method to adaptive Runge-Kutta schemes. The second notebook is a reference for the special functions that solve the most important ODEs of physics.

## What you will learn

- The Euler method and the classic fourth-order Runge-Kutta method (RK4)
- Implicit methods and why stiff equations need them
- Butcher tableaux, consistency, and adaptive step-size control
- How to solve an ODE by training a neural network on the equation itself
- Hypergeometric, Legendre, Chebyshev, confluent hypergeometric, Bessel, Laguerre, and Hermite functions: their ODEs, singular points, series, orthogonality, and generating functions

## Notebooks

| Notebook | Contents | Run |
|----------|----------|:---:|
| [Week 5 - First order ODE solvers.ipynb](Week%205%20-%20First%20order%20ODE%20solvers.ipynb) | Numerical methods for first-order ODEs, from Euler to adaptive Runge-Kutta and neural networks. | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ruehlef/PHYS4606_Spring2027/blob/main/week-05/Week%205%20-%20First%20order%20ODE%20solvers.ipynb) |
| [Chapter 3 - Special Functions.nb](Chapter%203%20-%20Special%20Functions.nb) | Reference notebook on special functions, with plots and checks of their properties. | Mathematica |

**Reading:** Lecture notes, Chapters 2 and 3; Arfken, Weber, and Harris, Sections 7.2-7.4, 14.1-14.2, 15, and 18.1-18.6

[Back to the overview](../README.md)
