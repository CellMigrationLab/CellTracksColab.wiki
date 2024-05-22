## 🔓 **Supported Software**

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

| Software                    | Website                                    | Notes                                                                                       |
|-----------------------------|--------------------------------------------|---------------------------------------------------------------------------------------------|
| TrackMate                   | [TrackMate](https://imagej.net/plugins/trackmate/)                  | Optimized for TrackMate batcher output                                                                                             |
| CellProfiler - TrackObjects | [CellProfiler](https://cellprofiler.org/)                  |                                                                                             |
| Fiji - Manual tracking      | [Fiji](https://imagej.net/software/fiji/downloads) | Check that all files have the same column headers                                               |
| Icy - spot tracking         | [Icy](https://icy.bioimageanalysis.org/)          | CSV files need to be exported specifically using the 'Track Processor Export to CSV' module |
| ilastik - Tracking          | [ilastik](https://www.ilastik.org/)                   |                                                                                             |

All tested datasets can be downloaded from Zenodo (add link here).

CellTracksColab may also be compatible with other tracking software exporting tracking results that meet our minimal requirements.

## 🛠 **Minimal Data Requirements**

To use other software, the minimal data requirements are CSV files that include the following essential columns:
- **Track ID**: A unique identifier for each track. Each track should have a distinct ID.
- **X Coordinate**: Represents the X position of the tracked object.
- **Y Coordinate**: Represents the Y position of the tracked object.
- **Time Point**: Indicates the time or frame at which the tracking data was recorded.

Optional Columns:
- **Z Coordinate**: If available, this represents the Z position of the tracked object.

**Note**: The naming and sequence of columns in your CSV file are not critical. You'll have the flexibility to map them during the analysis process.

**Example**

| Track ID | X Coordinate | Y Coordinate | Z Coordinate | Time Point | 
|----------|--------------|--------------|--------------|------------|
| 0        | 687.991      | 150.047      | 0.0          | 0.0        | 
| 1        | 1255.994     | 467.008      | 0.0          | 0.0        |
| 2        | 171.994      | 853.024      | 0.0          | 0.0        |
| ...      | ...          | ...          | ...          | ...        |

## 📂 **Data Organization**

For smooth processing, maintain a two-tiered folder hierarchy either locally or in your Google Drive:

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

This helps in the proper identification of conditions and repeats.

In this representation:
- 📁 represents the main folder or directory.
- 🌿 represents the condition folders.
- 🔄 represents the repeat folders.
- 📄 represents the individual CSV files.

CellTracksColab does not require a minimum number of conditions or repeats to function. For users with smaller datasets, organizing data can indeed be straightforward. The simplest structure necessary follows a single condition and a single repeat, organized as Condition > Repeat 1 > Tracks. 

## 🛠 **Notebook Data Requirements**

Depending on the notebook you want to use, your input data varies:

| Notebook                 | Input Data                              | Optional Data  | Notes                                                                                       |
|--------------------------|------------------------------------------|----------------|---------------------------------------------------------------------------------------------|
| TrackMate                | XML or CSV                               |                | For CSV, optimized for TrackMate batcher output and require both the -spots and -tracks tables. |
| Custom                   | CSV                                      |                |                                                                                             |
| TrackMate Plate          | XML or CSV                               |                |                                                                                             |
| Viewer                   | CellTracksColab format*                  |                |                                                                                             |
| Distance to ROI          | CellTracksColab format*, ROI images      | Raw movies     |                                                                                             |
| Clustering               | CellTracksColab format*                  |                |                                                                                             |
| Dimensionality Reduction | CellTracksColab format*                  | Raw movies     |                                                                                             |
