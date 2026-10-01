## 🔓 **Supported Software**

CellTracksColab Custom notebook has been tested with tracking outputs from:

<table>
  <tr>
    <th><a href="https://github.com/CellProfiler/CellProfiler"><img src="https://avatars.githubusercontent.com/u/710590?s=280&v=4" alt="CellProfiler Logo" width="100"></a></th>
    <th><a href="http://icy.bioimageanalysis.org/"><img src="https://icy.bioimageanalysis.org/wp-content/uploads/2018/07/logo_full_notext600px.png" alt="Icy Logo" width="100"></a></th>
    <th><a href="https://www.ilastik.org/"><img src="https://www.ilastik.org/assets/ilastik-logo.png" alt="ilastik Logo" width="100"></a></th>
    <th><a href="https://imagej.net/Fiji"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/55/FIJI_%28software%29_Logo.svg/1200px-FIJI_%28software%29_Logo.svg.png" alt="Fiji Logo" width="100"></a></th>
  </tr>
  <tr>
    <td style="text-align: center;"><a href="https://github.com/CellProfiler/CellProfiler">CellProfiler</a></td>
    <td style="text-align: center;"><a href="http://icy.bioimageanalysis.org/">Icy</a></td>
    <td style="text-align: center;"><a href="https://www.ilastik.org/">ilastik</a></td>
    <td style="text-align: center;"><a href="https://imagej.net/Fiji">Fiji Manual Tracker</a></td>
  </tr>
</table>

<a href="https://colab.research.google.com/github/CellMigrationLab/CellTracksColab/blob/main/notebooks/CellTracksColab_Custom/CellTracksColab_Custom.ipynb">
        <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab">

### Notes for Specific Software:
 
- **CellProfiler**: Compatible with TrackObjects. Visit [CellProfiler](https://cellprofiler.org/) for more details.
- **Icy**: When using [Icy](https://icy.bioimageanalysis.org/), use the Icy - spot tracking. CSV files must be exported using the 'Track Processor Export to CSV' module.
- **ilastik**: Compatible with ilastik Tracking. Visit [ilastik](https://www.ilastik.org/) for more details.
- **Fiji Manual Tracker**: Ensure all files have the same column headers. Visit [Fiji](https://imagej.net/software/fiji/downloads) for more information.
- **Others**: CellTracksColab may also be compatible with other tracking software exporting tracking results that meet our minimal requirements.

All tested datasets can be downloaded from Zenodo (add link here).

## 🛠 **Minimal requirements**

For a successful analysis using this notebook, ensure your data meets the following criteria:

1. This notebook does not support Track splitting. Disable Track splitting during tracking.
2. Remember to calibrate your tracking data.
3. **CSV Format**: The dataset should be in CSV format.
4. **Essential Columns**:
   - **Track ID**: A unique identifier for each track. Each track should have a distinct ID.
   - **X Coordinate**: Represents the X position of the tracked object.
   - **Y Coordinate**: Represents the Y position of the tracked object.
   - **Time Point**: Indicates the time or frame at which the tracking data was recorded.
5. **Optional Columns**:
   - **Z Coordinate**: If available, this represents the Z position of the tracked object.

**Note**: Your CSV file's naming and the sequence of columns aren't critical. You'll have the flexibility to map them during the analysis process in this notebook.

**Example**

| Track ID | X Coordinate | Y Coordinate | Z Coordinate | Time Point | 
|----|------------|------------|------------|------------|
| 0  | 687.991    | 150.047    | 0.0        | 0.0        | 
| 1  | 1255.994   | 467.008    | 0.0        | 0.0        |
| 2  | 171.994    | 853.024    | 0.0        | 0.0        |
... (and so on)

## ✨ **Sections available in the notebook**

* 🎇 [Track Visualization](https://github.com/CellMigrationLab/CellTracksColab/wiki/Track-Visualization)
* 🔍[Track Filtering](https://github.com/CellMigrationLab/CellTracksColab/wiki/Track-filtering)
* 📈 [Track Metrics](https://github.com/CellMigrationLab/CellTracksColab/wiki/Track-Metrics)
* ✅ [Quality Control](https://github.com/CellMigrationLab/CellTracksColab/wiki/Quality-Control)
* 📉 [Plotting Track Metrics](https://github.com/CellMigrationLab/CellTracksColab/wiki/Plotting-Track-Metrics)

## 📂 **Data Organization**

For smooth processing, maintain a two-tiered folder hierarchy locally or in your Google Drive. This helps in the proper identification of conditions and repeats.

- 📁 **Experiments** `[Folder_path]`
  - 🌿 **Condition_1** `[‘condition’ is derived from this folder name]`
    - 🔄 **R1** `[‘repeat’ is derived from this folder name]`
      - 📄 `FOV1.csv`
      - 📄 `FOV2.csv`
    - 🔄 **R2**
      - 📄 `FOV1.csv`
      - 📄 `FOV2.csv`
  - 🌿 **Condition_2**
    - 🔄 **R1**
    - 🔄 **R2**

## 📂 **Data Mapping**

You will be asked to map your data to the required columns in the notebook. Your CSV file's naming and the sequence of columns aren't critical. You'll have the flexibility to map them during the analysis process in this notebook. Here are the column names for remapping the tracking outputs of the Supported Software:

| Software  | Track ID | X Coordinate  | Y Coordinate | Time Point | 
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| CellProfiler - TrackObjects      | TrackObjects_Label_xx * | Location_Center_X | Location_Center_Y | Metadata_FrameNumber |
| Fiji - Manual tracking | Track n° | X | Y | Slice n° |
| Icy - spot tracking | TrackID | x | y | t |
| ilastik - Tracking | trackId | Object_Center_0 | Object_Center_1 | frame |

(*) xx refers to the filtering of track length done in CellProfiler

All tested datasets can be downloaded from Zenodo (add link here).



## 📥 **Test Dataset**

A test dataset can be downloaded directly within this notebook or accessed via the following link:

[**Test Dataset on Zenodo**](https://zenodo.org/records/8420011)
