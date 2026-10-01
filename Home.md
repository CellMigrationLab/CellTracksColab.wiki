# **CellTracksColab Wiki**

---

Welcome to CellTracksColab, your comprehensive platform for analyzing cell migration tracks. Whether you're a beginner or an experienced researcher, our platform offers intuitive guidance every step of the way. You'll find detailed explanations in the notebooks to help you navigate the analysis process. Plus, a test dataset is provided to get you started immediately.

## 📹 **Video Tutorials**

<table>
<tr>
<td>
<a href="https://youtu.be/BzE_YPkgzSM" target="_blank">
<img src="https://img.youtube.com/vi/BzE_YPkgzSM/0.jpg" alt="CellTracksColab in Goolgle drive">
</a>
<p style="text-align: center;">Tutorial 1: Getting Started with CellTracksColab using Google Colab</p>
</td>
<td>
<a href="https://youtu.be/9vU8vjgTKqI" target="_blank">
<img src="https://img.youtube.com/vi/9vU8vjgTKqI/0.jpg" alt="CellTracksColab in Jupyter lab">
</a>
<p style="text-align: center;">Tutorial 2: Using CellTracksColab locally using Jupyter</p>
</td>
<td>
<a href="https://youtu.be/xZyVT2w15_c" target="_blank">
<img src="https://img.youtube.com/vi/xZyVT2w15_c/0.jpg" alt="CellTracksColab in locally with Google Colab">
</a>
<p style="text-align: center;">Tutorial 3: Using CellTracksColab locally using Google Colab</p>
</td>
</tr>
</table>

> ℹ️ Tutorials 2 and 3 were recorded before the desktop app existed. The overall workflow is the same, but follow the [Running CellTracksColab locally](https://github.com/CellMigrationLab/CellTracksColab/wiki/Running-CellTracksColab-locally) page for the current installation commands.

### 🛠️ **Quick Start**

### 1. Check and Organize Your Data

CellTracksColab has been tested with tracking outputs from:

<table>
  <tr>
    <th><a href="http://imagej.net/TrackMate"><img src="https://imagej.net/media/icons/trackmate.png" alt="TrackMate Logo" width="100"></a></th>
    <th><a href="https://github.com/CellProfiler/CellProfiler"><img src="https://avatars.githubusercontent.com/u/710590?s=280&v=4" alt="CellProfiler Logo" width="100"></a></th>
    <th><a href="http://icy.bioimageanalysis.org/"><img src="https://icy.bioimageanalysis.org/wp-content/uploads/2018/07/logo_full_notext600px.png" alt="Icy Logo" width="100"></a></th>
    <th><a href="https://www.ilastik.org/"><img src="https://www.ilastik.org/assets/ilastik-logo.png" alt="ilastik Logo" width="100"></a></th>
    <th><a href="https://imagej.net/Fiji"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/55/FIJI_%28software%29_Logo.svg/1200px-FIJI_%28software%29_Logo.svg.png" alt="Fiji Logo" width="100"></a></th>
  </tr>
  <tr>
    <td style="text-align: center;"><a href="http://imagej.net/TrackMate">TrackMate</a></td>
    <td style="text-align: center;"><a href="https://github.com/CellProfiler/CellProfiler">CellProfiler</a></td>
    <td style="text-align: center;"><a href="http://icy.bioimageanalysis.org/">Icy</a></td>
    <td style="text-align: center;"><a href="https://www.ilastik.org/">ilastik</a></td>
    <td style="text-align: center;"><a href="https://imagej.net/Fiji">Fiji Manual Tracker</a></td>
  </tr>
</table>

But may also be compatible with other tracking software exporting tracking results that meet our minimal requirements. Ensure your data is well-organized according to the recommended folder hierarchy. This structure helps in managing and analyzing the data efficiently.

- [Check the data requirements and the supported software](https://github.com/CellMigrationLab/CellTracksColab/wiki/Data-requirements-and-supported-software)


### 2. Choose Where to Run CellTracksColab

The same notebooks run either in the cloud with Google Colaboratory or on your own computer.

- **Google Colaboratory**: Nothing to install and free computational resources. Your data is read from Google Drive. Click the **Open in Colab** badges below.
  - [Learn more about running CellTracksColab on Google Colab](https://github.com/CellMigrationLab/CellTracksColab/wiki/Running-CellTracksColab-using-Google-Colab)
  
- **On your computer**: Run on your own hardware for more control and privacy. Your data stays on your computer.
  - **Desktop app (recommended):** a one-click installer for Windows, macOS and Linux that bundles Python, JupyterLab and all dependencies. [Install the desktop app](https://github.com/CellMigrationLab/CellTracksColab/blob/main/.tools/docs/download_executable.md)
  - **Your own conda environment:** for users who prefer to manage Python themselves.
  - [Learn more about running CellTracksColab locally](https://github.com/CellMigrationLab/CellTracksColab/wiki/Running-CellTracksColab-locally)


### 3. **Load and Plot Your Data**

We provide three notebooks for loading and analyzing your data depending on its format. The **Link** column opens each notebook in Google Colab. In the desktop app, all notebooks are listed in the Welcome dashboard.

<table>
  <tr>
    <th>Notebook</th>
    <th>Purpose</th>
    <th>Required File Format</th>
    <th>Link</th>
  </tr>
  <tr>
    <td><strong>CellTracksColab - TrackMate</strong></td>
    <td>Load and analyze TrackMate data. More info on how to prepare the data <a href="https://github.com/CellMigrationLab/CellTracksColab/wiki/The-TrackMate-notebook">here</a>.</td>
    <td>CSV or XML files</td>
    <td>
      <a href="https://colab.research.google.com/github/CellMigrationLab/CellTracksColab/blob/main/notebooks/CellTracksColab_TrackMate/CellTracksColab_TrackMate.ipynb">
        <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab">
      </a>
    </td>
  </tr>
  <tr>
    <td><strong>CellTracksColab - Custom</strong></td>
    <td>Analyze data from CellProfiler, ICY, ilastik, or Fiji Manual Tracker. More info on how to prepare the data <a href="https://github.com/CellMigrationLab/CellTracksColab/wiki/The-Custom-notebook">here</a>.</td>
    <td>CSV files</td>
    <td>
      <a href="https://colab.research.google.com/github/CellMigrationLab/CellTracksColab/blob/main/notebooks/CellTracksColab_Custom/CellTracksColab_Custom.ipynb">
        <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab">
      </a>
    </td>
  </tr>
  <tr>
    <td><strong>CellTracksColab - Viewer</strong></td>
    <td>Load and share data in the CellTracksColab format.</td>
    <td>CellTracksColab format</td>
    <td>
      <a href="https://colab.research.google.com/github/CellMigrationLab/CellTracksColab/blob/main/notebooks/CellTracksColab_Viewer/CellTracksColab_Viewer.ipynb">
        <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab">
      </a>
    </td>
  </tr>
</table>

### 4. **Advanced Analysis Modules**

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
    <td>Utilize advanced dimensionality reduction techniques.</td>
    <td>CellTracksColab format</td>
    <td>
      <a href="https://colab.research.google.com/github/CellMigrationLab/CellTracksColab/blob/main/notebooks/CellTracksColab_Dimensionality_Reduction/CellTracksColab_Dimensionality_Reduction.ipynb">
        <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab">
      </a>
    </td>
  </tr>
  <tr>
    <td><strong>CellTracksColab - Track Spatial Clustering Analysis</strong></td>
    <td>Dive deeper into your dataset with track clustering analysis.</td>
    <td>CellTracksColab format</td>
    <td>
      <a href="https://colab.research.google.com/github/CellMigrationLab/CellTracksColab/blob/main/notebooks/CellTracksColab_Track_Clustering/CellTracksColab_Track_Clustering.ipynb">
        <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab">
      </a>
    </td>
  </tr>
  <tr>
    <td><strong>CellTracksColab - Distance to ROI</strong></td>
    <td>Analyze movement tracks in relation to designated ROIs.</td>
    <td>CellTracksColab format</td>
    <td>
      <a href="https://colab.research.google.com/github/CellMigrationLab/CellTracksColab/blob/main/notebooks/CellTracksColab_Distance_to_ROI/CellTracksColab_Distance_to_ROI.ipynb">
        <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab">
      </a>
    </td>
  </tr>
</table>

More to come

##  Other Notebooks

#### CellTracksColab - TrackMate - Plate:
  - Handle TrackMate CSV files structured in a plate format, such as file names commonly produced by incubator microscopes like Incucytes.
  - [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/CellMigrationLab/CellTracksColab/blob/main/notebooks/CellTracksColab_TrackMate_Plate/CellTracksColab_TrackMate_Plate.ipynb)
    
---
## 📦 **Resources**
- **Test Dataset**: Start exploring with our test datasets in [CellTracksColab CSV format](https://zenodo.org/records/8420011), or [TrackMate CSV format](https://zenodo.org/records/8413510).
- **Data Structure**: Organize with our two-tiered folder hierarchy. [Details here](https://github.com/CellMigrationLab/CellTracksColab/wiki/Data-requirements-and-supported-software).
- **Data Requirements**: Note that **CellTracksColab** does not yet support track merging or splitting.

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


