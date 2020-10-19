_**Preparing Audio**_

Depending on the type of the camera used in the tag, there is a possibility that the camera will occasionally skip individual frames or change the frame rate of the video. If this occurs, it can become difficult to accurately line up the videos with the audio taken directly from the hydrophone. A mismatch of even 1-2 seconds over a video can be extremely difficult to fix since there is no reliable way to check which frames have been lost or when the frame rate has been changed. The following steps will use [VLC Media Player](https://www.videolan.org/vlc/index.html) to rewrite the videos with more stable audio so that we can perform the initial processing steps with perfectly aligned video and audio. Before you perform this process, we recommend that you watch each of the videos from your deployment and determine when the tag falls off of the animal. Any videos beyond this point should be moved into a separate folder within "raw" named "off whale" or something similar.

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/VLC1.JPG)

Open VLC and select "Media" from the top bar and then "Convert/Save". In the resulting screen (shown in the image above) click th "Add..." button and select all of the ".mov" video files from your deployment. Once they are selected, the paths for each video should appear in the "File Selection" window (shown in the image below). Click the "Convert / Save" button at the bottom of the window.

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/VLC2.JPG)

You should now be looking at the "Convert" window (shown in the image below) If this your first time performing this process on a given computer, you will have to create a profile for CATS. Once this is done, the profile can be used for subsequent deployments. In order to create this profile, you must select the navigate to the "new profile" icon that looks like a small spreadsheet with a yellow circle (next to the wrench and red X icons in the middle of the window).

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/VLC3.JPG)

In the "Profile edition" window, select the "MP4/MOV" option in the "Encapsulation" box (see image below).

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/VLC4.JPG)

Navigate to the "Video codec" box and check both of the options presented: "Video" and "Keep original video track" (see image below).

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/VLC5.JPG)

Navigate to the "audio codec" box and check the top option ("Audio"). For the rest of the window, set the parameters as shown in the image below. Click the "Save" button and then click the "Start" button on the main menu window to begin the video rewrite.

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/VLC6.JPG)

This process should work quickly and produce ".mp4" files in the same folder as the original ".mov" files. Move these ".mp4" files into a new folder called "for audio" (see image below). Once these videos have been created, you are ready to begin processing the videos and audio.

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/Folder%20Structure.JPG)

_**Reading Video Time Stamps**_

In order to process videos correctly, we must determine the time stamps associated with each video frame. In order to do this, we will run cell 1 of the "CATSprh" script. This cell will ask you to provide some or all of the following files: the first video/audio file in the deployment, one of the auxiliary files downloaded with the data (".bin",".txt", or ".ubx") in order to get the deployment ID, and the last video before the tag fell off the animal. Once these files have been provided, the cell will begin to run and check every video frame individually for a time stamp that is typically visible in the bottom right-hand corner of the screen (see image below).

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/Vid%20Time%20Stamp%20Combined.png)

The cell will display the progress of the analysis as it moves through each video in turn (see image below). It will also display any frames that where the time stamp was not clear and the time of the frame had to be interpolated instead.

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/Movietimes%20Progress.JPG)

Once a video has been completely analyzed, any large periods with inacurate times will be displayed and you will be able to fix these gaps and interpolate as necessary (see image below). **Needs Updated Information On How To Fix**

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/Movietimes%20Problem.png)

Once you have fixed any inaccurate segments and each video has run completely, the cell will output a graph showing the times for each of the videos in the deployment (see image below). Check that each video increases in time (both within and between videos) and that there are no innacurate segments left. If you are happy with this result, you are ready to move on to the PRH creation process (starting in cell 2 of the "CATSprh" script).

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/Movietimes%20Output.png)