<div align="center">

# PHYS 4606: Mathematical and Computational Methods for Physics

**Northeastern University &middot; Spring 2027 &middot; Prof. Fabian Ruehle**

[![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![JAX](https://img.shields.io/badge/JAX-0.12-4285F4)](https://docs.jax.dev/)
[![Mathematica](https://img.shields.io/badge/Mathematica-15-DD1100?logo=wolframmathematica&logoColor=white)](https://www.wolfram.com/mathematica/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

<img src="images/banner.png" alt="Gradient descent, the heat equation, a complex function, and a Fourier series" width="100%">

</div>

This repository contains the Jupyter and Mathematica notebooks for PHYS 4606. They accompany the lectures and the lecture notes and show how the methods from class work in practice: from tensors and automatic differentiation over numerical solvers for ODEs and PDEs to complex analysis, Monte Carlo integration, and Fourier series. Lecture notes, homework, and announcements are posted on Canvas.

## Contents

| Week | Topic | What is in the folder |
|:----:|-------|-----------------------|
| [**1**](week-01/) | Introduction to Python and Mathematica | Data types, loops, functions, classes, and errors in Python; the same basics, plotting, and symbolic calculus in Mathematica |
| [**2**](week-02/) | Tensors and automatic differentiation | Numerical derivatives, tensor manipulations with `einsum`, Jacobians and the transformation of vectors with JAX |
| [**3**](week-03/) | Optimization, root finding, and least squares | Gradient descent, Newton's method, least-squares fits, overfitting, and a first neural network; starter code for Homework 3 |
| [**4**](week-04/) | Convolutional neural networks | Classifying galaxy images with a convolutional neural network in Flax |
| [**5**](week-05/) | Numerical ODE solvers and special functions | Euler and Runge-Kutta methods, stiff equations, adaptive step sizes, a neural-network ODE solver; Legendre, Bessel, Hermite, and other special functions |
| [**7**](week-07/) | Boundary value problems and PDEs | Higher-order ODEs, the shooting method, and finite differences for the heat equation |
| [**11**](week-11/) | Complex analysis and Monte Carlo integration | Contour integrals and the residue theorem in Mathematica; random numbers, rejection sampling, the Metropolis algorithm, and Monte Carlo integration |
| [**13**](week-13/) | Fourier series | Fourier coefficients and partial sums of the sawtooth wave |
| [**Extras**](extras/) | Data analysis | Exploring a particle physics dataset with pandas, principal component analysis, and clustering |
| [**Practice**](coding-practice/) | Coding practice | Solutions to the practice coding exercises for the midterm |

Weeks without notebooks are pen-and-paper weeks; the folder numbers match the notebooks referenced in the syllabus.

## Getting started

### Mathematica

Northeastern students get a free Mathematica license. To install it, follow [these instructions](https://service.northeastern.edu/tech?id=kb_article_view&sysparm_article=KB0012562&sys_kb_id=ff8b3ef6874771d43b170e96cebb3518&spa=1).

### Python

We recommend Python 3.13 in a virtual environment. Open a terminal in the folder of this repository and run:

<table>
<tr><th>macOS and Linux</th><th>Windows (PowerShell)</th></tr>
<tr>
<td>

```bash
python3 -m venv ~/venv-phys4606
source ~/venv-phys4606/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
jupyter lab
```

</td>
<td>

```powershell
winget install Python.Python.3.13
py -3.13 -m venv venv-phys4606
.\venv-phys4606\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
jupyter lab
```

</td>
</tr>
</table>

You only need to create the environment and install the packages once. Afterwards, activate the environment (second line) and start `jupyter lab` whenever you want to work on the notebooks.

**No installation:** every Python notebook also opens in [Google Colab](https://colab.research.google.com/) (requires a Google account). Use the *Open in Colab* buttons in the week folders.

### Tested versions

The notebooks were last run with these versions:

| Python | NumPy | SciPy | JAX | Flax | Optax | Matplotlib | pandas | scikit-learn | Mathematica |
|:------:|:-----:|:-----:|:---:|:----:|:-----:|:----------:|:------:|:------------:|:-----------:|
| 3.13 | 2.4 | 1.17 | 0.12 | 0.12 | 0.2 | 3.10 | 3.0 | 1.9 | 15.0 |

## Repository structure

```
PHYS4606_Spring2027/
├── week-01/          Introduction to Python and Mathematica
├── week-02/          Tensors and automatic differentiation
├── week-03/          Optimization, root finding, least squares (+ Homework 3 starter code)
├── week-04/          Convolutional neural networks
├── week-05/          Numerical ODE solvers and special functions
├── week-07/          Boundary value problems and PDEs
├── week-11/          Complex analysis and Monte Carlo integration
├── week-13/          Fourier series
├── extras/           Data analysis example (with the dataset Zee.csv)
├── coding-practice/  Practice coding exercises for the midterm
└── requirements.txt  Python packages
```

Each folder has its own README with a short summary of the notebooks.

## License

The material in this repository is available under the [MIT License](LICENSE).
