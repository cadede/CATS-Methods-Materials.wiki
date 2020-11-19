_**Necessary Inputs**_

Downloading data from a CATS tag should result in a number of ".csv" files (the number will depend on the length of your deployment and how you chose to split the data), a ".txt" file that contains metadata about the data and deployment, a ".ubx" file that is related to the gps sensors on the tag, a ".bin" file, and potentially a ".cfg" file. If they are not grouped automatically during the download, these files should be placed together in a single folder (you may call this folder "raw" for ease of use in subsequent steps).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%203%20-%20Importing%20Data/Raw%20Files.JPG)

Open one of your ".csv" files and make sure that the data fields appear similar to the sample data below. There may be some changes to the column headers or there may be extra columns. Confirm that each column that you expect to contain data does, in fact, contain data. In particular, check the columns related to the accelerometers, gyroscopes, magnetometers, and depth (pressure).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%203%20-%20Importing%20Data/Example%20Data.png)

_Note:_ Missing data in any of these critical columns could lead to significant problems during later processing steps. If you are missing data, try re-downloading the data from the tag and see if that fixes the problem. If not, it might be necessary to come up with individualized work-arounds in the code. For example, missing pressure data would require the creation of a pseudo-tracked depth trace using the orientation data from the inertial sensors (accelerometers/gyroscopes/magnetometers).

_**Code and Outputs**_

Open the "importCATSdata" Matlab sript and click the "Run" button to start the importing process. You will be prompted to choose the first ".csv" file in your dataset. Once you have done so, another prompt will ask for the ".txt" file (includes metadata) that downloaded with your data. Once these have been provided, you may watch the progress of the import by opening the folder with your ".csv" data files and looking for a new duplicated file that has the file type ".csv.csv" (the file with a visible ".csv" label in the image below). This file should be progressively created and deleted for each subsequent file in the dataset. If you have to stop the import for any reason, you _must_ delete this duplicated file before restarting the import.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%203%20-%20Importing%20Data/Import%20Duplicated%20File.JPG)

Once the import is complete, it will output a ".mat" file contains three variables: The accelerometer data at the original sample rate ("Adata"), the time stamps for each datapoint in "Adata" ("Atime), and a table of all data variables sampled at the highest non-accelerometer sample rate ("data"). The reason for this differentiation is that the accelerometers are typically sampled at 400 Hz while the other sensors are sampled at 50 Hz. The 400 Hz accelerometer data is used for a select few purposes throughout the data processing (the most important being the calculation of speed using the "jiggle" method; [Cade et al., 2018](https://jeb-biologists-org.stanford.idm.oclc.org/content/221/2/jeb170449)) while the 50 Hz sample rate is high enough for other purposes while keeping the file sizes and processing time low. Checking the "data" variable should show similar columns to those in the raw ".csv" data files. If there are any noticeable discripancies, you may need to rerun the import or manually adjust the code. Once you are happy that the data has imported properly, you are ready to move on to subsequent processing steps.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%203%20-%20Importing%20Data/Import%20Output%20Mat%20File.JPG)