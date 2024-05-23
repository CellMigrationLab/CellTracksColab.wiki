Google Colab, while user-friendly, has some limitations, especially concerning data upload, data privacy, and reliance on Google's cloud services. To address these concerns, we offer the following options for running CellTracksColab locally. This can be achieved using Jupyter Notebook or by using Google Colab with Local Runtime.

## Options for Running CellTracksColab Locally

### 1. **Jupyter Notebooks**: 
   - **Full Privacy**: Running the platform locally using Jupyter Notebooks ensures complete data privacy as all computations are performed on your local machine.
   - **Code Visibility**: Although Jupyter Notebooks do not natively support hiding code, we have encapsulated the visible code within external functions. This significantly improves the clarity of the user interface and reduces potential intimidation for non-programmers, making the platform more user-friendly for all.

### 2. **Google Colab with Local Runtime**:
   - **Hybrid Solution**: This approach leverages Google Colab's user-friendly interface while running computations on your local resources. This mitigates data privacy concerns and reduces dependency on Google's cloud services.

## 📹 **Video Tutorials**

<table>
<tr>
<td>
<a href="https://www.youtube.com/watch?v=example2" target="_blank">
<img src="https://img.youtube.com/vi/example2/0.jpg" alt="Tutorial 2" width="100%">
</a>
<p style="text-align: center;">Tutorial: Using CellTracksColab Locally with Jupyter</p>
</td>
<td>
<a href="https://www.youtube.com/watch?v=example3" target="_blank">
<img src="https://img.youtube.com/vi/example3/0.jpg" alt="Tutorial 3" width="100%">
</a>
<p style="text-align: center;">Tutorial: Using CellTracksColab Locally with Google Colab</p>
</td>
</tr>
</table>

## Getting Started

### 1. Download the CellTracksColab Folder from GitHub
- Visit the [CellTracksColab GitHub page](https://github.com/CellMigrationLab/CellTracksColab).
- Click on the green "Code" button and select "Download ZIP".
- Extract the downloaded ZIP file to a location on your computer.

### 2. Install Anaconda
- Anaconda is a distribution of Python and R for scientific computing and data science.
- [Download Anaconda](https://www.anaconda.com/products/distribution#download-section) for your operating system.
- Follow the [installation instructions](https://docs.anaconda.com/anaconda/install/) for your operating system.

### 3. Organize Your Data
- Ensure your data is organized as shown in the [Data Requirements and Supported Software](https://github.com/CellMigrationLab/CellTracksColab/wiki/Data-requirements-and-supported-software).

### 4. Install CellTracksColab

1. **Open Anaconda Prompt**
   - Open the Anaconda Prompt from your start menu (Windows) or applications folder (macOS/Linux).

2. **Navigate to the CellTracksColab Folder**
   - Use the `cd` command to change the directory to the location of the CellTracksColab folder you downloaded from GitHub. For example:
     ```bash
     cd C:\Path\To\CellTracksColab
     ```
   - Replace `C:\Path\To\CellTracksColab` with the actual path to the folder on your computer.

3. **Install CellTracksColab**
   - Run the following command to create the environment from the `environment.yml` file:
     ```bash
     conda env create -f environment.yml
     ```
   - During the installation the terminal may ask you to install a list of packages. Write ```y``` (for yes) and click on Enter. Once this process is finished, you will have a new conda environment called “celltrackscolab” with all the required dependencies.

4. **Additional Information**
   - For information on how to install through the Anaconda GUI, check the [Anaconda tutorial here](https://docs.anaconda.com/free/navigator/tutorials/manage-environments/#:~:text=At%20the%20bottom%20of%20the%20environments%20list%2C%20select%20Import.,or%20use%20the%20existing%20name).

## Running the CellTracksColab Notebook in **Jupyter Lab**

1. **Navigate to the CellTracksColab Folder**
   - Open Anaconda Prompt and navigate to your CellTracksColab folder using the `cd` command. For example:
     ```bash
     cd C:/Users/YourUsername/Path/To/CellTracksColab
     ```
   - Replace `C:/Users/YourUsername/Path/To/CellTracksColab` with the actual path to the folder on your computer.

2. **Activate the Environment**
   - Activate the environment by running the following command:
     ```bash
     conda activate celltrackscolab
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

6. **When using the notebooks**

**IMPORTANT:** The first section (Part 0) of all notebooks is dedicated to setting up the Google Colab session. Skip these when running the notebooks locally.

⚠️ **NOTE:** ⚠️  When run in jupyter lab some of the generated plots are being displayed in the log window which can be minimized at the bottom of you screen. To see the plots make sure to enlarge your log window. 
   - In the bottom left corner find the minimized log window:

   ![Minimized log window](https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/4cc9eaf8-89f1-4567-b543-467ff162a928)
   
   - Drag the window open to see the plots being generated:
 
   ![Opened log window](https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/326a2637-b5f3-44f4-8bb2-e0ef37ed249b)


## Running the CellTracksColab Notebook in Google Colab with Local Runtime

1. **Navigate to the CellTracksColab Folder**
   - Open Anaconda Prompt and navigate to your CellTracksColab folder using the `cd` command. For example:
     ```bash
     cd C:/Users/YourUsername/Path/To/CellTracksColab
     ```
   - Replace `C:/Users/YourUsername/Path/To/CellTracksColab` with the actual path to the folder on your computer.

2. **Activate the Environment**
   - Activate the environment by running the following command:
     ```bash
     conda activate celltrackscolab
     ```

3. **Install Jupyter HTTP Over WebSockets**
   - Install the `jupyter_http_over_ws` package to allow Google Colab to connect to your local runtime:
     ```bash
     pip install jupyter_http_over_ws
     ```

4. **Enable the Extension**
   - Enable the Jupyter HTTP over WebSockets extension:
     ```bash
     jupyter server extension enable --py jupyter_http_over_ws
     ```

5. **Start Jupyter Notebook with Google Colab Access**
   - Start Jupyter Notebook while allowing Google Colab access:
     ```bash
     jupyter notebook --NotebookApp.allow_origin='https://colab.research.google.com' --port=8888 --NotebookApp.port_retries=0
     ```

   ![Console Output](https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/1730bea9-5dc5-4b43-96fd-b15cb960bce0)

   **NOTE:** Jupyter will open in your browser. Please ignore it and go back to your Anaconda Prompt.

6. **Copy Your Local Runtime Address**
   - Copy the  local runtime link from the console output in Anaconda Prompt.

   ![Copy Runtime Address](https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/f127d3d1-ab9c-4917-a7ab-ef1a2e450233)

7. **Open the Desired Notebook in Google Colab**
   - Go to the [start page of this wiki](https://github.com/CellMigrationLab/CellTracksColab/wiki) and open the desired notebook in Google Colab.

8. **Connect to Local Runtime**
   - In Google Colab, click on the "Connect" button in the top right corner, then select "Connect to local runtime."
   - Paste the URL of your local runtime copied from the console and click "Connect."

   ![Connect to Local Runtime](https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/1873524b-9256-4f47-8128-74e6b9de0b69)

9. **Confirm Connection**
   - Confirm that Google Colab is connected to your local runtime.

   ![Confirm Connection](https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/8a2e7ef5-65c9-4337-a074-066612c6be96)

   ![Connected](https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/f5dd348e-d64c-4bc2-8bcb-3c6e07afe148)

10. **Run the Notebook**
    - Follow the instructions provided in the notebook for running analyses.

**IMPORTANT:** The first section (Part 0) of all notebooks is dedicated to setting up the Google Colab session. Skip these when running the notebooks locally.

**NOTE:** When running the notebooks this side panel might open, but can be ignored:

![Widget Sidepanel](https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/c945e61a-7c13-4605-ba02-2abc0114eb50)
