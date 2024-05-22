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


In this representation, different symbols are used to represent folders and files clearly:

📁 represents the main folder or directory.
🌿 represents the condition folders.
🔄 represents the repeat folders.
📄 represents the individual CSV files.</font>


## 🛠 **Data Requirements**
Depending on the notebook you want to use your input data varies: 

| Notebook                 | Input data                              | Optional data  |
|--------------------------|-----------------------------------------|----------------|
| TrackMate                | xml or csv                              |                |
| Custom                   | csv                                     |                |
| TrackMate plate          | xml or csv                              |                |
| Viewer                   | CellTracksColab format*             |                |
| Distance to ROI          | CellTracksColab format*,  ROI images | Raw movies     |
| Clustering               | CellTracksColab format*              |                |
| Dimensionality reduction | CellTracksColab format*              | Raw movies     |

\* Output of the TrackMate and Custom notebooks

If your input data are csv files, ensure they include the following essential columns:
   - **Track ID**: A unique identifier for each track. Each track should have a distinct ID.
   - **X Coordinate**: Represents the X position of the tracked object.
   - **Y Coordinate**: Represents the Y position of the tracked object.
   - **Time Point**: Indicates the time or frame at which the tracking data was recorded.
Optional Columns:
   - **Z Coordinate**: If available, this represents the Z position of the tracked object.

**Note**: Your CSV file's naming and the sequence of columns aren't critical. You'll have the flexibility to map them during the analysis process in this notebook.</font>

**Example**

| Track ID | X Coordinate | Y Coordinate | Z Coordinate | Time Point | 
|----|------------|------------|------------|------------|
| 0  | 687.991    | 150.047    | 0.0        | 0.0        | 
| 1  | 1255.994   | 467.008    | 0.0        | 0.0        |
| 2  | 171.994    | 853.024    | 0.0        | 0.0        |
... (and so on)

For further examples, you can also check our test datasets [here](https://zenodo.org/records/8413510).

---
## 🔓 **Supported software**

CellTracksColab has been so far tested with tracking output from CellProfiler, ICY, ilastik, and Fiji Manual tracker.

Here are the column names for remapping purposes for these tracking outputs:

| Software                    | Website                                    | Notes                                                                                       |
|-----------------------------|--------------------------------------------|---------------------------------------------------------------------------------------------|
| TrackMate | https://imagej.net/plugins/trackmate/                  | Optimized for TrackMate batcher output                                                                                             |
| CellProfiler - TrackObjects | https://cellprofiler.org/                  |                                                                                             |
| Fiji - Manual tracking      | https://imagej.net/software/fiji/downloads | check that all files have same column headers                                               |
| Icy - spot tracking         | https://icy.bioimageanalysis.org/          | csv files need to be exported specifically using the 'Track Processor Export to CSV' module |
| ilastik - Tracking          | https://www.ilastik.org/                   |                                                                                             |

All tested datasets can be downloaded in Zenodo (add link here).