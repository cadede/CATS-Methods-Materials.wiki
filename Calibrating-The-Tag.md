_**Finding Axis Conventions**_

Turn on the CATS tag WiFi using the methods outlined in Part 1 (swipe once and wait for a solid blue light) and .
Once the tag has successfully connected, click the “Live view” button and wait for values to appear in the “Live data” box. 

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%202%20-%20Calibration/CATS%20UI%20Live%20View.JPG)

These values correspond to each of the three axes of the tag (x-axis, y-axis, and z-axis). When the tag is on a flat surface in a horizontal position, the x and y axes of the accelerometer should be close to 0 m/s2 and the z axis should be close to -9.8 m/s2 to correspond with the pull of gravity upon the tag. These orientations are shown in below.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%202%20-%20Calibration/Tag%20Axis%20Conventions%20and%20Orientations%20(Better).png)

It is possible that the order of these values will be different from the images shown above. If this is the case, the axis conventions for your tag may be different from those described above and you will want to check by running a series of quick diagnostic tests.
1. Flip the tag onto its back and rest it flat on the table (Fig X; Bottom Left Image). This should constitute a change in the z-axis from negative to positive ~10 or vice versa, with no change in either the x or y axes.
2. Pointing the nose of the tag upwards or downwards, perpendicular to the table, should constitute a change in the x and z axes of the tag, with no change in the y axis (Fig X; Center Images). The x-axis will shift from ~0 to either positive or negative ~10 and the z-axis will shift from either positive or negative ~10 to ~0.
3. Rolling the tag until one side is in the air will constitute a change in the y and z axes, with no change in the x-axis (Fig X; Right Images). The y-axis will shift from ~0 to either positive or negative ~10 and the z-axis will shift from either positive or negative ~10 to ~0.

Take some time to experiment with these diagnostic motions and get a sense for the axes of the tag. If you would like to see these values in a graphical format, check the “Chart” box near the middle of UI screen next to the yellow graphical icon. This will produce a new window with three graphs showing a running waveform for each axis of the accelerometer, gyroscope, and magnetometer. Once you are confident that you know the axis conventions for your tag, you are ready to move on to the next step in the process.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%202%20-%20Calibration/CATS%20UI%20Live%20View%20Chart.JPG)

_**Creating Calibration Data**_

This section will describe how to create a short dataset that has calibration data for the accelerometer, magnetometer, and gyroscope. In order to perform these calibrations, you will need a turn-table (a vinyl record player will work) or other instrument which has a flat surface and is capable of rotating at two separate known, constant velocities. For the purposes of these tutorials, we will be using a vinyl record player with 33Hz (slow) and 45Hz (fast_ rotational velocity modes. Our goal will be to perform each of the necessary calibrations back-to-back during a single session without turning the tag off in-between. Before turning on the tag, enter into the UI and set the tag’s camera to turn from on to off (or vice-versa) at a set time (20-30 minutes after you start the calibrations). This will allow you to perform magnetometer calibration twice: once with the camera off and once with the camera on to account for any extra magnetic interference or battery draw from the camera. As you progress through these calibration steps, you will fill out the following "Bench Cal.xls" sheet.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%202%20-%20Calibration/Bench%20Cal%20Excel.JPG)

_Note:_ Excess battery draw from the camera tends is not typically a problem with newer model CATS tags, but could be significant for older tags or other non-CATS tag types.

We will begin our calibration by turning on the tag, making sure that our record player (or other rotating device) is prepared, and having our Bench Cal.xls file open (shown below). Once the tag is on, you will place it upon the record player in one of the six orientations (as shown in Accelerometer/Gyroscope Calibration - Part 1 video) and let it sit stationary for 30 seconds. These stationary segments are necessary to calibrate the accelerometers, so even if you do not have a gyroscope in your tag, you should perform these steps in their entirety.

[![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%202%20-%20Calibration/Youtube%20Lead-in%201.png)](https://www.youtube.com/watch?v=drId4tDOMxU&list=PLpWbEMct2n2HI5JwCD7QIV6oHsDSdB_Hr&index=1)

At the 30 second mark, turn on the record player to the slow speed setting. At the 1 minute mark, turn the record player to fast speed setting (as shown in Accelerometer/ Gyroscope Calibration - Part 2 video). Note the time that you began the stationary placement in column B on the "Bench Cal.xls" sheet (the cells marked in green under “start” for the correct orientation [Position 1-6]). Once you have added the initial time, the following cells shown automatically enter the subsequent times. If those times are off for whatever reason, feel free to alter them manually.

[![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%202%20-%20Calibration/Youtube%20Lead-in%202.png)](https://www.youtube.com/watch?v=E01RnynqVoA&list=PLpWbEMct2n2HI5JwCD7QIV6oHsDSdB_Hr&index=2)

Perform this process for each of the six tag orientations, using foam or other materials to hold the tag stationary in the more precarious orientations (see Accelerometer/Gyroscope Calibration - Part 3 Video). This process will create data for us to subsequently calibrate both the accelerometers and the gyroscopes.

[![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%202%20-%20Calibration/Youtube%20Lead-in%203.png)](https://www.youtube.com/watch?v=UHVD1tFVj1Y&list=PLpWbEMct2n2HI5JwCD7QIV6oHsDSdB_Hr&index=3)

In order to create calibration data for the magnetometers (and the accelerometers), you will have to head outside and away from any major sources of magnetic interference. Be sure not to have your phone in your pocket, either. Once you are outside and safely away from interference, hold the tag at arm’s length and point it toward magnetic north. Depending on where you are on the globe, this point may be below the horizon. Slowly and smoothly rotate the tag along one axis 5-8 times. Perform this action with each of the three axes (x, y, and z) facing towards magnetic north (see Magnetometer Calibration video). You will then want to wait until the time that you set for the camera state to change (from off to on or vice-versa) and then perform all of the rotations again. Enter the approximate times that you performed these rotations (with camera off and on) into the “Bench Cal” file in the magnetometer section (cells H18-I19).

[![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%202%20-%20Calibration/Youtube%20Lead-in%204.png)](https://www.youtube.com/watch?v=nqJF5UrGdB8&list=PLpWbEMct2n2HI5JwCD7QIV6oHsDSdB_Hr&index=4)

_Note:_ Accelerometers measure both stationary orientation as well as momentary “specific acceleration” caused by sudden motions. If you are not careful in your calibration, these two types of acceleration may become intertwined and difficult to parse out. This is why you must perform your outdoor rotations as smoothly as possible.

_**Performing Calibrations**_

Now that you have a good dataset for calibration, head back inside, download this data (see section **X**), and run it through the “importCATS” process (see section **Y**). 

Once you have imported the data and have a “.mat” file as well as a filled-out “Bench Cal.xls” file, open the “calibrateCATS” script in Matlab and run cell 1. This cell pertains to the accelerometer data and will ask for you to choose your “.mat” and “Bench Cal.xls” file. It will output the tag type (“tagtype”), the tag number (“tagnum”), the sample rate of the accelerometer (“fs”) and a 3x6 matrix (“A”) with values corresponding to the axis conventions of your tag. Each row corresponds a tag position (1-6 related to those in the “Bench Cal.xls” file) and should contain single approximate value of positive or negative 10, with the other two values being close to 0. This cell will also output a blue waveform showing the overall magnitude of the accelerometer signal. Check that the baseline value centers around 1 when the tag is stationary.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%202%20-%20Calibration/calibrateCATS%20Section%201%20Output%20Example.jpg)

Once you are satisfied with the output, run cell 2 to calibrate the gyroscope.  This cell will once again ask for the “.mat” and “Bench Cal.xls” files. They will likely be the same as for cell 1, but could be different if you created your calibration data in segments. This cell will output the sample rate of the gyroscope (“fs”), the gyroscope constant (“gyconst”) and calibration values (“gycal”) for each axis. The calibration values will likely be ~0.0010. This cell will also output a 4x3 plot showing the compass data from the record player spinning, split up by position (1-6 related to those in the “Bench Cal.xls” file) and rotational velocities (33 and 45 Hz for our examples). There should be two waveforms per subplot (only two axes are spinning at a given time – the other axis is vertical), the red circles should align with the maximum compass values on each rotation, and each rotational waveform should be consistent with no unexpected deviations or drifting. The three lines visible on each subplot correspond to each of the three axes. The two axes that are actively spinning (red and cyan) should be set to 0 and the third axis (purple), which is actively being calibrated, should be relatively stable (a small amount of wobble is fine).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%202%20-%20Calibration/calibrateCATS%20Section%202%20Output%20Example.jpg)

Once you have confirmed that this output looks correct, run cell 3 to calibrate the magnetometer. This will produce a plot with a waveform corresponding to the rotational data that you created. The yellow box will attempt to find the correct period corresponding to the rotations along a single axis, but you will be able to follow the on-screen prompts and adjust the period to fit the data more closely. Avoid including any spikes in the data or periods when the tag is not rotating. You may also create multiple yellow boxes (click 4 times instead of 2) if you would like to exclude a single segment or piece of data.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%202%20-%20Calibration/calibrateCATS%20Section%203%20Output%20Example%20(One%20Axis).jpg)

Once you have finished with one axis and clicked the enter key, the next two axes will appear in sequence. If you have different data periods for the “camera on” and “camera off” states, you will have to repeat this process a second time. Create boxes for all three axes and two subsequent graphs will appear that shows all three axes together. The first shows the boxes that you have clicked with each axis separated. Make sure that these boxes align to what you previously clicked.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%202%20-%20Calibration/calibrateCATS%20Section%203%20Output%20Example%20(All%20Axes).jpg)

The second graph will show the data for all three axes overlaid as well as a black line for the overall magnitude of the magnetometer at a given moment. If you have “camera on” and “camera off” states, the data in the top and bottom subplots will be different. Check to make sure that the data surpasses the horizontal red line at the top of the plot.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%202%20-%20Calibration/calibrateCATS%20Section%203%20Output%20Example%20(All%20Axes%202).jpg)

_Note:_ The subsequent spherical calibration cell is a more robust method for calibrating the magnetometer, but the previous graph (the final one that appeared) is still included in the code as an added check of the data.

Run cell 4 and it will output a graph of the data as well as a black line corresponding to the overall magnitude (similar to the final graph produced by cell 3). Zoom in on the calibration period (yellow box) and compare the top subplot (original data) to the bottom (calibrated). You should see that the black line has been smoothed and remains relatively stable throughout the entire calibration period. If this is not the case, you may have to recreate your calibration period (rerun cell 3) or recreate your calibration data (rotations outside).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%202%20-%20Calibration/calibrateCATS%20Section%204%20Added%20Spherical%20Cal.jpg)

Once you are happy with your calibrations, run cell 5 to save your calibration into a “.mat” file which will be used during the subsequent processing of deployment data. You may change the name of this “.mat” file by changing the variable “str” near the beginning of the cell from ‘CATS’ to something else.

_**What Can Go Wrong – Some Examples**_

This will be a non-exhaustive list of some of the missteps or errors that you may encounter along the way.
1. Be sure that you have accurately determined the axis conventions of your tag. If these are different from expected, they may cause significant problems throughout the calibration. If your axis conventions deviate from what we have described above, navigate to the “axisconventions” script in the “Tools” folder and follow the instructions given in that script to add in your tag’s axis conventions.
1. Keep going on this...	
