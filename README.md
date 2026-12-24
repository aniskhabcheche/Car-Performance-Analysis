# Car Performance Analysis: PCA and Clustering

## Overview

This project uses data mining techniques to explore a dataset of 475 cars described by technical features such as engine size, power, torque, weight and top speed. The goal is to find patterns and groups among cars, including which ones behave like sports cars.

## Theoretical Study

- Data preprocessing and logarithmic transformations.
- Principal Component Analysis (PCA).
- K-Means, K-Medoids and Gaussian Mixture clustering.
- Elbow method and silhouette score.
- t-SNE, UMAP and Self-Organizing Maps (SOM).

## Practical Implementation

- Summary statistics, density plots and correlation analysis.
- Classification of cars into sports, doubtful and non-sports categories.
- Feature engineering, Q-Q plots and data standardization.
- Dimensionality reduction with PCA.
- Clustering on the standardized data and principal components.
- Low-dimensional visualization with t-SNE, UMAP and SOM.

## Technologies Used

- Python
- Pandas, NumPy and SciPy
- Scikit-learn and Scikit-learn-extra
- UMAP-learn and MiniSom
- Matplotlib and Seaborn
- Jupyter Notebook

## Key Results

- Categories: 72 sports cars, 131 doubtful and 272 non-sports cars.
- The first two principal components explain 92.5% of the variance.
- K-Means used 3 clusters, containing 32, 234 and 209 cars.
- Global silhouette score: 0.37, indicating moderate cluster separation.

## Repository Contents

- `car_data.csv`: Car dataset.
- `car_analysis.ipynb`: Notebook with the code, visualizations and interpretations.
- `car_analysis.pdf`: PDF version of the notebook.

## Author

- Anis Khabcheche

National Higher School of Mathematics, Algeria
