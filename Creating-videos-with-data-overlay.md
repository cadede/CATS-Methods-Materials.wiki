This process will create a video that has data from the PRH synced with the video from the onboard tags. The success of this step is dependent on the hardware (computer/monitor/gpu) that you use. In addition it will need to run for several hours/days straight and your computer won’t be usable during this time. It is recommended that you set aside a computer that is capable of running this step, you tweak the settings in the program to ensure that you get a good video output, and then you run all of the video overlays on that dedicated computer. 

![Figure 6 video](https://github.com/user-attachments/assets/43365dbe-9d71-4519-9c57-523f1b34517a)

_**Hardware, Software, and Files Needed**_

You will need either two monitors or a very large monitor (~2500 pixels wide). If you use multiple monitors, you have to set the desktop to ‘extended’ and not ‘mirrored’. You will also need to make sure that both monitors are scaled to 100% size (the default in Windows is usually 150%). Make sure that your computer can run for several days without going to sleep or running out of space (you will probably need 1-2TB free). You will need Adobe Media Encoder (or a similar program) to stitch the videos together. You will need the converted and renamed videos (see previous section on Raw Video and Audio Processing), the completed prh, and the movietimes file.
 


_**Process**_

Run the entire script ‘StitchDataonVideo.m’, or the 'StitchDataandAudioonVideo'. You can run the first cell to load the data and then move to the second cell to start the encoding. It will ask you to select all the videos, the prh, the audio files from the audiodata folder (if you are stitching hydrophone data onto your videos to replace the cam microphone), and the folder where you want to keep the temporary folder. As it creates the graphs, it will constantly pop-up new images on the screen before saving them to 15-second video clips in the temporary folder. It is worth watching a few of the video clips before letting it run all the way through, to make sure that everything looks ok. In some ways, the goal is to create videos that look good enough so that they can be used for auditing the data, and also this step double checks all the synchronization of audio, video and data. 

Once it has finished running, you will have several clips that need to be stitched together. The first video will have a name like mn250119-P47(34-36). The number in the parentheses tells you which videos need to be stitched together – in this case all of the clips for videos 34, 35, 36. The best way to stitch the videos is with Adobe Media Encoder, although other software might work. In AME you can set up a queue to stitch as many videos as you need, and then run them all at once. To do this:
1) Import the videos to AME
2) Select the videos in the left pane
3) Right click and select ‘stitch together’
4) Make any needed changes to the encoder settings. The easiest thing to do is to use the same settings as the original clips. But you may want to try a lower bitrate or resolution to minimize storage space. Just make sure that the output videos look good enough for your needs.
5) Once your queue is set up, click the play button on the top right.
This will create a video with ‘(stitched clip)’ in the name. You will want to save the output video, and probably discard the intermediates. Make sure that you save the original maximum-resolution videos that you downloaded from the tag, for future use.



_**Troubleshooting**_

1) If your videos don’t look right, try changing the scaling of the resolution on the monitors. This sometimes works and sometimes doesn’t. 
2) If the fonts are too big, you can lower the ‘adj’ and ‘adF’ variables (they are integers). This in itself may make the videos usable. 
3) If the program crashes, sometimes this is because the ysize variable is not working correctly. You can adjust this by either: 
A) Changing ‘round’ to ‘floor’ in the line that reads ysize = round(2.15/14.3vidH14.3/10);
B) After that line setting ysize to a manual value (247 seems to work on some computers). 


