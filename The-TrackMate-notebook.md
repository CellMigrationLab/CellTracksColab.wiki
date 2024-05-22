| Notebook                 | Input data                              | Optional data  |
|--------------------------|-----------------------------------------|----------------|
| Trackmate                | xml or csv                              |                |

#### 🛠 **TrackMate Integration**

This CellTracksColab - TrackMate notebook is optimized to work with [TrackMate](https://imagej.net/TrackMate) batcher output. TrackMate is a popular tool in Fiji for tracking, and its batcher output typically generates two types of files required by CellTracksColab:

1. **-tracks files**: These files contain information about track metrics.
2. **-spots files**: These files contain information about each tracked spot, including their coordinates.

#### 📈 **Data Glimpse**

Here's a minimalistic view of the kind of data you'd be working on within the TrackMate notebook:

**Spots Data Sample:**

| ID | POSITION_X | POSITION_Y | POSITION_Z | POSITION_T | QUALITY | TRACK_ID |
|----|------------|------------|------------|------------|---------|----------|
| 0  | 687.991    | 150.047    | 0.0        | 0.0        | 43.165  | 0.0      |
| 1  | 1255.994   | 467.008    | 0.0        | 0.0        | 26.326  | 1.0      |
| 2  | 171.994    | 853.024    | 0.0        | 0.0        | 48.963  | 2.0      |
... (and so on)

**Tracks Data Sample:**

| TRACK_ID | TRACK_START | TRACK_STOP | TRACK_DURATION | TRACK_DISPLACEMENT |
|----------|-------------|------------|----------------|--------------------|
| 0        | 0.0         | 29.0       | 30.0           | 209.8              |
| 1        | 0.0         | 29.0       | 30.0           | 67.6               |
| 2        | 0.0         | 29.0       | 30.0           | 196.9              |
... (and so on)

You can also check our test dataset [here](https://zenodo.org/records/8413510).

#### 📂 **Data Organization**

To load your TrackMate outputs, your dataset should be meticulously organized into a two-tiered folder hierarchy as depicted below:

- 📁 **Experiments** 
  - 🌿 **Condition_1** (The term ‘condition’ is derived from this folder name)
    - 🔄 **R1** (The term ‘repeat’ is derived from this folder name)
      - 📄 `FOV1-spots.csv`
      - 📄 `FOV1-tracks.csv`
      - 📄 `FOV2-spots.csv`
      - 📄 `FOV2-tracks.csv`
    - 🔄 **R2**
      - 📄 `FOV1-spots.csv`
      - 📄 `FOV1-tracks.csv`
      - 📄 `FOV2-spots.csv`
      - 📄 `FOV2-tracks.csv`
  - 🌿 **Condition_2**
    - 🔄 **R1**
    - 🔄 **R2**

Organizing your data this way will ensure that your conditions and repeats are correctly loaded in the notebook.

#### 📤 **Uploading to Google Drive**

1. Start your analysis in an empty folder on Google Drive.
2. Optionally, pre-create a "Results" folder within this directory for organized storage.
3. Grant notebook access to your Google Drive when prompted.
4. The notebook will save processed data directly to the specified folder in Google Drive.

Remember always to be cautious about data privacy!

---

