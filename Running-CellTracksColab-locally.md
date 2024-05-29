Google Colab, while user-friendly, has some limitations, especially concerning data upload, data privacy, and reliance on Google's cloud services. To address these concerns, we offer the following options for running CellTracksColab locally: Jupyter Notebooks or using the Google Colab API with a local runtime.

## Options for Running CellTracksColab Locally

### 1. **Jupyter Notebooks**: 
   - **Full Privacy**: Running the platform locally using Jupyter Notebooks ensures complete data privacy, as the data, code and analysis are kept on your local machine.
   - **Offline analysis**: After installing CellTracksColab, this option allows for local analysis without requiring internet connection.
   - **Code Visibility**: Although Jupyter Notebooks do not natively support hiding code, we have encapsulated the visible code within external functions. This significantly improves the clarity of the user interface and reduces potential intimidation for non-programmers, making the platform more user-friendly for all.

### 2. **Google Colab with Local Runtime**:
   - **Hybrid Solution**: This approach leverages Google Colab's user-friendly interface while running computations on your local resources. This mitigates data privacy concerns and reduces dependency on Google's cloud services and data sharing.

## 📹 **Video Tutorials**

<table>
<tr>
<td>
<a href="https://youtu.be/9vU8vjgTKqI" target="_blank">
<img src="https://img.youtube.com/vi/9vU8vjgTKqI/0.jpg" alt="CellTracksColab in Jupyter lab">
</a>
<p style="text-align: center;">Tutorial: Using CellTracksColab locally with Jupyter</p>
</td>
<td>
<a href="https://youtu.be/xZyVT2w15_c" target="_blank">
<img src="https://img.youtube.com/vi/xZyVT2w15_c/0.jpg" alt="CellTracksColab in locally with Google Colab">
</a>
<p style="text-align: center;">Tutorial: Using CellTracksColab Locally with Google Colab</p>
</td>
</tr>
</table>

## Getting Started

### 1. Download the CellTracksColab Folder from GitHub
- Visit the [CellTracksColab GitHub repository](https://github.com/CellMigrationLab/CellTracksColab).
- Click on the green "Code" button and select "Download ZIP".
- Extract the downloaded ZIP file to a location on your computer.

### 2. Install Anaconda
- Anaconda is a distribution of Python and R for scientific computing and data science.
- [Download Anaconda](https://www.anaconda.com/products/distribution#download-section) for your operating system.
- Follow the [installation instructions](https://docs.anaconda.com/anaconda/install/) for your operating system.

### 3. Install CellTracksColab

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
   - For information on how to install an environment through the Anaconda GUI, check the [Anaconda tutorial here](https://docs.anaconda.com/free/navigator/tutorials/manage-environments/#:~:text=At%20the%20bottom%20of%20the%20environments%20list%2C%20select%20Import.,or%20use%20the%20existing%20name).

## Running CellTracksColab Notebooks in **Jupyter Lab**

1. **Navigate to the CellTracksColab Folder**
   - Open Anaconda Prompt and navigate to your CellTracksColab folder using the `cd` command. For example:
     ```bash
     cd C:/Users/YourUsername/Path/To/CellTracksColab
     ```
   - Replace `C:/Users/YourUsername/Path/To/CellTracksColab` with the actual path to the folder on your computer.

2. **Activate the CellTracksColab Environment**
   - Activate the environment by running the following command:
     ```bash
     conda activate celltrackscolab
     ```

3. **Start Jupyter Lab**
   - Start Jupyter Lab by typing:
     ```bash
     jupyter lab
     ```
   - Jupyter Lab will open in your default web browser. You should also see a landing page similar to the image below:

   ![Landing Page](https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/b7b232b1-9464-4498-ba69-05e72b745fda)
   
   - On this landing page, you will find the URL (Local Runtime Address) with a port (*e.g.*, `8888`) and a token that can be used to interact with Jupyter Lab in your preferred web browser.

   <img src="https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/f127d3d1-ab9c-4917-a7ab-ef1a2e450233" alt="Copy Runtime Address" width="80%">

4. **Open the Notebook You Want to Run**
   - Int he web browser, navigate to the notebook you want to run and open it by double-clicking it. The interface should look similar to the image below:
     
    <img src="https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/22560905-8448-4a3d-88e0-4934b2a90e77" alt="Notebook Interface" width="80%">

   - And the opened notebook should look like this:

    <img src="https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/99c3cf68-381d-4768-a02e-fafef7f7cc33" alt="Opened Notebook" width="80%">

5. **IMPORTANT notes when using the notebooks**

  - ⚠️  The first section (Part 0) of all notebooks is dedicated to setting up the Google Colab session. **Skip these when running the notebooks locally**.

  - ⚠️ **NOTE:** ⚠️  In Jupyter Lab some of the generated plots may be displayed in the log window, which is minimized at the bottom of your screen. To see the plots enlarge your log window:

     - Find the minimized log window in the bottom left corner and let it open to see the plots being generated.

       <img src="https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/4cc9eaf8-89f1-4567-b543-467ff162a928" alt="Minimized log window" width="45%">
       <img src="https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/326a2637-b5f3-44f4-8bb2-e0ef37ed249b" alt="Opened log window" width="50%"> 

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
3. **Start Jupyter Lab and copy the Local Runtime Address**
   - Start Jupyter Lab.
     ```bash
     jupyter lab
     ```
   - Jupyter will open in your browser. Please ignore it and go back to your Anaconda Prompt. There, copy the URL with the local runtime 

   ![Copy Runtime Address](https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/f127d3d1-ab9c-4917-a7ab-ef1a2e450233)

4. **Open the Desired Notebook in Google Colab**
   - Go to the [start page of this wiki](https://github.com/CellMigrationLab/CellTracksColab/wiki) and open the desired notebook in Google Colab or upload one of your local notebooks to Google Colab. 
   - ⚠️ **NOTE:** The notebook from Google Colab is not stored locally on your machine. Therefore, we strongly recommend you download or save it from Colab once the analysis is concluded.

5. **Connect to Local Runtime from Colab**
   - In Google Colab, click on the "Connect" button in the top right corner, then select "Connect to local runtime."
   - Paste the URL of your local runtime copied from the console and click "Connect."

     <img src="https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/1873524b-9256-4f47-8128-74e6b9de0b69" alt="Connect to Local Runtime" width="60%"> 
   
   - Allow Google Colab to connect to your local runtime.

     <img src="https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/8a2e7ef5-65c9-4337-a074-066612c6be96" alt="Confirm Connection" width="50%"> 
     <img src="https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/f5dd348e-d64c-4bc2-8bcb-3c6e07afe148" alt="Connected" width="45%"> 

6. **Run the Notebook**
    - Follow the instructions provided in the notebook for running analyses.
    - ⚠️ **IMPORTANT:** The first section (Part 0) of all notebooks is dedicated to setting up the Google Colab session. Skip these when running the notebooks locally.
    - ⚠️ **NOTE:** The notebook from Google Colab is not stored locally on your machine. Therefore, we strongly recommend you download or save it from Colab once the analysis is concluded.
    - ⚠️ **NOTE:** When running the notebooks this side panel might open, but can be ignored:

      ![Widget Sidepanel](https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/c945e61a-7c13-4605-ba02-2abc0114eb50)

## Troubleshooting with using Google Colab with Local Runtime:

To use a local runtime, Google Colab connects with HTTP. This traffic may not be enabled by default in some operating systems and browsers. To do so, an additional installation may be required: 
1. **Install Jupyter HTTP Over WebSockets in the CellTracksColab Environment**
   - Activate the CellTracksColab Environment using the Anaconda Prompt or the terminal and install the `jupyter_http_over_ws` Python package.
     ```bash
     conda activate celltrackscolab
     pip install jupyter_http_over_ws
     ```

2. **Enable the Extension**
   - Enable the Jupyter HTTP over WebSockets extension:
     ```bash
     jupyter server extension enable --py jupyter_http_over_ws
     ```

3. **Start Jupyter Notebook with Google Colab Access**
   - Follow the same steps as in the section [using Google Colab with Local Runtime](./#running-the-celltrackscolab-notebook-in-google-colab-with-local-runtime), but rather than starting Jupyter Lab alone, you need to enable the connection with Google Colab:
     ```bash
     jupyter notebook --NotebookApp.allow_origin='https://colab.research.google.com' --port=8888 --NotebookApp.port_retries=0
     ```
     ![Console Output](https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/1730bea9-5dc5-4b43-96fd-b15cb960bce0)
   
   - Now you can follow the steps 4-6 from the previous section [Running the CellTracksColab Notebook in Google Colab with Local Runtime](./#running-the-celltrackscolab-notebook-in-google-colab-with-local-runtime).

⚠️ If you are still unable to connect make sure that your **add blocker and any other privacy-enhancing tools in your browser are disabled** for Google Colab to allow the connection with your local computing system.