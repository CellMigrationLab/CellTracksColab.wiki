
# CellTracksColab - Distance to ROI

## Introduction

The "Distance to ROI" notebook in CellTracksColab analyzes movement tracks relative to designated Regions of Interest (ROIs). It computes the distances between moving objects (tracks) and ROIs, providing insights into spatial behavior. This notebook is essential for studying movement patterns, interactions, and overall dynamics of tracked entities in relation to ROIs.

> **Note**: This notebook only works with 2D + t datasets


   - **CellTracksColab - Distance to ROI**  [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/guijacquemet/CellTracksColab/blob/main/Notebook/CellTracksColab_Distance_to_ROI.ipynb)

## Requirements

- **DataFrames from CellTrackColab**: Ensure spots and tracks DataFrames compiled by CellTrackColab are available.
- **ROI Images in TIF Format**: Use mask or label images in TIF format with a pixel value of 0 for the background.
- **Consistent Naming of ROI Images**: Follow a consistent naming convention like `File_name_ROI_name.tif`.
- **ROI Image Files in One Folder**: For streamlined access and analysis, store all ROI image files in the same folder.

## How to Use

1. **Load Your Dataset**: Import spots and tracks DataFrames from CellTracksColab.
2. **Specify ROI Folder Path**: Indicate the directory containing ROI images, following the correct format and naming conventions.
3. **Define ROI Name and Pixel Calibration**: Align the ROI name with image files and specify pixel calibration for accurate measurements.

### Distance Calculation Process

- **ROI Image Processing**: Read ROI images, ensuring correct naming and format.
- **Distance Transform Application**: For each spot in the DataFrame, calculate the distance to the nearest labeled pixel in the ROI image using the distance transform method.
- **Pixel Calibration Adjustment**: Convert distances from pixel units to real-world units (e.g., micrometers) using the pixel calibration value.

### Visual Validation and Metrics Calculation

- **Visual Check**: Validate computed distances in the notebook.

> ![Dataset Balance Evaluation](https://github.com/guijacquemet/CellTracksColab/blob/main/Wiki/Distance_to_ROI)

- **Metrics Computation**: Calculate metrics like MaxDistance, MinDistance, MedianDistance, and more to analyze spatial behavior in relation to ROIs.


## Quality Control and Plotting

- Follow standard procedures for quality control and plotting track parameters as detailed in other sections. Refer to the wiki pages for instructions.

## Classifying Tracks by Distance and Plotting

- Analyze and visualize tracks based on their distance to the ROIs.

## Results Storage

- Results, including computed distances and metrics, are saved in the `Distance_to_ROI` sub-folder within your `Results_Folder`.

---

This notebook offers a comprehensive tool for researchers to understand the interactions and dynamics of tracked entities relative to critical areas in their experiments.
