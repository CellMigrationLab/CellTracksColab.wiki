# **CellTracksColab Wiki**

---

Welcome to CellTracksColab, your comprehensive platform for analyzing cell migration tracks. Whether you're a beginner or an experienced researcher, our platform offers intuitive guidance every step of the way. You'll find detailed explanations in the notebooks to help you navigate the analysis process. Plus, a test dataset is provided to get you started immediately.

## 📹 **Video Tutorials**

<table>
<tr>
<td>
<a href="https://www.youtube.com/watch?v=example1" target="_blank">
<img src="https://img.youtube.com/vi/example1/0.jpg" alt="Tutorial 1" width="100%">
</a>
<p style="text-align: center;">Tutorial 1: Getting Started with CellTracksColab</p>
</td>
<td>
<a href="https://www.youtube.com/watch?v=example2" target="_blank">
<img src="https://img.youtube.com/vi/example2/0.jpg" alt="Tutorial 2" width="100%">
</a>
<p style="text-align: center;">Tutorial 2: Using CellTracksColab locally using Jupyter</p>
</td>
<td>
<a href="https://www.youtube.com/watch?v=example3" target="_blank">
<img src="https://img.youtube.com/vi/example3/0.jpg" alt="Tutorial 3" width="100%">
</a>
<p style="text-align: center;">Tutorial 3: Using CellTracksColab locally using Google Colab</p>
</td>
</tr>
</table>

### 🛠️ **Quick Start**

The easiest way to start using **CellTracksColab** is in the cloud using Google Collaboratory, but it can also be used on your own computer using Jupyter Notebooks. See our [wiki](https://github.com/CellMigrationLab/CellTracksColab/wiki) for installation instructions.

### 1. **Load and Plot Your Data**

We provide three notebooks for loading and analyzing your data depending on its format:

<table>
  <tr>
    <th>Notebook</th>
    <th>Purpose</th>
    <th>Required File Format</th>
    <th>Link</th>
  </tr>
  <tr>
    <td><strong>CellTracksColab - TrackMate</strong></td>
    <td>Load and analyze TrackMate data</td>
    <td>CSV or XML files</td>
    <td>
      <a href="https://colab.research.google.com/github/guijacquemet/CellTracksColab/blob/main/Notebook/CellTracksColab_TrackMate.ipynb">
        <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab">
      </a>
      <br>
      See how to prepare the data in the <a href="https://github.com/CellMigrationLab/CellTracksColab/wiki/The-TrackMate-notebook">TrackMate notebook wiki</a>.
    </td>
  </tr>
  <tr>
    <td><strong>CellTracksColab - Custom</strong></td>
    <td>Analyze data from CellProfiler, ICY, ilastik, or Fiji Manual Tracker</td>
    <td>CSV files</td>
    <td>
      <a href="https://colab.research.google.com/github/guijacquemet/CellTracksColab/blob/main/Notebook/CellTracksColab_Custom.ipynb">
        <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab">
      </a>
      <br>
      See how to prepare the data in the <a href="https://github.com/CellMigrationLab/CellTracksColab/wiki/The-General-notebook">General notebook wiki</a>.
    </td>
  </tr>
  <tr>
    <td><strong>CellTracksColab - Viewer</strong></td>
    <td>Load and share data in the CellTracksColab format</td>
    <td>CellTracksColab format</td>
    <td>
      <a href="https://colab.research.google.com/github/guijacquemet/CellTracksColab/blob/main/Notebook/CellTracksColab_Viewer.ipynb">
        <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab">
      </a>
    </td>
  </tr>
</table>

### 2. **Advanced Analysis Modules**

These notebooks require your dataset to be in the CellTracksColab format.

<table>
  <tr>
    <th>Notebook</th>
    <th>Purpose</th>
    <th>Required File Format</th>
    <th>Link</th>
  </tr>
  <tr>
    <td><strong>CellTracksColab - Dimensionality Reduction</strong></td>
    <td>Utilize advanced dimensionality reduction techniques</td>
    <td>CellTracksColab format</td>
    <td>
      <a href="https://colab.research.google.com/github/guijacquemet/CellTracksColab/blob/main/Notebook/CellTracksColab_Dimensionality_Reduction.ipynb">
        <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab">
      </a>
    </td>
  </tr>
  <tr>
    <td><strong>CellTracksColab - Track Spatial Clustering Analysis</strong></td>
    <td>Dive deeper into your dataset with track clustering analysis</td>
    <td>CellTracksColab format</td>
    <td>
      <a href="https://colab.research.google.com/github/guijacquemet/CellTracksColab/blob/main/Notebook/CellTracksColab_Track_Clustering.ipynb">
        <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab">
      </a>
    </td>
  </tr>
  <tr>
    <td><strong>CellTracksColab - Distance to ROI</strong></td>
    <td>Analyze movement tracks in relation to designated ROIs</td>
    <td>CellTracksColab format</td>
    <td>
      <a href="https://colab.research.google.com/github/guijacquemet/CellTracksColab/blob/main/Notebook/CellTracksColab_Distance_to_ROI.ipynb">
        <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab">
      </a>
    </td>
  </tr>
</table>

More to come

---

## **🚀 Before Getting Started**

Prepare for your analysis journey. Understand the data requirements, familiarize yourself with the recommended folder hierarchy, and get hands-on with our test dataset.

  * [Check the data requirements and the supported software](https://github.com/CellMigrationLab/CellTracksColab/wiki/Data-requirements-and-supported-software)

  * [Check how to run CellTracksColab in GoogleColab](https://github.com/CellMigrationLab/CellTracksColab/wiki/Running-CellTracksColab-using-Google-Colab)

  * [Check how to run CellTracksColab locally](https://github.com/CellMigrationLab/CellTracksColab/wiki/Running-CellTracksColab-locally)

---
## 📦 **Resources**
- **Test Dataset**: Start exploring with our test datasets in [CellTracksColab CSV format](https://zenodo.org/records/8420011), or [TrackMate CSV format](https://zenodo.org/records/8413510).
- **Data Structure**: Organize with our two-tiered folder hierarchy. [Details here](https://github.com/CellMigrationLab/CellTracksColab/wiki/Prepare-the-Session-and-Load-Your-Data#3-navigating-to-your-dataset-on-google-drive).
- **Data Requirements**: Note that **CellTracksColab** does not yet support track merging or splitting.

---

## 📚 **Documentation**
Dive deeper. [Visit our comprehensive wiki](https://github.com/guijacquemet/CellTracksColab/wiki).

---

## ✍️ **Contributors**

- [Estibaliz Gómez-de-Mariscal](https://esgomezm.github.io/)
- [Hanna Grobe](https://www.abo.fi/en/contact/hanna-grobe/)
- [Joanna W. Pylvänäinen](https://research.abo.fi/en/persons/joanna-pylv%C3%A4n%C3%A4inen)
- [Laura Xénard](https://research.pasteur.fr/en/member/laura-xenard/)
- [Ricardo Henriques](https://henriqueslab.github.io/)
- [Jean-Yves Tinevez](https://research.pasteur.fr/en/member/jean-yves-tinevez/)
- [Guillaume Jacquemet](https://cellmig.org/)

---

## 🤝 **Contribute**

We welcome your insights and improvements! There are several ways you can contribute to the CellTracksColab project:

### Issues
If you encounter any bugs, have suggestions for improvements, or want to discuss new features, please raise an issue on our [GitHub Issues page](https://github.com/CellMigrationLab/CellTracksColab/issues).

### New Analysis Notebooks
We are excited to see new analysis notebooks built on the CellTracksColab platform. If you have developed a new notebook, please submit it via a pull request. All submitted notebooks should include a test dataset to showcase their functionality. Each notebook will be tested by a member of the team before being released.

### Code of Conduct
We expect all contributors to adhere to our simple code of conduct:

- Be respectful and considerate of others.
- Provide constructive feedback.
- Collaborate openly and honestly.

By participating in this project, you agree to abide by these guidelines.

---

Thank you for contributing to CellTracksColab! Your support and contributions help us improve and expand the platform for everyone in the community.

---

## **License**
Licensed under the MIT License. [Details here](https://opensource.org/licenses/MIT).

---

## 📜 **Citation**

If you use CellTracksColab in your research, please cite the following paper:

### Reference
Guillaume Jacquemet. (2023). CellTracksColab—A platform for compiling, analyzing, and exploring tracking data. *bioRxiv*. [https://doi.org/10.1101/2023.10.20.563252](https://doi.org/10.1101/2023.10.20.563252)

[Download PDF](https://www.biorxiv.org/content/early/2023/10/26/2023.10.20.563252.full.pdf)


