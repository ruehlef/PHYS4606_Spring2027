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
| [**Practice**](coding-practice/) | Coding practice | Solutions to the practice coding exercises |

Weeks without notebooks are pen-and-paper weeks; the folder numbers match the notebooks referenced in the syllabus.

## Getting started

### Mathematica

Northeastern students get a free Mathematica license. To install it, follow [these instructions](https://service.northeastern.edu/tech?id=kb_article_view&sysparm_article=KB0012562&sys_kb_id=ff8b3ef6874771d43b170e96cebb3518&spa=1).

### VS Code and Claude Code

[VS Code](https://code.visualstudio.com/) is a free code editor for Windows, macOS, and Linux. [Download it here](https://code.visualstudio.com/download). Besides editing code, it can run the Jupyter notebooks of this course directly, as an alternative to JupyterLab.

Claude Code is an AI coding assistant that runs inside VS Code. To add it:

1. In VS Code, open the Extensions view (<kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>X</kbd> on macOS, <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>X</kbd> on Windows and Linux).
2. Search for **Claude Code** and install **Claude Code for VS Code** by Anthropic ([Marketplace page](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code)). The extension brings everything it needs; there is nothing else to install.
3. Open any file and click the Claude icon (an orange starburst) at the top right of the editor.
4. When asked to sign in, choose **Claude.ai subscription** and log in with your Northeastern account in the browser window that opens. Your Northeastern Claude subscription covers Claude Code.

> [!TIP]
> Claude Code can do the Python setup below for you. Open the folder of this repository in VS Code (*File > Open Folder*), open Claude Code, and ask, for example: *"Set up a Python 3.13 virtual environment for this repository as described in the README, install the packages from requirements.txt, and make the environment available as a Jupyter kernel in VS Code."*

Claude Code is a great help with installing software, fixing errors, and understanding code. For homework, the AI policy in the syllabus applies.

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

## License

The material in this repository is available under the [MIT License](LICENSE).
