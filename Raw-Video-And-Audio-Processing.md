_**Preparing Audio**_

Depending on the type of the camera used in the tag, there is a possibility that the camera will occasionally skip individual frames or change the frame rate of the video. If this occurs, it can become difficult to accurately line up the videos with the audio taken directly from the hydrophone. A mismatch of even 1-2 seconds over a video can be extremely difficult to fix since there is no reliable way to check which frames have been lost or when the frame rate has been changed. The following steps will use ffmpeg to convert the videos to .wav files with more stable audio so that we can perform the initial processing steps with perfectly aligned video and audio. Before you perform this process, we recommend that you watch each of the videos from your deployment and determine when the tag falls off of the animal. Any videos beyond this point should be moved into a separate folder within "raw" named "off whale" or something similar.

Download ffmpeg by following this [link](https://ffmpeg.org/) and clicking the green "Download" button, then navigate over the blue button with the windows logo and click the link below named "Windows builds from gyan.dev" (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/ffmpeg%201.JPG)

On the newly opened page, navigate down to the segment titled "release" and choose one of the options (see figure below). Typically, we choose a release build (more stable) in a ".zip" format. Click to download and extract the files from the zip folder once they have been successfully downloaded.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/ffmpeg%202.JPG)

Move this downloaded folder to a known location on your computer (typically within the "Program Files" folder) and rename it to "ffmpeg". In order to be able to access the ffmpeg executable files within the command prompt, you will have to add them to your computer's system environment. To do so, type "path" into your start menu and click "Edit the system environment variables" when it appears. In this menu, click the "Environmental Variables..." button (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/ffmpeg%203.JPG)

In this new window, click on the "Path" variable in the lower box ("System variables") and choose to "Edit..." the path. (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/ffmpeg%204.JPG)

In the "Edit enironmental variable" window, click to add a "New" path, then copy the filepath for your ffmpeg "bin" folder and click the "OK" button in the window and again to exit out of the "Environmental Variables" window (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/ffmpeg%205.JPG)

_Note:_ If you are having trouble downloading ffmpeg, this Youtube [video](https://www.youtube.com/watch?v=r1AtmY-RMyQ) should provide a step-by-step tutorial for the process for downloading and path setting.

Once you have downloaded ffmpeg and properly set up your path, open the command prompt (type command prompt into the Start menu). For the following lines of code, assume that "deploy_filepath" refers to the filepath of the deployment folder. An example of a "deploy_filepath" would be "C:\Users\William Gough\Desktop\mn190720-55". Your first step will be to set the filepath one level deeper to the "raw" folder using the following line of code:
```
cd deploy_filepath\raw
```
If you need to reset the filepath, use:
```
cd\
```
If you need to change the drive, type the letter of the desired drive (e.g. x) followed by a colon:
```
x:
```
Once you have set the filepath properly, run the following line of code to use ffmpeg and convert all .mov video files in the current folder (should be "raw") into .wav files. This process should create a new folder called "AudioData" and will not overwrite or remove your existing video files.
```
for %a in (*.mov) DO ffmpeg -i "%a" "AudioData\%~na.wav"
```
Once you have successfully converted your videos into .wav files, run the following line of code to move the "AudioData" folder out of the "raw" folder by using the "deploy_filepath":
```
move AudioData "deploy_filepath"
```
You are now prepared to move onto the video processing steps of the CATSprh script.

_**Reading Video Time Stamps**_

In order to process videos correctly, we must determine the time stamps associated with each video frame. In order to do this, we will run cell 1 of the "CATSprh" script. This cell will ask you to provide some or all of the following files: the first video/audio file in the deployment, one of the auxiliary files downloaded with the data (".bin",".txt", or ".ubx") in order to get the deployment ID, and the last video before the tag fell off the animal. Once these files have been provided, the cell will begin to run and check every video frame individually for a time stamp that is typically visible in the bottom right-hand corner of the screen (see image below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/Vid%20Time%20Stamp%20Combined.png)

The cell will display the progress of the analysis as it moves through each video in turn (see image below). It will also display any frames that where the time stamp was not clear and the time of the frame had to be interpolated instead.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/Movietimes%20Progress.JPG)

Once a video has been completely analyzed, any large periods with inacurate times will be displayed and you will be able to fix these gaps and interpolate as necessary (see image below). **Needs Updated Information On How To Fix**

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/Movietimes%20Problem.png)

Once you have fixed any inaccurate segments and each video has run completely, the cell will output a graph showing the times for each of the videos in the deployment (see image below). Check that each video increases in time (both within and between videos) and that there are no innacurate segments left. If you are happy with this result, you are ready to move on to the PRH creation process (starting in cell 2 of the "CATSprh" script).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/Movietimes%20Output.png)