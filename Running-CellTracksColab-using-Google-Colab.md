## Video Tutorials

If you are unfamiliar with Google Colab, you can watch the following tutorials to get started:

<table>
  <tr>
    <td>
      <a href="https://www.youtube.com/watch?v=Ii6gs9zADEA" target="_blank">
        <img src="https://img.youtube.com/vi/Ii6gs9zADEA/0.jpg" alt="Colab 101: Your Ultimate Beginner's Guide!" width="100%">
      </a>
      <p style="text-align: center;"><a href="https://www.youtube.com/watch?v=Ii6gs9zADEA" target="_blank">Colab 101: Your Ultimate Beginner's Guide!</a></p>
    </td>
    <td>
      <a href="https://youtu.be/BzE_YPkgzSM" target="_blank">
        <img src="https://img.youtube.com/vi/BzE_YPkgzSM/0.jpg" alt="Video Thumbnail">
      </a>
      <p style="text-align: center;"><a href="https://youtu.be/BzE_YPkgzSM" target="_blank">Using CellTracksColab with Google Colab</a></p>
    </td>
  </tr>
</table>

## **To Get Started You Need**

- A [Google account](https://accounts.google.com/signup)
- Upload your tracking data to [Google Drive](https://drive.google.com/)
- Ensure your data is properly organized according to our [data requirements and supported software](https://github.com/CellMigrationLab/CellTracksColab/wiki/Data-requirements-and-supported-software)


## **Open the Notebook You Want to Use**

You can access the notebooks directly from [here](https://github.com/CellMigrationLab/CellTracksColab/wiki) or from the [README](https://github.com/CellMigrationLab/CellTracksColab#quick-start).

**Open the Notebook**: Click on the open in colab button.

While you can use the notebooks directly, we recommend that you first save the notebook in your own Google Drive. Here’s how you can do it:

**Save to Google Drive**:
    - Once the notebook is open in Google Colab, go to the top menu and click on `File`.
    - From the dropdown menu, select `Save a copy in Drive`.
    - A new tab will open with a copy of the notebook saved to your Google Drive.

This way, you can easily access and edit the notebook.

---

## **Prepare the Session and Load Your Data**

Once you have opened the notebook you want to use, follow the instructions and run the code cells in sequence, one after the other, to ensure smooth execution. 

### **1. Installation and Setup**
- Set up the necessary dependencies and libraries.
- Install the required packages.
- This is done by the **Load key dependencies** cell (section 1.1): in Colab it downloads CellTracksColab into the session and connects your Google Drive. When the same notebook runs on your computer, this cell detects it and skips the Colab-only steps automatically.

![Installation and Setup](https://github.com/CellMigrationLab/CellTracksColab/blob/main/Wiki/Screenshot%20install.png)

---

### **2. Setting Up Your Google Drive Connection**
- Ensure your data is available on Google Drive.
- Authenticate and authorize the notebook to access your Google Drive.

![Google Drive Connection](https://github.com/CellMigrationLab/CellTracksColab/blob/main/Wiki/Screenshot%20Google%20Drive.png)

- Click on the Files tab on the left sidebar in Google Colab to see if you have successfully connected to your Google Drive. You should see your Google Drive folder in the left menu.

![image](https://github.com/CellMigrationLab/CellTracksColab/assets/74545655/b0f08a50-17ab-4d69-a2db-38d6b740a048)

- If you cannot see your Google Drive, you need to reconnect to the hosted runtime by clicking the small arrow at the top right of the page.

![image](https://github.com/CellMigrationLab/CellTracksColab/assets/74545655/b0a291ec-9b74-4232-9db5-ebd6011dcdbd)

---

### **3. Load the Key Dependencies**
- Load the installed dependencies.

![image](https://github.com/CellMigrationLab/CellTracksColab/assets/74545655/0b4fa1bf-6428-4851-a67c-def1fdbd7d3e)

---

### **4. Navigating to Your Dataset on Google Drive**

1. **Access Google Drive within Colab**: 
   - Click on the Files tab on the left sidebar in Google Colab to access your Google Drive files.
   
2. **Locate Your Dataset**:
   - Browse and find the folder that contains your dataset.

3. **Specify a Dataset Folder**:
   - Ensure the `Folder_path` parameter in the notebook reflects the exact path to your tracking dataset on Google Drive.
   - Tip - to quickly insert the tracking folder path, right-click on the desired folder and click copy-path and paste it to the `Folder_path` cell.

4. **Adhere to Data Organization**:
   - Please make sure your data is organized as required. The data requirements might vary depending on which notebook you're working with.
     - For the Custom notebook: [Data Organization & Requirements](https://github.com/CellMigrationLab/CellTracksColab/wiki/The-Custom-notebook)
     - For the TrackMate notebook: [Data Organization & Requirements](https://github.com/CellMigrationLab/CellTracksColab/wiki/The-TrackMate-notebook)

5. **Using the Test Dataset (Optional)**:
   - To explore using the provided test dataset, tick the `Use_test_dataset` box.
   - This will prompt the notebook to download and load the test dataset for you automatically.

6. **Specify a Results Folder**:
   - Choose a directory on your Google Drive for storing analysis results.
   - Adjust the `Results_Folder` parameter to match your chosen path.

![Step 3 Screenshot](https://github.com/CellMigrationLab/CellTracksColab/blob/main/Wiki/Screenshot%20load%20your%20data.png)

---

