**_Inputs:_** 
1) Data file (".mat") created by the "[importCATSdata](https://github.com/wgough/CATS-Methods-Materials/wiki/Importing-CATS-Data)" script with variables: _Adata_, _Atime_, _data_
2) Metadata "header" file (".xls") created by user

**_Primary Outputs:_**
1) Metadata "INFO" file (".mat")

**_Important Variables Created:_**
1) _CellNum_ variable detailing the last cell completed in the PRH creation process
2) _filename_ and _fileloc_ variables with the location of the data file (".mat")
3) _decfac_ variable with the decimation factor of the data
4) _headers_ variable with a fully imported version of your "header" file
5) _tagnum_ variable with the tag number

**_Tutorial:_** 
 
If your deployment has videos, you can run this after processing the video data (Cell 1 of the "MainCATSprhTool" script). Otherwise, you can start with this cell. Note that cell 1 is the only one that can be skipped if you don't have video, all other cells should be run as they create dummy variables for any missing data.

Before running cell 2, you will have to create a "header" file by filling in a ".xls" template (provided in CATSMatlabTools folder) with metadata about the deployment and optional information about tag slips (one benefit of the camera is identification of precise times of tag slips sometimes, but we can get a reasonable estimate from the accelerometer data as well, so including tag slip information is optional). Start by naming this file with the deployment ID (e.g. "mn170920-55"). In order to set this file up correctly, you will have to add in the deployment ID, the tag number, the location (latitude and longitude) where the animal was tagged, any time offset to account for time zone or other time offset errors (typically this is 0 if the tag was set to the proper time zone correlated with deployment location), and the video number and time of any tag slips. For these tag slips, "Time1" is the first moment (in the video time) where the tag began to slip and "Time2" is the first moment when the tag stops moving. A time of 00:00.000 can be used for both times if a slip occurs before the numbered video begins. A filled-in example of the "header" file is shown below. 

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/Header%20File.JPG)

_Note:_ You will have an opportunity to add/remove/change your tag slip positions later on in the prh creation process, so do not worry if you miss a tag slip during this step.

Once you have created the "header" file, run this cell and it will request the ".mat" file from the data import process and the "header" file that you just created. This cell should finish quickly and allow you to move on to the next cell. It will also create an "...INFO.mat" file which will save all relevant variables and processing data and allow you to return to a later point in the prh creation process if you have to quit or restart for any reason.

If you have to close Matlab and/or restart the prh processing partway through, you will run this cell (Cell 2) again and it will import the data and INFO file and indicate how far you are into the PRH process: "_Prhfile created through step number # (can start at subsequent step)._" You can then move forward to the [next cell](https://github.com/wgough/CATS-Methods-Materials/wiki/Truncation-(MatlabCATSprhTool-Script-Cell-3)) and keep processing from there.