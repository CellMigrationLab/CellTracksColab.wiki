#### 🛠 **Data Requirements**

For a successful analysis using this notebook, ensure your data meets the following criteria:

1. **CSV Format**: The dataset should be in CSV format.
2. **Essential Columns**:
   - **Track ID**: A unique identifier for each track. Each track should have a distinct ID.
   - **X Coordinate**: Represents the X position of the tracked object.
   - **Y Coordinate**: Represents the Y position of the tracked object.
   - **Time Point**: Indicates the time or frame at which the tracking data was recorded.
3. **Optional Columns**:
   - **Z Coordinate**: If available, this represents the Z position of the tracked object.

**Note**: Your CSV file's naming and the sequence of columns aren't critical. You'll have the flexibility to map them during the analysis process in this notebook.</font>

Be advised: This notebook does not support Track splitting.

**Example**

| Track ID | X Coordinate | Y Coordinate | Z Coordinate | Time Point | 
|----|------------|------------|------------|------------|
| 0  | 687.991    | 150.047    | 0.0        | 0.0        | 
| 1  | 1255.994   | 467.008    | 0.0        | 0.0        |
| 2  | 171.994    | 853.024    | 0.0        | 0.0        |
... (and so on)

---

#### 📂 **Data Organization Blueprint**

For smooth processing, maintain a two-tiered folder hierarchy:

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

---

#### 📥 **Test Dataset**

A test dataset can be downloaded directly within this notebook or accessed via the following link:

[**Test Dataset on Zenodo**](https://zenodo.org/records/8420011)

---

#### 📤 **Uploading to Google Drive**

To integrate with Google Drive:

1. Start your analysis in an empty folder on Google Drive.
2. Optionally, pre-create a "Results" folder within this directory for organized storage.
3. Grant notebook access to your Google Drive when prompted.
4. The notebook will save processed data directly to the specified folder in Google Drive.

Remember always to be cautious about data privacy!

---