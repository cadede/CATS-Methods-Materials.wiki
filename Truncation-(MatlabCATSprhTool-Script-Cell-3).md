**_Imports:_** 
1) Data file (".mat") created by the "importCATSdata" script with variables: _Adata_, _Atime_, _data_
2) Calibration file (".mat") created in by the "calibateCATS" script
3) Variable outputs from [previous cell](https://github.com/wgough/CATS-Methods-Materials/wiki/Data-Import-and-INFO-File-Creation-(MainCATSprhTool-Script-Cell-2))

**_Primary Outputs:_**
1) Added/adjusted and saved variables to the INFO (".mat") file: _CellNum_, _CAL_, _df_, _ofs_, _Afs_
2) Truncated data file (".mat")

**_Important Variables Created:_**
1) _CAL_ variable with calibration information from the provided calibration file (".mat").
2) _df_, _ofs_, and _Afs_ variables with sample rates for the truncated, original, and accelerometer data
3) _Hzs_ variable with sample rate metadata and individual sample rate variables: _accHz_, _GPSHz_, _gyrHz_, _IHz_, _magHz_, _pHz_, _T1Hz_, _THz_
4) _ODN_ variable with the original (non-truncated) data start time and date
5) _calfileloc_ and _cf_ variables with the file path for the calibration file folder
6) _folder_ variable with file path for the raw tag data file folder
7) _rootDIR_ variable with the root file path
8) _UTC_ variable with the UTC time offset for the tagging location

**_Tutorial:_** 
 
This cell will truncate the data in order to lower the file size and remove unnecessary segments (e.g. if the tag was turned/left on for a long period on the boat before or floating in the water after the deployment). Run this cell and the following graph will appear with the depth and accelerometer data plotted. The data within the yellow box will be included and any white portions will be removed. If you are satisfied with the automatically generated period (some short amount of extra data is fine on both ends of the deployment), press enter twice to lock in your selection. If you would like to change the selection, follow the on-screen prompts (press enter, then press either the 1 or 2 keys to change the start or end of the selection, respectively.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/Truncation%201.jpg)

Once you have locked in your selection, another graph will appear showing the new, truncated depth trace (shown below) and the command window will display the new "data start" and "data end" dates/times. If the calibration files are not on your Matlab path, you may be asked to provide the calibration file for the tag being used. If the calibration files are on your Matlab path, the script will pull in your calibration file automatically. In either case, a _CAL_ variable structure will be created in the INFO file that will be important for later processing steps.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/Truncation%202%20Output.jpg)

Check both the graphical and text outputs and make sure that they align with your expectations and haven't truncated anything important from the time period on the whale. Once you are satisfied, move on to the [next cell](https://github.com/wgough/CATS-Methods-Materials/wiki/Syncing-Video-and-Data-(MainCATSprhTool-Script-Cell-4)).

NOTE: from here on out, this "truncate" file will be the basis of start and stop times of the data files.  If you recreate the truncate file, you will need to also redo any subsequent steps or processing.