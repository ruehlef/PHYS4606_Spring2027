# Week 11: Complex Analysis and Monte Carlo Integration

<p align="center"><img src="images/complex_analysis.png" alt="The function 1/z in Mathematica, with a closed contour around its pole" width="760"></p>

<p align="center"><img src="images/monte_carlo.png" alt="Rejection sampling on the unit disk, and a Gaussian sampled with the Metropolis algorithm" width="760"></p>

We let Mathematica compute contour integrals to see Cauchy's theorem and the residue theorem at work. In Python, we then turn to numerical integration and random numbers, which leads to Monte Carlo methods.

## What you will learn

- Contour integrals along open and closed paths with `ContourIntegrate`
- Cauchy's integral theorem, residues, and what goes wrong for non-analytic functions
- Riemann sums, the trapezoidal rule, and Simpson's rule
- Pseudo-random numbers, sampling from distributions, rejection sampling, and the Metropolis algorithm
- Monte Carlo integration and why its error decreases as one over the square root of the number of points

## Notebooks

| Notebook | Contents | Run |
|----------|----------|:---:|
| [Week 11 - Complex Analysis.nb](Week%2011%20-%20Complex%20Analysis.nb) | Contour integrals and visualizations of complex functions in Mathematica. | Mathematica |
| [Point Sampling and Monte Carlo.ipynb](Point%20Sampling%20and%20Monte%20Carlo.ipynb) | Numerical integration, random sampling, and Monte Carlo integration. | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ruehlef/PHYS4606_Spring2027/blob/main/week-11/Point%20Sampling%20and%20Monte%20Carlo.ipynb) |

**Reading:** Lecture notes, Chapter 6; Arfken, Weber, and Harris, Sections 11.3-11.7

[Back to the overview](../README.md)
