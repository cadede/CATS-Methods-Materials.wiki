[previous cell](https://github.com/wgough/CATS-Methods-Materials/wiki/Truncation-(MatlabCATSprhTool-Script-Cell-3))**_Imports:_** 
1) Data file (".mat") created by the "importCATSdata" script with variables: _Adata_, _Atime_, _data_
1) Movietimes files (".mat") created by Cell 1 of the "MainCATSprhTool" script
2) Variable outputs from previous cell

**_Primary Outputs:_**
1) Added/adjusted and saved variables to the INFO (".mat") file: _CellNum_, _camon_, _audon_, _tagslip_, _GPS_, _whaleName_, _tagnum_, _DNorig_, _vidDN_, vidDurs_, _timedif_, _nocam_

**_Important Variables Created:_**
1) _camon_ variable with data for when the camera is on and off
2) _audon_ variable with data for when the audio is on and off
3) _tagslip_ variable with tag slip data positions
4) _GPS_ variable with preliminary GPS locations
5) _whaleName_ variable with the tagged animal's identifying name
6) _DNorig_ variable with timestamps for the orignal data
7) _viddata_ variable structure with metadata about camera data
8) _vidDN_ variable with the start timestamps for each video in the dataset
9) _vidDurs_ variable with the durations for each video in the dataset
10) _timedif_ variable with the offset between the tag time and the actual location time (should be zero)
11) _nocam_ variable that determines if there is camera data in the dataset
12) _synchusingvidtimestamps_ variable that determines how the inertial data was synced with camera data

**_Tutorial:_** 

This cell will align the time stamps from the videos with the data and set up some variables necessary for subsequent steps in the processing. In order for this cell to work properly, make sure that your "...movietimes.mat" file is present in the folder with the rest of your files. If that is the case, run this cell and move on to the [next cell](https://github.com/wgough/CATS-Methods-Materials/wiki/Tag-On-and-Tag-Off-Times-(MainCATSprhTool-Script-Cell-5)).