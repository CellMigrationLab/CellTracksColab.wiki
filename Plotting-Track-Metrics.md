---
# **Plotting Track Metrics**
---

## **Introduction**

In this section, users can generate visual representations and statistical analyses of the computed track parameters. All generated data and graphs are automatically saved in the designated results folder. 

> **Note**: The computed parameters are based on the units provided when tracking your data in TrackMate. If you're using the general notebook, the units are defined during the calibration step.

---

## **What you can achieve:**

1. **Visualize Track Parameters**: Create box plots for all available track parameters using `matplotlib` and `seaborn`, two popular Python visualization libraries. Each biological repeat is represented as individual data points, color-coded for distinction.
2. **Statistical Analyses**: Examining metrics like Cohen's d, the Randomization Test, and the Bonferroni Correction. All are displayed as mirrored heatmaps.
3. **Save Your Results**: All your generated graphs and data are automatically saved in your results folder, ensuring you can revisit and share your findings.

---

## **Plot Examples**

<div style="display: flex; justify-content: space-between;">
    <img src="https://github.com/guijacquemet/CellTracksColab/blob/main/Wiki/Screenshot4.png" alt="Example" width="45%" />
    <img src="https://github.com/guijacquemet/CellTracksColab/blob/main/Wiki/Screenshot4.png" alt="Example" width="45%" />
</div>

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

## **Saved Results:**

Your plots are safely stored in:
- **PDF Format**: `track_parameters_plots/pdf` directory in your results folder.
- **CSV Format**: `track_parameters_plots/csv` directory in your results folder.

---

Remember always to verify the units and parameters throughout your analysis to maintain accuracy and consistency in your interpretations.

---
