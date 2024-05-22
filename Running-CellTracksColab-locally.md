## Before you start

* Download the CellTracksColab folder from Github
* Have Jupyter installed 
* Have your data organized as shown in [Data requirement and supported software](https://github.com/CellMigrationLab/CellTracksColab/wiki/Data-requirements-and-supported-software)

## Import the Environment (only needed the first time)
1. Open Anaconda prompt 
2. Navigate to the celltrackscolab folder downloaded from GitHub using `cd C:\...`
3. Import the environment 
`conda env create -f environment.yml`

(For information how to import the environment through the Anaconda GUI check the [Anaconda tutorial here ](https://docs.anaconda.com/free/navigator/tutorials/manage-environments/#:~:text=At%20the%20bottom%20of%20the%20environments%20list%2C%20select%20Import.,or%20use%20the%20existing%20name))
***
## Run the notebook in **Jupyter lab**
1. Navigate to the your celltrackscolab folder e.g.:
`cd C:/Users/.../CellTracksColab`
2. Activate the environment :`activate celltracks`
3. Start jupyter lab: `jupyter lab`
> ![image](https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/b7b232b1-9464-4498-ba69-05e72b745fda)
4. The landing page will open in your browser
> <img width="960" alt="image" src="https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/22560905-8448-4a3d-88e0-4934b2a90e77">

5. Open the notebook you want to run 
> <img width="960" alt="image" src="https://github.com/CellMigrationLab/CellTracksColab/assets/158022513/99c3cf68-381d-4768-a02e-fafef7f7cc33">
***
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