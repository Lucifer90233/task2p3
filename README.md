# Project 3: Correlation Heatmap & Pairwise Relationships

This project analyzes the `10000 Sales Records.csv` dataset to compute Pearson correlations between numeric features, visualize the data, and summarize key relationships.

## Features
* **Pearson Correlation:** Computes the correlation matrix for all numeric columns.
* **Heatmap Visualization:** Generates a masked, annotated correlation heatmap using Seaborn.
* **Pairwise Relationships:** Creates pairplots/scatter matrices for the top numeric variables.
* **Relationship Summary:** Extracts and prints the top 5 strongest positive and negative correlations.

## Prerequisites
Make sure you have the required Python libraries installed:
```bash
pip install pandas numpy seaborn matplotlib
