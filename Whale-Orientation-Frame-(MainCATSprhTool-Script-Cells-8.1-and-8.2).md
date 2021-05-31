**_Imports:_** 
1) Data file (".mat") created by the "importCATSdata" script with variables: _Adata_, _Atime_, _data_
2) Variable outputs from [previous cell](https://github.com/wgough/CATS-Methods-Materials/wiki/In-Situ-Calibrations-(MainCATSprhTool-Script-Cells-7a-and-7b))

**_Primary Outputs:_**
1) Added/adjusted and saved variables to the INFO (".mat") file: _CellNum_, _slips_, _oldslips_, _W_, _calperiodI_, _Wchange_, _Wchangeend_, _tagprh_, _speedper_

**_Important Variables Created:_**
1) _slips_ variable with the newest set of tag slip locations
2) _oldslips_ variable with a previously determined set of tag slip locations
3) _W_ variable with an orientation matrix to convert the data from the tag frame to the animal frame
4) _Wchange_ variable with metadata on changes to the orientation matrix
5) _Wchangeend_ variable with additional metadata on changes to the orientation matrix
6) _calperiodI_ variable with the indices of each surfacing/dive period
7) _tagprh_ variable with matrix changes for each calibration period
8) _speedper_ variable with calibration periods for speed data

**_Tutorial:_**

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

If you are satisfied with your data, navigate to the command window and lock in your calibrations and move on to the [next cells](https://github.com/wgough/CATS-Methods-Materials/wiki/Calculating-Swimming-Speed-(MainCATSprhTool-Script-Cells-10a-and-10b)).
