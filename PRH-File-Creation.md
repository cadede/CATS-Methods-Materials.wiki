**_CATSprh Script Cell 2 - Data Import_**

Once you have completed the video processing step (or if your deployment does not contain videos), move on to the second cell of the CATSprh script. Before running this cell, you will have to create a "header" file by filling in a provided ".xls" template with metadata about the deployment and information about tag slips. Start by naming this file with the deployment ID (e.g. "mn170920-55"). In order to set this file up correctly, you will have to add in the deployment ID, the tag number, the location (latitude and longitude) where the animal was tagged, any time offset to account for time zone errors (typically this is 0 if the tag was set to the proper time zone correlated with deployment location), and the video number and time of any tag slips. For these tag slips, "Time1" is the first moment (in the video time) where the tag began to slip and "Time2" is he first moment when the tag stops moving. A time of 00:00.000 can be used for both times if a slip occurs before the numbered video begins. A filled-in example of the "header" file is shown below. 

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/Header%20File.JPG)

Once you have created the "header" file, run the second cell of the CATSprh script and it will request the ".mat" file from the data importation process and the "header" file that you just created. This cell should finish quickly and allow you to move on to the third cell.

_**CATSprh Script Cell 3 - Truncation**_

This cell will truncate the data in order to lower the file size and remove unnecessary segments (e.g. if the tag was turned/left on for a long period on the boat before/after the deployment). Run this cell and the following graph will appear with the depth and accelerometer data plotted. The data within the yellow box will be included and any white portions will be removed. If you are satisfied with the automatically generated period (some short amount of extra data is fine on both ends of the deployment), press enter twice to lock in your selection. If you would like to change the selection, follow the on-screen prompts (press enter, then press either the 1 or 2 keys to change the start or end of the selection, respectively.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/Truncation%201.jpg)

Once you have locked in your selection, another graph will appear showing the new, truncated depth trace (shown below) and the command window will display the new "data start" and "data end" dates/times. You will also be asked to provide the calibration file for the tag being used. This will be important for later processing steps.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/Truncation%202%20Output.jpg)

Check both the graphical and text outputs and make sure that they align with your expectations and haven't truncated anything important from the time period on the whale. Once you are satisfied, move on to the fourth cell.

_Note:_ This cell will also create an "...INFO.mat" file which will save all relevant variables and processing data and allow you to return to a later point in the prh creation process if you have to quit or restart for any reason.

_**CATSprh Script Cell 4 - Syncing Video and Data**_

This cell will align the time stamps from the videos with the data and set up some variables necessary for subsequent steps in the processing. In order for this cell to work properly, make sure that your "...movietimes.mat" file is present in the folder with the rest of your files. If that is the case, run this cell and move on to the fifth cell.

_**CATSprh Script Cell 5 - Tag On/Off Times**_

This cell will allow you to choose the exact moments when the tag is deployed (tag on) and when the tag falls off of the animal (tag off). Run the cell and a graph will appear that looks similar to the previous graph in the third cell (choosing your truncation period) with the depth and acceleration plotted (see figure below). This time, however, the overlaid yellow box denotes the time that the tag is on the whale. 

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/TagOnOff%201.jpg)

Zoom in to the edges of the box (right clicking with the mouse will zoom) and left click to change the boundaries. For the starting boundary, you will typically be looking near for a large acceleration spike that directly proceeds a change in the overall magnitude and visual shape of the accelerometer signal (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/TagOnOff%202.jpg)

For the ending boundary, you will typically be looking for a similarly large acceleration spike (and change in the magnitude/shape of the acceleromater signal) that corresponds to a shift in the depth trace from curving to a straight upward trend (if the tag fell off at depth and is floating towards the surface) or a period of zero depth (if the tag fell off at the surface or during a breach). See the figure below for an example of this ending boundary.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/TagOnOff%203.jpg)

Once you have chosen your boundaries, press enter to lock in your selection. The command window will now display the "Tagon" and "Tagoff" date/times as well as the the total "Cam(era) Time" and "Aud(io) Time" (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/TagOnOff%204.JPG)

If you are satisfied with your boundaries and text output, move on to the sixth cell.

_**CATSprh Script Cell 6 - Preliminary Calibrations**_

This cell is the first time that the calibrated and decimated data variables for the gyroscope, accelerometer, and magnetometer (Gt, At, and Mt) are created. In this case, all three variables are created in the tag orientation frame (denoted by the "t") and calibrated using the bench calibrations that were created in advance and inputed earlier while running the fourth cell. This cell will also calibrate the depth (pressure) and display a plot of both the calibrated and uncalibrated pressure trace. Run the cell, then zoom in and click either 1 (uncalibrated) or 2 (calibrated) to choose which version has a baseline closer to zero (see figure below).

_Note:_ If the following warning appears: _"wrldmagm.m" is not present or is throwing an error, input declination (deg), inclination (deg below horizon) and magnetic field strength (nanoTeslas)_, you will have to navigate to the website [linked](https://www.ngdc.noaa.gov/geomag/calculators/magcalc.shtml#igrfwmm) in the following line of code to manually choose your declination, inclination, and magnetic field strength based on your global position.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/InSituCal%201.jpg)

Click enter to lock in your selection and a second graph will be created showing the magnetometer ("Mt bench cal"), accelerometer ("At bench cal"), and depth ("Temp bench cal") data. The field strength of the magnetometer should be the same at all times, so a good magnetometer calibration should have a consistent and relatively flat black line (overall field strength). For the accelerometer, we want the black line to remain near 1 whenever there are no specific acceleration spikes occuring. In the figure below, we can see that the magnetometer calibration is poor, but the accelerometer calibration is good. These will both be improved in the subsequent processing steps using more robust _in situ_ calibrations.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/InSituCal%202.jpg)

Check to make sure that there are no large spikes within the data or any long periods without data (flat lines). Once you are satisfied, continue to the seventh cell.

_**CATSprh Script Cell 7a/b - In Situ Calibrations**_

This is split into two cells that pertain to the _in situ_ calibrations of the accelerometer (7a) and the magnetometer (7b). Run the cell 7a and the command window will display two attempts at calibrating the accelerometer data (At): the first is unbounded and the second is bounded. The cell will also produce a graph with a top subplot showing all axes of the accelerometer data under two calibration conditions: the bench calibration output from the sixth cell and a new spherical calibration (see figure below). Zoom in and check this subplot to make sure that there are no drastic changes between the calibrations in each axis. To determine which calibration is more accurate, check the second subplot to see which overeall accelerometer signal has an average value that is closer to 1. Another option is to return to the command window and check the "At median" and "At_sphericalcal median" and see which value is closer to 1. Once you have decided on a calibration, click either 1 (bench cal) or 2 (spherical cal).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/InSituCal%203.jpg)

Once you are finished with cell 7a, move on and run cell 7b to calibrate the magnetometer. Similar to the previous cell, this cell will attempt to calibrate the magnetometer using two different methods (bound and unbound) and then display a graph showing the comparison. The top subplot shows the same bench calibration method used previously in the sixth cell while the bottom subplot shows the new spherical calibration method. In the figure below, the spherical calibration results in a much flatter and more even field strength (black line), suggesting that it is more accurate.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/InSituCal%204.jpg)

At this point in the processing, the At and Mt variables have been calibrated. Once you are satisfied with this process, move on to the eighth cell.

_**CATSprh Script Cell 8 - Whale Orientation Frame**_

This cell transitions and calibrates the data into the orientation frame of the animal using surfacing and dive periods. If the tag slips at any point during the deployment, this cell allows you to find those instances and define multiple calibration periods to account for changing tag orientations relative to the animal. Run this cell and it will display a graph with two subplots (see figure below). The top subplot includes the depth trace with tag slips (black lines yellow boxes for longer duration slips) and camera periods (green horizontal lines) marked. These tag slips are taken from the "header" file that was provided in the second cell. The bottom subplot includes the values of each axis during surfacings. If all three of these lines are nearly horizontal with little deviation, that is a good sign that your tag did not slip or slipped only minorly. In the figure below, you can see some major deviations that correspond with tag slips.

**Add 