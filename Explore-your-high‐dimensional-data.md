# Exploring High-Dimensional Data with UMAP, t-SNE, and HDBSCAN

## Introduction

High-dimensional data exploration is key to uncovering complex patterns and structures in complex data. UMAP (Uniform Manifold Approximation and Projection) and t-SNE (t-distributed Stochastic Neighbor Embedding) are advanced techniques for dimensionality reduction, making such data more interpretable. HDBSCAN (Hierarchical Density-Based Spatial Clustering of Applications with Noise) complements these techniques by identifying dense clusters in the reduced-dimensional space.

## UMAP and t-SNE: Dimensionality Reduction

### Purpose

UMAP and t-SNE effectively reduce the dimensionality of cell-tracking datasets while retaining the intrinsic structure. This process facilitates the visualization and interpretation of complex data in 1D, 2D, or 3D spaces.

### How to Use

1. **Select Parameters**: Choose the track metrics for dimensionality reduction and subsequent clustering.
2. **UMAP/t-SNE Configuration**: Configure settings for either UMAP or t-SNE. Detailed configuration options are available in the notebook.
3. **Visualization**: Post-reduction, visualize results in scatter plots, where each point represents a cell track, and its layout indicates similarity in high-dimensional space.

> ![UMAP/t-SNE Visualization](#)  <!-- Add the link to your image here -->

## HDBSCAN: Clustering

### Purpose

HDBSCAN excels in clustering data from UMAP or t-SNE outputs. It determines clusters based on density, effectively identifying groups of similar cell tracks.

### How to Use

1. **Apply HDBSCAN**: Execute HDBSCAN on the UMAP, t-SNE, or raw data outputs.
2. **Cluster Identification**: The algorithm labels each cell track with its cluster membership.
3. **Cluster Visualization**: Display clusters in scatter plots, with distinct colors representing each cluster.

> ![HDBSCAN Clustering Visualization](#)  <!-- Add the link to your image here -->

### Where Results are Saved

- UMAP and t-SNE results, including scatter plots, are stored in `Results_Folder/Umap` and `Results_Folder/Tsne`, respectively.
- Parameters and configurations are saved as CSV files for reproducibility.

---

## Follow-up Analyses After Cluster Identification

### Fingerprint Visualization

#### Purpose
- **Cluster Distribution Insights**: Visualize the distribution of clusters across different conditions, revealing each cluster's unique 'fingerprint' per condition.

#### How to Use
- **Visualization**: Displays cluster fingerprints, highlighting distribution variances across conditions.

---

### Understanding Clusters Using Heatmaps

#### Purpose
- **Parameter Variation Analysis**: Visualize variations in track parameters across clusters using heatmaps.

#### How to Use
- **Heatmap Creation**: Generates color-coded heatmaps displaying median parameter values for each cluster.
- **Pattern Detection**: Facilitates identification of distinct patterns or anomalies among clusters.

---

### Understanding Clusters Using Box Plots

#### Purpose
- **Parameter Distribution Overview**: Showcases the distribution of track parameters across clusters via box plots.

#### How to Use
- **Box Plot Visualization**: Creates box plots for selected parameters, illustrating the spread and variance within each cluster.

---

### Plotting Track Parameters for Selected Clusters

#### Description
- Enables detailed analysis of specific clusters through focused parameter plotting.

---

### Identifying Exemplar Tracks

#### Purpose
- **Cluster Representation**: Select exemplar tracks that typify each cluster's characteristics.

#### Note
- Not all clusters may have identifiable exemplars.

---

### Viewing Exemplar Tracks

#### Description
- Allows for inspection and analysis of exemplar tracks within each identified cluster.

---

### Finding Exemplar Tracks on Raw Images

#### How to Use
- **Raw Image Location**: Specify the directory of raw stack data.
- **File Compatibility**: Only .tif or .tiff files are supported, named corresponding to their analysis CSV files.
- **Pixel Calibration**: Use the same calibration as in TrackMate for consistency.
- **Interactive Visualization**: Select clusters to view overlaid information on microscopy video frames.

---

### Exporting Movies of Exemplar Tracks

#### Description
- **Dynamic Visualization**: Exports movies highlighting labeled exemplar tracks, showcasing typical behaviors within each cluster.

---
