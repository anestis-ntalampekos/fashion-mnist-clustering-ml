# Fashion-MNIST Clustering Analysis

This project explores clustering performance on the Fashion-MNIST dataset using different dimensionality reduction techniques and clustering algorithms.

The goal is to evaluate how dimensionality reduction affects clustering quality in high-dimensional image data.

## Dataset
The project uses the **Fashion-MNIST** dataset provided by TensorFlow.

- 70,000 grayscale images
- 10 clothing categories
- Image size: 28x28 pixels

The dataset is automatically downloaded through:
tf.keras.datasets.fashion_mnist

## Methods Used

### Dimensionality Reduction
- PCA (Principal Component Analysis)
- Stacked Autoencoder
- UMAP

### Clustering Algorithms
- MiniBatch K-Means
- DBSCAN
- Agglomerative Clustering

### Evaluation Metrics
- Calinski–Harabasz Index
- Davies–Bouldin Index
- Silhouette Score
- Adjusted Rand Index (ARI)

## Workflow
1. Data preprocessing and normalization
2. Dimensionality reduction
3. Clustering
4. Evaluation of clustering performance
5. Visualization of clustering results

## Technologies
- Python
- TensorFlow / Keras
- Scikit-learn
- UMAP
- NumPy / Pandas
- Matplotlib

## Notes
The project was originally implemented in **Google Colab**