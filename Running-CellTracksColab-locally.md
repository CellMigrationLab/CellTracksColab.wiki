## Why running locally


Google Colab, while user-friendly, has some limitations, especially concerning data upload, data privacy and reliance on Google's cloud services. To address these concerns, we offer the following options for running CellTracksColab locally. This can be achieved using Jupyter notebook or by using Google Colab with Local Runtime.

1. **Jupyter Notebooks**: 
   - **Full Privacy**: Running the platform locally using Jupyter Notebooks ensures complete data privacy as all computations are performed on your local machine.
   - **Code Visibility**: Although Jupyter Notebooks do not natively support hiding code, we have encapsulated the visible code within external functions. This significantly improves the clarity of the user interface and reduces potential intimidation for non-programmers, making the platform more user-friendly for all.

2. **Google Colab with Local Runtime**:
   - **Hybrid Solution**: This approach leverages Google Colab's user-friendly interface while running computations on your local resources. This mitigates data privacy concerns and reduces dependency on Google's cloud services.

Both solutions requires you to :

### 1. Download the CellTracksColab Folder from GitHub
- Visit the [CellTracksColab GitHub page](https://github.com/CellMigrationLab/CellTracksColab).
- Click on the green "Code" button and select "Download ZIP".
- Extract the downloaded ZIP file to a location on your computer.

### 2. Install Anaconda
- Anaconda is a distribution of Python and R for scientific computing and data science.
- [Download Anaconda](https://www.anaconda.com/products/distribution#download-section) for your operating system.
- Follow the [installation instructions](https://docs.anaconda.com/anaconda/install/) for your operating system.

### 3. Install Jupyter
- Jupyter is included with Anaconda. If it's not already installed, you can install it via the Anaconda Navigator or using the command line.
- To install Jupyter using Anaconda Navigator:
  1. Open Anaconda Navigator.
  2. Go to the "Home" tab.
  3. Search for "Jupyter" and click "Install".

- To install Jupyter using the command line:
  1. Open Anaconda Prompt (Windows) or Terminal (macOS/Linux).
  2. Run the following command:
     ```bash
     conda install jupyter
     ```

### 4. Organize Your Data
- Ensure your data is organized as shown in the [Data Requirements and Supported Software](https://github.com/CellMigrationLab/CellTracksColab/wiki/Data-requirements-and-supported-software).


## Import the CellTracksColab Environment (Only Needed the First Time)

1. **Open Anaconda Prompt**
   - Open the Anaconda Prompt from your start menu (Windows) or applications folder (macOS/Linux).

2. **Navigate to the CellTracksColab Folder**
   - Use the `cd` command to change the directory to the location of the CellTracksColab folder you downloaded from GitHub. For example:
     ```bash
     cd C:\Path\To\CellTracksColab
     ```
   - Replace `C:\Path\To\CellTracksColab` with the actual path to the folder on your computer.

3. **Import the Environment**
   - Run the following command to create the environment from the `environment.yml` file:
     ```bash
     conda env create -f environment.yml
     ```

4. **Additional Information**
   - For information on how to import the environment through the Anaconda GUI, check the [Anaconda tutorial here](https://docs.anaconda.com/free/navigator/tutorials/manage-environments/#:~:text=At%20the%20bottom%20of%20the%20environments%20list%2C%20select%20Import.,or%20use%20the%20existing%20name).


## Run the Notebook in **Jupyter Lab**

1. **Navigate to the CellTracksColab Folder**
   - Open Anaconda Prompt and navigate to your CellTracksColab folder using the `cd` command. For example:
     ```bash
     cd C:/Users/YourUsername/Path/To/CellTracksColab
     ```
   - Replace `C:/Users/YourUsername/Path/To/CellTracksColab` with the actual path to the folder on your computer.

2. **Activate the Environment**
   - Activate the environment by running the following command:
     ```bash
     conda activate celltracks
     ```

3. **Start Jupyter Lab**
   - Start Jupyter Lab by typing:
     ```bash
     jupyter lab
     ```

4. **Access the Landing Page**
   - Jupyter Lab will open in your default web browser. You should see a landing page similar to the image below:

   ![Landing Page](https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/b7b232b1-9464-4498-ba69-05e72b745fda)

5. **Open the Notebook You Want to Run**
   - Navigate to the notebook you want to run and open it. The interface should look similar to the image below:

   ![Notebook Interface](https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/22560905-8448-4a3d-88e0-4934b2a90e77)

   - Your opened notebook should look something like this:

   ![Opened Notebook](https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/99c3cf68-381d-4768-a02e-fafef7f7cc33)

## Run the notebook in a locally connected GoogleColab (find a better phrase)
1. Navigate to the your celltrackscolab folder e.g.:
`cd C:/Users/.../CellTracksColab`
2. Activate the environment :`activate celltracks`
3. Install "jupyter_http_over_ws" to allow Google to connect to your local runtime 
`pip install jupyter_http_over_ws`
4. Activate "jupyter_http_over_ws" 
`jupyter server extension enable --py jupyter_http_over_ws` 
5. Start jupyter while allowing Google Colab access 
`jupyter notebook --NotebookApp.allow_origin='https://colab.research.google.com' --port=8888 --NotebookApp.port_retries=0`
> ![image](https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/1730bea9-5dc5-4b43-96fd-b15cb960bce0)
**NOTE:** Jupyter will open in your browser - please ignore it and go back to your Anaconda Prompt
6. Copy your local runtime address from the console 
> ![image](https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/f127d3d1-ab9c-4917-a7ab-ef1a2e450233)
7. Open the desired notebook in GoogleColab from the the [startpage of this wiki](https://github.com/CellMigrationLab/CellTracksColab/wiki) (also described [here](https://github.com/CellMigrationLab/CellTracksColab/wiki/Running-CellTracksColab-using-Google-Colab)) and go to the "Connect" options in the top right corner
> ![image](https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/1873524b-9256-4f47-8128-74e6b9de0b69)
8. Go to "Connect to local runtime" and paste the url of your local runtime as copied from the console, click "connect"
> ![image](https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/8a2e7ef5-65c9-4337-a074-066612c6be96)
9. Confirm that Google Colab is connected 
> ![image](https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/f5dd348e-d64c-4bc2-8bcb-3c6e07afe148)
10. Run the notebook as described here for [TrackMate data](https://github.com/CellMigrationLab/CellTracksColab/wiki/The-TrackMate-notebook), for output from [other software ](https://github.com/CellMigrationLab/CellTracksColab/wiki/The-General-notebook) or for the [viewer notebook ](https://github.com/CellMigrationLab/CellTracksColab/wiki/Track-Visualization-and-Data-Refinement)

***
**IMPORTANT:** The first section (Part 0) of all notebooks is dedicated to set up the GoogleColab session. Skip these when running the notbooks locally.