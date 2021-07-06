**_Imports:_** 
1) Data file (".mat") created by the "importCATSdata" script with variables: _Adata_, _Atime_, _data_
2) Variable outputs from [previous cell](https://github.com/wgough/CATS-Methods-Materials/wiki/Tag-On-and-Tag-Off-Times-(MainCATSprhTool-Script-Cell-5))

**_Primary Outputs:_**
1) Added/adjusted and saved variables to the INFO (".mat") file: _CellNum_, _DN_, _fs_, _ofs_, _CAL_, _camondec_, _tagondec_, _audondec_, _tagslipdec_, _Temp_, _Light_, _inc_, _dec_, _b_

**_Important Variables Created:_**
1) _DN_ variable with timestamps for the truncated data
2) _camondec_ variable with a decimated version of the camera data
3) _tagondec_ variable with a decimated version of the tag on/off data
4) _audondec_ variable with a decimated version of the audio data
5) _tagslipdec_ variable with a decimated version of the tag slip data
6) _Depth_ variable with a decimated version of the pressure (depth) data
7) _At_ variable with a calibrated and decimated version of the accelerometer data
8) _Gt_ variable with a calibrated and decimated version of the gyroscope data
9) _Mt_bench_ variable with a calibrated and decimated version of the magnetometer data
10) _Temp_ variable with the temperature data from the tag
11) _Temp1_ variable with additional temperature data from the tag
12) _Light_ variable with the light sensing data from the tag
13) _inc_ variable with the inclination factor for the tagging time/date/location
14) _dec_ variable with the declination factor for the tagging time/date/location
15) _b_ variable with the total field strength for the tagging time/date/location

**_Tutorial:_** 

This cell is the first time that the calibrated and decimated data variables for the gyroscope, accelerometer, and magnetometer (Gt, At, and Mt) are created. In this case, all three variables are created in the tag orientation frame (denoted by the "t") and calibrated using the bench calibrations that were created in advance and inputed earlier while running the fourth cell. This cell will also calibrate the depth (pressure) and display a plot of both the calibrated and uncalibrated pressure trace. Run the cell, then zoom in and click either 1 (uncalibrated) or 2 (calibrated) to choose which version has a baseline closer to zero (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/InSituCal%201.jpg)

_Note:_ If the following warning appears: _"wrldmagm.m" is not present or is throwing an error, input declination (deg), inclination (deg below horizon) and magnetic field strength (nanoTeslas)_, you will have to navigate to the website [linked](https://www.ngdc.noaa.gov/geomag/calculators/magcalc.shtml#igrfwmm) in the following line of code to manually choose your declination, inclination, and magnetic field strength based on your global position.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/New%20Version/Cell%206%20Input%201%20(NOAA%20Website).JPG)

Click enter to lock in your selection and a second graph will be created showing the magnetometer ("Mt bench cal"), accelerometer ("At bench cal"), and depth ("Temp bench cal") data. The field strength of the magnetometer should be the same at all times, so a good magnetometer calibration should have a consistent and relatively flat black line (overall field strength). For the accelerometer, we want the black line to remain near 1 whenever there are no specific acceleration spikes occuring. In the figure below, we can see that the magnetometer calibration is poor, but the accelerometer calibration is good. These will both be improved in the subsequent processing steps using more robust _in situ_ calibrations.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/InSituCal%202.jpg)

Check to make sure that there are no large spikes within the data or any long periods without data (flat lines). Once you are satisfied, continue to the [next cell](https://github.com/wgough/CATS-Methods-Materials/wiki/In-Situ-Calibrations-(MainCATSprhTool-Script-Cells-7a-and-7b)).