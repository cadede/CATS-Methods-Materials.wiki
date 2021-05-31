**_Imports:_** 
1) Data file (".mat") created by the "importCATSdata" script with variables: _Adata_, _Atime_, _data_
2) Variable outputs from [previous cell](https://github.com/wgough/CATS-Methods-Materials/wiki/Calculating-Swimming-Speed-(MainCATSprhTool-Script-Cells-10a-and-10b))

**_Primary Outputs:_**
1) Added/adjusted and saved variables to the INFO (".mat") file: _CellNum_, _JigRMS_, _speedstats_
2) Folder with images of each speed plot

**_Important Variables Created:_**
1) _speed_ variable with multiple streams of speed data
2) _speedstats_ variable structure with metadata for speed data calculations
3) _JigRMS_ variable with jiggle data for each axis

**_Tutorial:_** 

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

Once you have locked in your speed calibrations, move on to the [next (final) cell](https://github.com/wgough/CATS-Methods-Materials/wiki/Saving-PRH-File-(MainCATSprhTool-Script-Cell-12)).