# Extras: Data Analysis

<p align="center"><img src="images/preview.png" alt="Correlation matrix of the features, and k-means clustering of the events" width="760"></p>

A short example of exploratory data analysis on real data: 10,000 events with two electrons recorded by the CMS experiment at the LHC (CMS open data), most of them from decays of Z bosons.

## What you will learn

- Loading and inspecting data with pandas, and visualizing it with seaborn
- Principal component analysis and why the scale of the features matters
- Correlations between features
- Clustering with k-means

## Notebooks

| Notebook | Contents | Run |
|----------|----------|:---:|
| [Data Analysis Example.ipynb](Data%20Analysis%20Example.ipynb) | Exploratory data analysis, PCA, and clustering of the Zee dataset. | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ruehlef/PHYS4606_Spring2027/blob/main/extras/Data%20Analysis%20Example.ipynb) |

> **Note.** The dataset `Zee.csv` is in this folder. In Google Colab, upload it to the session first (Files panel on the left).

**Reading:** the scikit-learn documentation on [PCA](https://scikit-learn.org/stable/modules/decomposition.html#pca) and [k-means](https://scikit-learn.org/stable/modules/clustering.html#k-means)

[Back to the overview](../README.md)
