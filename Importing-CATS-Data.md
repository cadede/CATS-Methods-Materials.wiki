(_Note:_ If you are getting an error - either at this stage or in any of the other processing scripts - that mentions an "**Undefined function or variable...**", this suggests that you have not set up your Matlab environment/path correctly. Make sure that you have added all of your CATS toolkit files and folders to the path by using the "Add folders and subfolders" option at the highest level [possible "CatsMatlabTools" if you downloaded from this Github repository] of your toolkit folder structure. To set up your folder structure automatically when you start Matlab, you could create or edit a startup.m file that is in the default MATLAB directory. This file should contain a line pointing to the tools folder, e.g.: “addpath(genpath(‘C:\Users\Dave\Documents\GitHub\CATS-Methods-Materials\CATSMatlabTools’));”. )

_**Necessary Inputs**_

Downloading data from a CATS tag should result in a number of ".csv" files (the number will depend on the length of your deployment and how you chose to split the data- we recommend splitting the file into files less than 250 MB), a ".txt" file that contains metadata about the data and deployment, a ".ubx" file that is related to the gps sensors on the tag, a ".bin" file, and potentially a ".cfg" file. If they are not grouped automatically during the download, these files should be placed together in a single folder (we recommend calling this folder "raw" to differentiate the data downloaded from the tag from future, processed data. Scripts are set up to look for raw data in this "raw" folder).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%203%20-%20Importing%20Data/Raw%20Files.JPG)

It is good practice to open one of your ".csv" files and make sure that the data fields appear similar to the sample data below. There may be some changes to the column headers or there may be extra columns. Confirm that each column that you expect to contain data does, in fact, contain data. In particular, check the columns related to the accelerometers, gyroscopes, magnetometers, and depth (pressure).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%203%20-%20Importing%20Data/Example%20Data.png)

_Note:_ Missing data in any of these critical columns could lead to significant problems during later processing steps. If you are missing data, try re-downloading the data from the tag and see if that fixes the problem. If not, it might be necessary to come up with individualized work-arounds in the code. For example, missing pressure data would require the creation of a pseudo-tracked depth trace using the orientation data from the inertial sensors (accelerometers/gyroscopes/magnetometers) and an estimate of speed.

_**Code and Outputs**_

In order to use the "importCATSdata" Matlab script to import data in the default form (data will be truncated when a full .csv file passes with no change in depth), begin by typing the following line of code into the command window:
```
data = importCATSdata;
```
or use the following line of code to import the entire dataset if you suspect that there is relevant data near or at the surface for an extended period of time (e.g. a resting whale):
```
data = importCATSdata([],[],[],true);
```
In 95% of circumstances, you will want to use the first (default) method for importing your data which is triggered to stop reading csv files once an entire csv is read where the pressure sensor does not change.

You will be prompted to choose the first ".csv" file in your dataset. Once you have done so, another prompt may ask for the ".txt" file (includes metadata) that downloaded with your data. This ".txt" file may also be found automatically if your files are set up in the recommended structure. Once these have been provided, you may watch the progress of the import by opening the folder with your ".csv" data files and looking for a new duplicated file that has the file type ".csv.csv" (the file with a visible ".csv" label in the image below). This file should be progressively created and deleted for each subsequent file in the dataset. If you have to stop the import for any reason, you _must_ delete this duplicated file before restarting the import.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%203%20-%20Importing%20Data/Import%20Duplicated%20File.JPG)

_Note:_ After the script finishes running, you may see that a ".csv.csv" file still appears in your folder structure, potentially far from the end of your data (e.g. file 17 out of 30). This typically means that the data stopped importing at this location and determined that any data after that point was off of the whale and not necessary to import. If you have unique circumstances (whale logging at the water's surface) and would like to import your entire dataset, look higher up on this page and run the second line of code that includes the square brackets.

Once the import is complete, it will output a ".mat" file that contains three variables: The accelerometer data at the original sample rate ("Adata"), the time stamps for each datapoint in "Adata" ("Atime"), and a table of all data variables sampled at the highest non-accelerometer sample rate ("data"). The reason for this differentiation is that the accelerometers are typically sampled at a higher rate (e.g. 400 Hz) while the other sensors are sampled at 50 Hz. The 400 Hz accelerometer data is used for a select few purposes throughout the data processing (the most important being the calculation of speed using the "jiggle" method; [Cade et al., 2018](https://jeb-biologists-org.stanford.idm.oclc.org/content/221/2/jeb170449)) while the 50 Hz sample rate is high enough for other purposes while keeping the file sizes and processing time low. Checking the "data" variable should show similar columns to those in the raw ".csv" data files. If there are any noticeable discrepancies, you may need to rerun the import or manually adjust the code. Once you are happy that the data has imported properly, you are ready to move on to subsequent processing steps.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%203%20-%20Importing%20Data/Import%20Output%20Mat%20File.JPG)

_Note:_ The data importation procedure assumes that the accelerometer datastream has the highest sample-rate. If this is not the case or if your accelerometer data was sampled at a low rate (e.g. anything below 10Hz), you may experience problems with the script. A current fix for this issue is to manually input the sample-rate of your imported data with the input variable "FS" within the importCATSdata function.