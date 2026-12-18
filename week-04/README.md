# Week 4: Convolutional Neural Networks

<p align="center"><img src="images/preview.png" alt="Galaxy images from the Galaxy Zoo dataset with their labels" width="760"></p>

Convolutional neural networks are the workhorse of image recognition. We build one with Flax, a neural network library on top of JAX, and train it to classify galaxy images from the Galaxy Zoo project.

## What you will learn

- How convolutional and pooling layers work
- Defining and training a network with Flax and the Adam optimizer from Optax
- Why class imbalance matters when you judge the accuracy of a classifier
- Looking inside a trained network: the outputs and filters of the first layer

## Notebooks

| Notebook | Contents | Run |
|----------|----------|:---:|
| [Week 4 - Convolutional Neural Networks.ipynb](Week%204%20-%20Convolutional%20Neural%20Networks.ipynb) | A convolutional neural network for galaxy classification. | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ruehlef/PHYS4606_Spring2027/blob/main/week-04/Week%204%20-%20Convolutional%20Neural%20Networks.ipynb) |

## Data

The notebook downloads the data itself the first time you run it (a few minutes; the label table is 20 MB and the images take about 16 MB on disk) and stores it in the folder `GalaxyZoo`:

- **Labels:** the first 5,000 galaxies of Table 2 of the [Galaxy Zoo 1 data release](https://data.galaxyzoo.org) ([`GalaxyZoo1_DR_table2.csv.gz`](https://galaxy-zoo-1.s3.amazonaws.com/GalaxyZoo1_DR_table2.csv.gz)). Only the flags `SPIRAL`, `ELLIPTICAL`, and `UNCERTAIN` are used.
- **Images:** 120x120 pixel color images (0.2 arcsec per pixel) from the [SDSS image cutout service](https://skyserver.sdss.org/dr19/en/help/docs/api.aspx#imgcutout), one per galaxy.

The Galaxy Zoo team asks to cite [Lintott et al. 2008](https://ui.adsabs.harvard.edu/abs/2008MNRAS.389.1179L) and [Lintott et al. 2011](https://ui.adsabs.harvard.edu/abs/2011MNRAS.410..166L) when using the classifications; the images are courtesy of the [Sloan Digital Sky Survey](https://www.sdss.org).

**Reading:** Arfken, Weber, and Harris, Section 4.7 and the lecture on neural networks

[Back to the overview](../README.md)
