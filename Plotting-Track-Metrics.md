---
# **Plotting Track Metrics**
---

## **Introduction**

In this section, users can generate visual representations and statistical analyses of the computed track parameters. All generated data and graphs are automatically saved in the designated results folder. 

> **Note**: The computed parameters are based on the units provided when tracking your data in TrackMate. If you're using the general notebook, the units are defined during the calibration step.

---

## **What you can achieve:**

1. **Visualize Track Parameters**: Create box plots for all available track parameters using `matplotlib` and `seaborn`, two popular Python visualization libraries. Each biological repeat is represented as individual data points, color-coded for distinction.
2. **Statistical Analyses**: Examining metrics like Cohen's d, the Randomization Test, and the Bonferroni Correction. All are displayed as mirrored heat maps.
3. **Save Your Results**: All your generated graphs and data are automatically saved in your results folder, ensuring you can revisit and share your findings.

---

## **Examples**

> ![Example](https://github.com/guijacquemet/CellTracksColab/blob/main/Wiki/Directionality_Plot.png)


> ![Example 2](https://github.com/guijacquemet/CellTracksColab/blob/main/Wiki/Mean_speed_Plot.png)

---
---

## **Interpret the Statistical Analyses:**

### 1. **Cohen's d (Effect Size)**:
This metric quantifies the size of the difference between two groups, normalized by their pooled standard deviation:
- **Small**: 0 to 0.2
- **Medium**: 0.2 to 0.5
- **Large**: 0.5 and above

Cohen's d quantitatively measures the observed difference, offering insights beyond statistical significance.

### 2. **Randomization Test**:
This non-parametric test evaluates whether the observed differences could have arisen from random chance. Shuffling condition labels multiple times and recalculating Cohen's d provides a p-value that signifies the chance of occurrence of the observed difference.

### 3. **Bonferroni Correction**:
The Bonferroni Correction adjusts the significance thresholds to mitigate false positives when making multiple comparisons. Dividing the standard significance level (alpha) by the number of tests assures that only robust findings are considered significant. However, it might be conservative, potentially overlooking genuine effects.

---

# Resampling in CellTracksColab

## What is Resampling?

Resampling is a statistical method used to balance the dataset. It involves adjusting the dataset to ensure that each condition or experimental group has an equal or nearly equal number of tracks. This process is crucial for maintaining the validity and reliability of statistical analyses by preventing biases that can arise from unequal sample sizes.

## When to Use Resampling?

Resampling should be used when:
- Your dataset has unequal group sizes, which could lead to biased statistical analysis.
- You aim to compare different experimental conditions or biological repeats and need to ensure that each group is equally represented.

## How Does Resampling Work?

The resampling process involves the following steps:
-  **Downsampling**: The larger groups in the dataset are downsized to match the number of tracks in the smallest group. This is achieved by randomly selecting tracks from these larger groups.
-  **Reproducibility**: A `random_seed` parameter ensures reproducibility.
-  **Maintaining Data Integrity**: Care is taken to ensure that the downsampling process does not significantly alter the inherent properties of the dataset.

> ![Screenshot of before after Resampling](https://github.com/guijacquemet/CellTracksColab/blob/main/Wiki/before%20after%20Resampling.png)


## How to Evaluate Resampling?

To evaluate the impact of resampling, the following steps are undertaken:
-  **Kolmogorov-Smirnov Test**: This statistical test compares the distribution of each numerical column in the original and resampled datasets to assess if there is a significant change. The Kolmogorov-Smirnov p-values are saved as a CSV file in the `Balanced_dataset` directory within your `Results_Folder`. for further analysis or record-keeping.
-  **Visualization**: Heatmaps are generated to represent the Kolmogorov-Smirnov p-values visually, providing an easy way to identify significant differences in distributions. These heatmaps are saved in a PDF file in the `Balanced_dataset` directory within your `Results_Folder`. 

> ![Screenshot of Kolmogorov-Smirnov Test heatmaps](https://github.com/guijacquemet/CellTracksColab/blob/main/Wiki/Kolmogorov-Smirnov%20Test%20heatmaps.png)


## **Saved Results:**

When plotting your entire dataset, your plots are safely stored in:
- **PDF Format**: `track_parameters_plots/pdf` directory in your results folder.
- **CSV Format**: `track_parameters_plots/csv` directory in your results folder.

When plotting your resampled dataset, your plots are safely stored in:
- **PDF Format**: `Balanced_dataset/track_parameters_plots/pdf` directory in your results folder.
- **CSV Format**: `Balanced_dataset/track_parameters_plots/csv` directory in your results folder.

---

Remember always to verify the units and parameters throughout your analysis to maintain accuracy and consistency in your interpretations.

---
