# Exploring High-Dimensional Data with UMAP, t-SNE, and HDBSCAN

| Notebook                 | Input data                              | Optional data  |
|--------------------------|-----------------------------------------|----------------|
| Dimensionality reduction | CellTracksColab format                  | Raw movies     |

\* Output of the TrackMate and Custom notebooks, for more information see [here](https://github.com/CellMigrationLab/CellTracksColab/wiki/The-CellTracksColab-format)

## Introduction

High-dimensional data exploration is key to uncovering complex patterns and structures in complex data. UMAP (Uniform Manifold Approximation and Projection) and t-SNE (t-distributed Stochastic Neighbor Embedding) are advanced techniques for dimensionality reduction, making such data more interpretable. HDBSCAN (Hierarchical Density-Based Spatial Clustering of Applications with Noise) complements these techniques by identifying dense clusters in the reduced-dimensional space.

## UMAP and t-SNE: Dimensionality Reduction

### Purpose

UMAP and t-SNE effectively reduce the dimensionality of cell-tracking datasets while retaining the intrinsic structure. This process facilitates the visualization and interpretation of complex data in 1D, 2D, or 3D spaces.

### How to Use

1. **Select Parameters**: Choose the track metrics for dimensionality reduction and subsequent clustering.
2. **UMAP/t-SNE Configuration**: Configure settings for either UMAP or t-SNE. Detailed configuration options are available in the notebook.
3. **Visualization**: Post-reduction, visualize results in scatter plots, where each point represents a cell track, and its layout indicates similarity in high-dimensional space.

> ![Dataset Balance Evaluation](https://github.com/CellMigrationLab/CellTracksColab/blob/main/Wiki/UMAP_2d.png)


## HDBSCAN: Clustering

### Purpose

HDBSCAN excels in clustering data from UMAP or t-SNE outputs. It determines clusters based on density, effectively identifying groups of similar cell tracks.

### How to Use

1. **Apply HDBSCAN**: Execute HDBSCAN on the UMAP, t-SNE, or raw data outputs.
2. **Cluster Identification**: The algorithm labels each cell track with its cluster membership.
3. **Cluster Visualization**: Display clusters in scatter plots, with distinct colors representing each cluster.

> ![Dataset Balance Evaluation](https://github.com/CellMigrationLab/CellTracksColab/blob/main/Wiki/HDBSCAN.png)

### Where Results are Saved

- UMAP and t-SNE results, including scatter plots, are stored in `Results_Folder/Umap` and `Results_Folder/Tsne`, respectively.
- Parameters and configurations are saved as CSV files for reproducibility.

---

## Follow-up Analyses After Cluster Identification

### Fingerprint Visualization

Visualize the distribution of clusters across different conditions, revealing each cluster's unique 'fingerprint' per condition.

> ![Dataset Balance Evaluation](https://github.com/CellMigrationLab/CellTracksColab/blob/main/Wiki/Fingerprint.png)

### Understanding Clusters Using Heatmaps

Visualize variations in track parameters across clusters using heatmaps.


### Understanding Clusters Using Box Plots

- Showcases the distribution of track parameters across clusters via box plots.

- Creates box plots for selected parameters, illustrating the spread and variance within each cluster.

---

### Plotting Track Parameters for Selected Clusters

- Enables detailed analysis of specific clusters through focused parameter plotting.

---

### Identifying Exemplar Tracks

- Select exemplar tracks that typify each cluster's characteristics.

- Not all clusters may have identifiable exemplars.
- Viewing Exemplar Tracks
 
---

### Finding Exemplar Tracks on Raw Images

#### How to Use
- **Raw Image Location**: Specify the directory of raw stack data.
- **File Compatibility**: Only .tif or .tiff files are supported, named corresponding to their analysis CSV files.
- **Pixel Calibration**: Use the same pixel calibration for consistency.
- **Interactive Visualization**: Select clusters to view overlaid information on microscopy video frames.

---

### Exporting Movies of Exemplar Tracks

Exports movies highlighting labeled exemplar tracks, showcasing typical behaviors within each cluster.

---
