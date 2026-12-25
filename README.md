# News Posts Clustering

A small unsupervised learning project using the 20 Newsgroups dataset.

## Overview

In this project, I experiment with different methods to group news posts based on their content, without using the original topic labels during training.

I use four categories from the 20 Newsgroups dataset:
- Computer Graphics
- Rec Sport Hockey
- Science Space
- Talk Politics Mideast

## Methods

- **TF-IDF:** Text representation
- **TruncatedSVD:** Dimensionality reduction
- **KMeans:** Clustering
- **Hierarchical Clustering:** Exploring document relationships
- **t-SNE:** Visualizing high-dimensional data
- **NMF:** Topic modeling
- **Cosine Similarity:** Finding similar posts

## Libraries

Python, Pandas, NumPy, Matplotlib, Scikit-learn and SciPy.

## Dataset

20 Newsgroups dataset, available through Scikit-learn.

## How to run

```
pip install -r requirements.txt
jupyter notebook news_explorer.ipynb
```

The data is downloaded on the first run.

## Goal

The goal was to practice unsupervised learning techniques on text data and explore how different methods perform and how their results can be interpreted.

## Results

KMeans recovered most of the topic structure, and NMF gave word lists that are easy to interpret.
