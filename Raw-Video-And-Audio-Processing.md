_**Downloading ffmpeg Software**_

Various camera versions have had a variety of idiosyncrasies regarding variable frame rates, skipped frames and time offsets. If any of these errors occur, it can become difficult to accurately line up the videos with the data, as well as with the audio that is written on the video data. Newer CATS tags deal with audio issues by having a completely separate audio stream from the videos, but the newest tags have also changed the video file type, which leads to its own issues. Here we present a solution to convert the audio and/or video files using a third party software called ffmpeg. If there are audio issues on older tags, we recommend conversion of the videos to ".wav" files with more stable audio so that we can perform the initial processing steps with video and audio aligned. With newer tags that are creating ".h265" file type videos, we recommend conversion of the videos to ".mov" files to bypass errors with the new file type. Before you perform this process, we recommend that you watch each of the videos from your deployment and determine when the tag is deployed and when it falls off of the animal. Any videos outside this "tag on" period should be moved into a separate folder within "raw" named "off whale" or something similar so that they are not included in the processing steps below.

Download ffmpeg by following this [link](https://ffmpeg.org/) and clicking the green "Download" button, then navigate over the blue button with the windows logo and click the link below named "Windows builds from gyan.dev" (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/ffmpeg%201.JPG)

On the newly opened page, navigate down to the segment titled "release" and choose one of the options (see figure below). Typically, we choose a release build (more stable) in a ".zip" format. Click to download and extract the files from the zip folder once they have been successfully downloaded.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/ffmpeg%202.JPG)

Move this downloaded folder to a known location on your computer (typically within the "Program Files" folder) and rename it to "ffmpeg". In order to be able to access the ffmpeg executable files within the command prompt, you will have to add them to your computer's system environment. To do so, type "path" into your start menu and click "Edit the system environment variables" when it appears. In this menu, click the "Environmental Variables..." button (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/ffmpeg%203.JPG)

In this new window, click on the "Path" variable in the lower box ("System variables") and choose to "Edit..." the path. (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/ffmpeg%204.JPG)

In the "Edit environmental variable" window, click to add a "New" path, then copy the filepath for your ffmpeg "bin" folder and click the "OK" button in the window and again to exit out of the "Environmental Variables" window (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/ffmpeg%205.JPG)

_Note:_ If you are having trouble downloading ffmpeg, this Youtube [video](https://www.youtube.com/watch?v=r1AtmY-RMyQ) should provide a step-by-step tutorial for the process for downloading and path setting.

_**Converting Files To ".mp4"**_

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
Once you have set the filepath properly, create a folder inside of your "raw" folder called "wavfiles" and then run the following line of code to use ffmpeg and convert all .mov video files in the current folder (should be "raw") into .wav files. This process will not overwrite or remove your existing video files.
```
for %a in (*.mov) DO ffmpeg -i "%a" "wavfiles\%~na.wav"
```
Once you have successfully converted your videos into .wav files, you are prepared to move onto the video processing steps of the "MainCATSprhTool" Matlab script.

_**Converting Files To ".mov"**_

Open the command prompt (type command prompt into the Start menu). For the following lines of code, assume that "deploy_filepath" refers to the filepath of the deployment folder. An example of a "deploy_filepath" would be "C:\Users\William Gough\Desktop\mn190720-55". Your first step will be to set the filepath one level deeper to the "raw" folder using the following line of code:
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
Once you have set the filepath properly, create a folder inside of your "raw" folder called "VidMOV" and then run the following line of code to use ffmpeg and convert all ".h265" video files in the current folder (should be "raw") into ".mov" files. This process will not overwrite or remove your existing video files.
```
for %a in (*.h265) DO ffmpeg -i "%a" "VidMOV//%~na.mov"
```
Once you have successfully converted your videos into ".mov" files, you are prepared to move onto the video processing steps of the "MainCATSprhTool" Matlab script.

_**Reading Video Time Stamps**_

In order to process videos correctly, we must determine the time stamps associated with each video frame. In order to do this, we will run cell 1 of the "MainCATSprhTool" script. This cell will ask you to provide some or all of the following files: the first video/audio file in the deployment (".raw" files are typically audio and ".mov" files are video, so choose whichever one comes first), one of the auxiliary files downloaded with the data (".bin",".txt", or ".ubx") in order to get the deployment ID, and the last video before the tag fell off the animal. Once these files have been provided, the cell will begin to run and check every video frame individually for a time stamp that is typically visible in the bottom right-hand corner of the screen (see image below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/Vid%20Time%20Stamp%20Combined.png)

The cell will display the progress of the analysis as it moves through each video in turn (see image below). It will also display any frames that where the time stamp was not clear and the time of the frame had to be interpolated instead.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/Movietimes%20Progress.JPG)

Once you have fixed any inaccurate segments and each video has run completely, the cell will output a graph showing the times for each of the videos in the deployment (see image below). Check that each video increases in time (both within and between videos) and that there are no innacurate segments left. Small innacuracies or skips in time will be shown in the graph as red stars with vertical text describing the location of the skip. If these skips are minor (<0.5 seconds and only occuring in one place in a video) and you are happy with the result, you are ready to move on to the PRH creation process (starting in cell 2 of the "MainCATSprhTool" script). If you would like to check a time skip, open the corresponding video and look to see if the time skip is visibly occuring in the timestamps.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%204%20-%20Video%20and%20Audio/Vid%20Time%20Output%20Updated%202.jpg)

**2K/4K Video Tags**

If you are working with the newer generations of CATS Tags (2K/4K video), you will want to use the "vid4k = true" in Cell 1 of the MainCATSprhTool script. If you run into an error wherein Matlab crashes and closes without warning, this is due to the use of the depreciated "mmread" function within the make4KMovieTimes function call. To fix this problem, you may need to download an additional codec pack for your computer to allow the newer video formats to interface with Matlab and the newer "VideoReader" function. To do this, go to: _https://codecguide.com/download_k-lite_codec_pack_mega.htm_ and download the K-Lite Codec Pack Mega from one of the available servers.