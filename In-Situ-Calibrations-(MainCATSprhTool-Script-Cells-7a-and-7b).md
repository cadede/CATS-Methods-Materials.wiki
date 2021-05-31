**_Imports:_** 
1) Data file (".mat") created by the "importCATSdata" script with variables: _Adata_, _Atime_, _data_
2) Variable outputs from [previous cell](https://github.com/wgough/CATS-Methods-Materials/wiki/Preliminary-Calibrations-(MainCATSprhTool-Script-Cell-6))

**_Primary Outputs:_**
1) Added/adjusted and saved variables to the INFO (".mat") file: _CellNum_, _CAL_

**_Important Variables Created:_**
1) _Acal_ variable structure with accelerometer calibration metadata
2) _At_bench_ variable with accelerometer data calibated with the bench calibration 
3) _At_mag_ variable with accelerometer data calibrated with the spherical calibration
4) _Mcal_ variable structure with magnetometer calibration metadata
5) _Mt_ variable with a calibrated and decimated version of the magnetometer data
6) _Mt_mag_ variable with magnetometer data calibrated with the spherical calibration

**_Tutorial:_** 

This portion of the process is split into two cells that pertain to the _in situ_ calibrations of the accelerometer (7a) and the magnetometer (7b). Run the cell 7a and the command window will display two attempts at calibrating the accelerometer data (At): the first is unbounded and the second is bounded. The cell will also produce a graph with a top subplot showing all axes of the accelerometer data under two calibration conditions: the bench calibration output from the sixth cell and a new spherical calibration (see figure below). Zoom in and check this subplot to make sure that there are no drastic changes between the calibrations in each axis. To determine which calibration is more accurate, check the second subplot to see which overeall accelerometer signal has an average value that is closer to 1. Another option is to return to the command window and check the "At median" and "At_sphericalcal median" and see which value is closer to 1. Once you have decided on a calibration, click either 1 (bench cal) or 2 (spherical cal).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/InSituCal%203.jpg)

Once you are finished with cell 7a, move on and run cell 7b to calibrate the magnetometer. Similar to the previous cell, this cell will attempt to calibrate the magnetometer using two different methods (bound and unbound) and then display a graph showing the comparison. The top subplot shows the same bench calibration method used previously in the sixth cell while the bottom subplot shows the new spherical calibration method. In the figure below, the spherical calibration results in a much flatter and more even field strength (black line), suggesting that it is more accurate.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/InSituCal%204.jpg)

At this point in the processing, the At and Mt variables have been calibrated. Once you are satisfied with this process, move on to the [next cells](https://github.com/wgough/CATS-Methods-Materials/wiki/Whale-Orientation-Frame-(MainCATSprhTool-Script-Cells-8.1-and-8.2)).