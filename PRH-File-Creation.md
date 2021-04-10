**_MainCATSprhTool Script Cell 2 - Data Import_**

Once you have completed the video processing step (or if your deployment does not contain videos), move on to the second cell of the "MainCATSprhTool" script. Before running this cell, you will have to create a "header" file by filling in a provided ".xls" template with metadata about the deployment and information about tag slips. Start by naming this file with the deployment ID (e.g. "mn170920-55"). In order to set this file up correctly, you will have to add in the deployment ID, the tag number, the location (latitude and longitude) where the animal was tagged, any time offset to account for time zone errors (typically this is 0 if the tag was set to the proper time zone correlated with deployment location), and the video number and time of any tag slips. For these tag slips, "Time1" is the first moment (in the video time) where the tag began to slip and "Time2" is he first moment when the tag stops moving. A time of 00:00.000 can be used for both times if a slip occurs before the numbered video begins. A filled-in example of the "header" file is shown below. 

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/Header%20File.JPG)

_Note:_ You will have an opportunity to add/remove/change your tag slip positions later on in the prh creation process, so do not worry if you miss a tag slip during this step.

Once you have created the "header" file, run the second cell of the "MainCATSprhTool" script and it will request the ".mat" file from the data importation process and the "header" file that you just created. This cell should finish quickly and allow you to move on to the third cell.

_Note:_ This cell will also create an "...INFO.mat" file which will save all relevant variables and processing data and allow you to return to a later point in the prh creation process if you have to quit or restart for any reason.

_**MainCATSprhTool Script Cell 3 - Truncation**_

This cell will truncate the data in order to lower the file size and remove unnecessary segments (e.g. if the tag was turned/left on for a long period on the boat before/after the deployment). Run this cell and the following graph will appear with the depth and accelerometer data plotted. The data within the yellow box will be included and any white portions will be removed. If you are satisfied with the automatically generated period (some short amount of extra data is fine on both ends of the deployment), press enter twice to lock in your selection. If you would like to change the selection, follow the on-screen prompts (press enter, then press either the 1 or 2 keys to change the start or end of the selection, respectively.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/Truncation%201.jpg)

Once you have locked in your selection, another graph will appear showing the new, truncated depth trace (shown below) and the command window will display the new "data start" and "data end" dates/times. You will also be asked to provide the calibration file for the tag being used. This will be important for later processing steps.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/Truncation%202%20Output.jpg)

Check both the graphical and text outputs and make sure that they align with your expectations and haven't truncated anything important from the time period on the whale. Once you are satisfied, move on to the fourth cell.

_**MainCATSprhTool Script Cell 4 - Syncing Video and Data**_

This cell will align the time stamps from the videos with the data and set up some variables necessary for subsequent steps in the processing. In order for this cell to work properly, make sure that your "...movietimes.mat" file is present in the folder with the rest of your files. If that is the case, run this cell and move on to the fifth cell.

_**MainCATSprhTool Script Cell 5 - Tag On/Off Times**_

This cell will allow you to choose the exact moments when the tag is deployed (tag on) and when the tag falls off of the animal (tag off). Run the cell and a graph will appear that looks similar to the previous graph in the third cell (choosing your truncation period) with the depth and acceleration plotted (see figure below). This time, however, the overlaid yellow box denotes the time that the tag is on the whale. 

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/TagOnOff%201.jpg)

Zoom in to the edges of the box (right clicking with the mouse will zoom) and left click to change the boundaries. For the starting boundary, you will typically be looking near for a large acceleration spike that directly proceeds a change in the overall magnitude and visual shape of the accelerometer signal (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/TagOnOff%202.jpg)

For the ending boundary, you will typically be looking for a similarly large acceleration spike (and change in the magnitude/shape of the acceleromater signal) that corresponds to a shift in the depth trace from curving to a straight upward trend (if the tag fell off at depth and is floating towards the surface) or a period of zero depth (if the tag fell off at the surface or during a breach). See the figure below for an example of this ending boundary.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/TagOnOff%203.jpg)

Once you have chosen your boundaries, press enter to lock in your selection. The command window will now display the "Tagon" and "Tagoff" date/times as well as the the total "Cam(era) Time" and "Aud(io) Time" (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/TagOnOff%204.JPG)

If you are satisfied with your boundaries and text output, move on to the sixth cell.

_**MainCATSprhTool Script Cell 6 - Preliminary Calibrations**_

This cell is the first time that the calibrated and decimated data variables for the gyroscope, accelerometer, and magnetometer (Gt, At, and Mt) are created. In this case, all three variables are created in the tag orientation frame (denoted by the "t") and calibrated using the bench calibrations that were created in advance and inputed earlier while running the fourth cell. This cell will also calibrate the depth (pressure) and display a plot of both the calibrated and uncalibrated pressure trace. Run the cell, then zoom in and click either 1 (uncalibrated) or 2 (calibrated) to choose which version has a baseline closer to zero (see figure below).

_Note:_ If the following warning appears: _"wrldmagm.m" is not present or is throwing an error, input declination (deg), inclination (deg below horizon) and magnetic field strength (nanoTeslas)_, you will have to navigate to the website [linked](https://www.ngdc.noaa.gov/geomag/calculators/magcalc.shtml#igrfwmm) in the following line of code to manually choose your declination, inclination, and magnetic field strength based on your global position.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/InSituCal%201.jpg)

Click enter to lock in your selection and a second graph will be created showing the magnetometer ("Mt bench cal"), accelerometer ("At bench cal"), and depth ("Temp bench cal") data. The field strength of the magnetometer should be the same at all times, so a good magnetometer calibration should have a consistent and relatively flat black line (overall field strength). For the accelerometer, we want the black line to remain near 1 whenever there are no specific acceleration spikes occuring. In the figure below, we can see that the magnetometer calibration is poor, but the accelerometer calibration is good. These will both be improved in the subsequent processing steps using more robust _in situ_ calibrations.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/InSituCal%202.jpg)

Check to make sure that there are no large spikes within the data or any long periods without data (flat lines). Once you are satisfied, continue to the seventh cell.

_**MainCATSprhTool Script Cell 7a/b - In Situ Calibrations**_

This portion of the process is split into two cells that pertain to the _in situ_ calibrations of the accelerometer (7a) and the magnetometer (7b). Run the cell 7a and the command window will display two attempts at calibrating the accelerometer data (At): the first is unbounded and the second is bounded. The cell will also produce a graph with a top subplot showing all axes of the accelerometer data under two calibration conditions: the bench calibration output from the sixth cell and a new spherical calibration (see figure below). Zoom in and check this subplot to make sure that there are no drastic changes between the calibrations in each axis. To determine which calibration is more accurate, check the second subplot to see which overeall accelerometer signal has an average value that is closer to 1. Another option is to return to the command window and check the "At median" and "At_sphericalcal median" and see which value is closer to 1. Once you have decided on a calibration, click either 1 (bench cal) or 2 (spherical cal).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/InSituCal%203.jpg)

Once you are finished with cell 7a, move on and run cell 7b to calibrate the magnetometer. Similar to the previous cell, this cell will attempt to calibrate the magnetometer using two different methods (bound and unbound) and then display a graph showing the comparison. The top subplot shows the same bench calibration method used previously in the sixth cell while the bottom subplot shows the new spherical calibration method. In the figure below, the spherical calibration results in a much flatter and more even field strength (black line), suggesting that it is more accurate.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/InSituCal%204.jpg)

At this point in the processing, the At and Mt variables have been calibrated. Once you are satisfied with this process, move on to the eighth cell.

_**MainCATSprhTool Script Cell 8.1/8.2 - Whale Orientation Frame**_

Once again, this processing step is split into two cells that transition and calibrate the data into the orientation frame of the animal using surfacing and dive periods. If the tag slips at any point during the deployment, these cells allow you to find those instances and define multiple calibration periods to account for changing tag orientations relative to the animal. Run cell 8.1 and it will display a graph with two subplots (see figure below). The top subplot includes the depth trace with tag slips (black lines yellow boxes for longer duration slips) and camera periods (green horizontal lines) marked. These tag slips are taken from the "header" file that was provided in the second cell. The bottom subplot includes the values of each axis during surfacings. If all three of these lines are nearly horizontal with little deviation, that is a good sign that your tag did not slip or slipped only minorly. In the figure below, you can see some major deviations that correspond with tag slips.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/SlipFind%201.jpg)

If you would like to adjust a slip, left click on it. To add an additional slip that has not been automatically marked, left click on the location. Clicking in either of these situations will create a new graph with a zoomed-in view of the clicked location. This graph can be used to confirm your selection and more precisely choose the boundaries of the slip period. See the figure below for an example of a slip period that has been accurately marked. Note the large jerk (pink) signal in the uppermost subplot as well as the rapid shift in the orientation shown in the middle subplot.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/SlipFind%202.jpg)

Once you have checked all of your slips and are satisfied that you have found each one, you are ready for the next step. Cell 8.2 uses the slips as boundaries and allows you to use surfacings and dives to orient and calibrate the data segments between any two slips. Run this cell and you will be prompted to use previous calibration data (W & calperiodI) or start fresh. If this your first time running this cell, choose to start fresh (click 2). If you have performed the calibration step for some data periods but not all and would like to return to your partially-finished work, you can click to use your previous calibration data (click 1). After answering this question, you may asked to use newly created slip periods. Again, if you are running this cell for the first time, you will want to decline (click 2). If you have added in new slips (if you have rerun cell 8, for example), you should accept them here (click 1).

Once you have answered these questions, the cell will produce a graph showing the depth trace and slip periods as well as the three orientation axes and the calibrated pitch and roll of the animal (see figure below). If this is your first time running this cell, the depth trace will be completely red with yellow boxes for slip periods. In this context, red segments are uncalibrated and white segments are calibrated. You must calibrate each segment before moving on to the next cell.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/SlipOrient%201.jpg)

To perform the calibrations, follow the on-screen prompts. The figure below shows the zoomed-in view for a single calibration segment.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/SlipOrient%202.jpg)

To zoom in farther, choose a location and either click a number 1-9 to create a zoomed window with a corresponding number of minutes to each side of the selected point or left click to create a window with 10 minutes to each side of the selected point (see figure below). If you would like to change your zoomed window, you can return to the full calibration window or the complete data by clicking enter once or twice, respectively.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/SlipOrient%203.jpg)

When you are satisfied with your zoomed window, you must choose the boundaries of a surfacing period and a dive period. The surfacing period will be used to define the pitch and roll of the animal during a level period with minimal orientaional deviations. To ensure the accuracy of this calibration, select a surfacing period that displays low variation and relatively flat lines for each of the three orientation axes. The dive portion is assumed to be a pure pitch change, meaning the animal is level and not rolled as it transitions from horizontal (breathing with blowhole close to the surface) into a pitched dive. For the dive period, choose a short period near the start of the dive that displays smooth and linear slopes for each of the three orientation axes. Once you have chosen your surfacing and dive periods, the subplots for each axis will recalculate to show the calibrated data as a solid line (and the uncalibrated data as a dotted line for comparison). If you have chosen your surfacing and dive periods well, the calibrated data should average near 0 for the x-axis and y-axis and near -1 for the z-axis (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/SlipOrient%204.jpg)

Sometimes the animal may be actively swimming at the start of the dive and, as a result, there may not be a smooth period to use for the calibration. If this is the case, you may use the final ascent to the surface from the previous dive (see figure below). This period also fits the criteria for a pure pitch transition from an upward pitch to level and horizontal.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/SlipOrient%205.jpg)

As you can see in the figure below, calibrated segments will display the pitch and roll while uncalibrated segments will not display anything in the bottom subplot.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/SlipOrient%206.jpg)

Once you have calibrated every segment and locked in your calibrations, a series of graphs will be created which show 1) the calibrated accelerometer data in both the tag and whale orientation frames, 2) the calibrated pitch and roll of the whale, 3) the gyroscope data, and 4) the calibrated heading of the animal. Take your time and check each of these graphs to make sure that the data looks accurate. You may zoom in and out freely on any of these graphs. If there are any slip periods that are misaligned or missing, there may be spikes or changes in the overall shape of the data. For the whale orientation frame accelerometer data, make sure that the x-axis and y-axis average near 0 and the z-axis averages near -1 (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/SlipOrient%207.jpg)

For the pitch and roll, make sure that values average near 0 at the surface. Also make sure that the pitch values are negative during dives and positive during ascents (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/SlipOrient%208.jpg)

If you are satisfied with your data, navigate to the command window and lock in your calibrations and move on to the next portion of the prh process.

_**MainCATSprhTool Script Cell 10a/b - Calculating Swimming Speed**_

The calculation of swimming speed is split across two cells. The first calculates the speed from the intensity of the flow noise (hydrophone signal) while the second calculates the speed from the intensity of the tag jiggle (small-scale movements in the accelerometer signal). Run these two cells and then move on to the eleventh cell.

_**MainCATSprhTool Script Cell 11 - Calibrating Swimming Speed**_

This cell combines and regresses the methods from the previous two cells together and calibrates the swimming speed during each calibration period that was previously defined in the eighth cell. Run this cell and a graph will appear with four subplots (see figure below). These subplots display regressions of speed (m/s) against amplitude (dB) for speed measurements and are color coded based on specific variables: roll rate, absolute pitch, depth, and calibration period.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/Speed%202.jpg)

Your goal is to threshold the data and create a strong regression while removing as few datapoints as possible. In order to set thresholds, click on the color bar next to each of the first three subplots (do not click on the color bar for the calibration period subplot). The absolute pitch and depth usually have the strongest relationships with speed, so focus your efforts on those subplots. Speed calculations use the orientation-corrected depth rate (OCDR) as a validation, so setting a higher threshold will typically result in more accurate data. If it is possible for your data, set a threshold of 60° or above. For the depth, lower and upper thresholds can be set by left or right clicking, respectively. Many behaviors and swimming speeds occur within specific depth ranges, so thresholding within or without those ranges can give a tighter regression. The figure below shows the four subplots with thresholds set. To remove a threshold, click on the body or axes of a subplot.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/Speed%203.jpg)

Once you have locked in your thresholds, a graph will appear that show the depth and speed measurements as well as regressions for the tag jiggle and flow noise speed calculation methods (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/Speed%204.jpg)

Check the accuracy of the speed calibrations and refer to the on-screen legend to zoom into the data, add or remove calibration periods, or readjust the thresholds for a given calibration period. The speed measurement during a dive period should overlap closely. If they do not, as shown in the figure below, readjust the thresholds or add calibration periods to increase the fit between the data streams.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/Speed%205.jpg)

Changing the thresholds shifts the data in real-time. The figure below shows this process and the close-fitting data streams that can be created.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/Speed%206.jpg)

Once you have locked in your speed calibrations, move on to the twelfth and final cell of the prh creation process.

_**MainCATSprhTool Script Cell 12 - Save PRH File**_

Run this cell and it will save all relevant variables into a single "XXHzprh.mat" file with the ID and sample rate of your deployment in the file name. This file includes everything necessary to analyze calibrated inertial sensor data. Other aspects such as the creation of videos with synced data require the "movieTimes.mat" file created in the first cell of the "MainCATSprhTool" script. Creation of the pseudo-track and the input of any GPS positions will also need to be performed separately. A method of working with GPS data from ".ubx" files is outlined in a separate section of this wiki. Creation of the quicklook file (a single image with relevant deployment data) is also detailed in a separate wiki section and will requires the creation of a tag guide with deployment-specific metadata.