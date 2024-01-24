# Exploring High-Dimensional Data with UMAP, t-SNE, and HDBSCAN

## Introduction

High-dimensional data exploration can help uncover patterns and structures that are not immediately apparent. UMAP and t-SNE are techniques for dimensionality reduction, making high-dimensional data more interpretable. HDBSCAN is a clustering algorithm that identifies dense clusters in this reduced-dimensional space.

## UMAP and t-SNE: Dimensionality Reduction

### Purpose

UMAP and t-SNE reduce the dimensionality of the tracking dataset while preserving the essential structure. This reduction helps visualize complex data in a two-dimensional or three-dimensional space.

### How to Use

1. **Select Parameters**: Choose the track metrics to use for reduction and clustering.
2. **UMAP/t-SNE Configuration**: Set the parameters for UMAP or t-SNE. See the notebook for more details
3. **Visualization**: After dimensionality reduction, the results are visualized in a 1D, 2D or 3D scatter plot. Each point represents a cell track, and the layout reflects similarities in the high-dimensional space.

> ![UMAP/t-SNE Visualization](#)  <!-- Add the link to your image here -->

## HDBSCAN: Clustering

### Purpose

HDBSCAN is utilized to cluster the reduced-dimensional data obtained from UMAP or t-SNE. It identifies clusters based on density, ideal for spotting groups of similar tracks in the data.

### How to Use

1. **Apply HDBSCAN**: Run HDBSCAN on the output of UMAP, t-SNE, or the raw data.
2. **Cluster Identification**: The algorithm will identify clusters and label each point (cell track) with its cluster membership.
3. **Cluster Visualization**: Visualize the clusters in the reduced-dimensional scatter plot. A different color represents each cluster.

> ![HDBSCAN Clustering Visualization](#)  <!-- Add the link to your image here -->

### Where Results are Saved

- The results from UMAP and t-SNE dimensionality reduction, including scatter plots, are saved in `Results_Folder/Umap` and `Results_Folder/Tsne` respectively.
- The parameters used are saved as CSV files to ensure the reproducibility of the results.

---


