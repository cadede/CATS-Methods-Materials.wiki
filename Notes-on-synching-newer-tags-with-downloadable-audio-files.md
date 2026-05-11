**History**

Since ~2021, a new version of CATS diaries has been produced which has an improved capacity for audio. Briefly, in older versions, even for tags with a dedicated hydrophone the audio data was written onto the camera data directly, which led to some audio artifacts that made analysis challenging. Particularly, there were gaps between audio files as the audio would turn on and off whenever the camera stopped and started. In these new tags, the audio is generally of high quality and can sample up to 96 kHz. Some versions have two channels with different gains, some one channel. The audio is downloaded separately as wav files within the UI via a dedicated "audio download" button.

**Synchronization**

One new issue introduced with this version is that there are now (at least) three different clocks operating- one for the diary, one for the audio and one for the camera. The drift does not seem to be problematic (at least over the typical length of 1-2 day deployments), but the offset of the audio is usually 1-5 seconds delayed from the start of the data, and each movie file may have its own offset of 1-2 s. In some camera versions this offset seems negligible. In others (like the deep rated tags), it is noticeable and each video file is 1-2 s off. For all versions, the MainCATSprhtool script has built in synchronization tools (more below). Once synchronized, the new script "stitchdataandaudioonvideo", which can be run after a prh file is made, stitches not only the data onto the video, but also the hydrophone file, leading to the "complete", synchronized data for the most accurate analysis.

**Recommended set up**

To fully utilize the synchronization tools, it is recommended to program your tags to keep the camera audio on, and set the gain to maximum. This is a different audio stream than the main stream from the hydrophone and what is embedded on the downloaded videos. This audio stream is weak, but generally there is enough there to record high impulse sounds (like the tag breaking the air-water interface). These impulsive sounds are then used to synchronize the camera data with the hydrophone data.

**Initial processing**

As per usual, it is recommended to be sure to delete diary data before deployment. Data gaps are potentially problematic here (but manageable). Critically, if there is data present before the tag goes on the animal, even if it is a lot of data, ensure this data is maintained in the .mat file created by importCATSdata. That is, make sure to start the import process at csv #1, and do not manually delete any data. This is because the audio files start when the data starts, and there is no time stamp on the downloaded audio data, so we need to have a good record of exactly how long the data and audio were recording together, even if there are gaps in the data.

During step 1 of MainCATSprhtool (in which video timestamps are read), _**set "readaudiofiles" to false**_. This should only be "true" for the older versions and may lead to confusion as the audio files from the video are not the primary audio files in this case.

Instead, follow the steps in the [Raw Video And Audio Processing](https://github.com/cadede/CATS-Methods-Materials/wiki/Raw-Video-And-Audio-Processing) page to use ffmpeg to convert your video to mp4 files, and to also strip the audio from each video into a "wavfiles" folder (can strip the audio either from the raw .mov files or the converted .mp4 files).

**Truncate data step (MainCATSprhtool step 3)**

After you choose the spots to truncate your data (which, if there are any gaps in your data from turning the tags on and off, should be chosen so the data starts after the last data gap), a prompt will come up that asks "Are there audio data to truncate and/or split into reasonable sizes?". Choose "yes" (1) for this, _**even if you did not truncate the data**_. This takes the (large) audio files that were downloaded from the tag, splits them up into 1 hour (or smaller) chunks, and write the timestamp of the start of the audio file on each file and puts them all into an "AudioData" folder. Note that now these are the best files to use for any acoustic analysis going forward. A later step will rewrite the file names once the audio data is better synchronized with imu data, but at least these are approximately accurate and now the structure will match other tag types (e.g. dtag or acousonde). This will also limit the audio data to the length of your truncated data file.

**Synch vid and audio step (MainCATSprhtool step 5)**

There are two parts to this. The first part, _synching the audio with the imu data_, will be offered as long as nocam = false or audioonly = true. A prompt will ask "Synch audio files with data?". Select 1 = yes. _Note: if you need to rerun this cell later, you do not have to resynch the audio since the files are renamed, so can choose "no" at that point._ This synch procedure is set up to use for some place where an impulsive movement will line up the accelerometer and the sound. For many deployments (like suction cup tagging cetaceans), the tag on time is ideal for this and so the prompt will ask you if you want to use the tag on period. The script then reads the audio file and plots the amplitude of 1/3 octave bands. Select the acceleration peak that matches the synch point in the top graph, then select the peak in the audio spectrum in the bottom graph. The bottom graph will slide to align the points. If you are happy with the synch point continue.

![](https://github.com/user-attachments/assets/e1953d72-9d38-47ca-899c-f6af40dfc424)

![](https://github.com/user-attachments/assets/f1500475-f182-4528-9834-2fa70ef32a5e)


The next part of the synch process has 3 options you can select for "synchstyle" in the top of cell 5:

"timestamps" just uses the existing vidDN variables created from the movie files by reading the start time of each movie from the file names. This is the simplest method and assumes the start times are accurate. In some tag types, this is sufficient, but we recommend doing a thorough check to ensure good synchronization.

"surfacings" is the original camera/data synching method, where the timestamps of several surfacings per video are recorded in the xls header file and these are lined up with peaks in the pressure sensor data.

**NEW RECOMMENDED METHOD:** "audio" uses the audio recorded directly on the movie files and lines it up with the audio from the hydrophone. It has two parts. The first part attempts an automatic synchronization and takes a while to run (~30-45 s per video). For each video it finds the time synch that has the best cross correlation between the mean of the spectra of the hydrophone and the audio from the videos. For each video, it will prompt you to zoom in to the synched data and decide if the peaks are sufficiently matched. If the data is noisy, sometimes the auto synch is not sufficent. In that case, press enter to bring up a prompt, then s to manually synch the data. To manually synch a video, the softare cycles through surfacing periods one by one and allows the user to select a peak from the hydrophone and a corresponding peak in the video audio stream. The data are then lined up. You should see the bottom graph synch with the middle graph, and after a couple of surfacings, once you've done enough synch points that the synchroziation doesn't change any more with the addition of a new point, you can move onto the next video. The end result of this is a new vidDN variable that has the new, corrected start times of each video.

![](https://github.com/user-attachments/assets/c21a944d-a667-4ff4-b7bb-201632797b36)




