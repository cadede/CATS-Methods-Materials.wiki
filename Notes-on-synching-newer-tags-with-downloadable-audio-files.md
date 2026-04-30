**History**

Since ~2021, a new version of CATS diaries has been produced which has an improved capacity for audio. Briefly, in older versions, even for tags with a dedicated hydrophone the audio data was written onto the camera data directly, which led to some audio artifacts that made analysis challenging. Particularly, there were gaps between audio files as the audio would turn on and off whenever the camera stopped and started. In these new tags, the audio is generally of high quality and can sample up to 96 kHz. Some versions have two channels with different gains, some one channel. The audio is downloaded separately as wav files within the UI via a dedicated "audio download" button.

**Synchronization**

One new issue introduced with this version is that there are now (at least) three different clocks operating- one for the diary, one for the audio and one for the camera. The drift does not seem to be problematic (at least over the typical length of 1-2 day deployments), but the offset of the audio is usually 1-5 seconds delayed from the start of the data, and each movie file may have its own offset of 1-2 s. In some camera versions this offset seems negligible. In others (like the deep rated tags), it is noticeable and each video file is 1-2 s off. For all versions, the MainCATSprhtool script has built in synchronization tools (more below). Once synchronized, the new script "stitchdataandaudioonvideo", which can be run after a prh file is made", stitches not only the data onto the video, but also the hydrophone file, leading to the "complete", synchronized data for best practice analysis.

**Recommended set up**
To fully utilize the synchronization tools, it is recommended to program your tags to keep the camera audio on, and set the gain to maximum. This is a different audio stream than the main stream from the hydrophone and what is embedded on the downloaded videos. This audio stream is weak, but generally there is enough there to record high impulse sounds (like the tag breaking the air-water interface). These impulsive sounds are then used to synchronize the camera data with the hydrophone data.

**Initial processing**
As per usual, it is recommended to be sure to delete diary data before deployment. Data gaps are potentially problematic here (but manageable). Critically, if there is data present before the tag goes on the animal, even if it is a lot of data, ensure this data is maintained in the .mat file created by importCATSdata. That is, make sure to start the import process at csv #1, and do not manually delete any data. This is because the audio files start when the data starts, and there is no time stamp on the downloaded audio data, so we need to have a good record of exactly how long the data and audio were recording together, even if there are gaps in the data.

During step 1 of MainCATSprhtool (in which video timestamps are read), _**set "readaudiofiles" to false**_. This should only be "true" for the older versions and may lead to confusion as the audio files from the video are not the primary audio files in this case.

Instead, follow the steps in the [Raw Video And Audio Processing](https://github.com/cadede/CATS-Methods-Materials/wiki/Raw-Video-And-Audio-Processing) page to use ffmpeg to convert your video to mp4 files, and to also strip the audio from each video into a "wavfiles" folder (can strip the audio either from the raw .mov files or the converted .mp4 files).

**Truncate data step (MainCATSprhtool step 3)**
