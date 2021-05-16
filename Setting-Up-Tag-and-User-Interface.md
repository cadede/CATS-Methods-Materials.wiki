_**Turning On A CATS Tag**_

To turn on the Wifi network for a tag, swipe a weak magnet over the specific spot on the dorsal surface of the tag (shown below) until an orange (could be another color, depending on the tag design) light blinks once. Turn off the Wifi by swiping the same magnet once in the same location. When the Wifi is on, the tag will display a constant blue (could be another color, depending on the tag design) light.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/Swipe%20and%20Light.png)

To turn on the tag (diary/camera), swipe a weak magnet over the the specific spot on the dorsal surface of the tag (shown in the image above) until an orange light blinks once, then wait, then swipe the same location again when a second orange light blinks (approximate 1 second after the first blink). If you successfully swiped the tag twice, the tag will run through a series of light blinks starting with 7-9 green blinks, a red + green blink, then a red + green long blink.

When only the data is on (not the camera/audio), the tag will blink a green light once every 6-10 seconds. If the camera and/or audio is on, the tag will blink a green light once every 3-4 seconds.

Turn off the tag by swiping the same way: once until an orange light blinks, then wait, then again when a second orange light blinks. You will see a light sequence and then the tag will stop displaying lights.

_**The CATS UI**_

(_Disclaimer:_ This is not an exhaustive list of all features contained in the CATS UI. Instead, it is meant to to give an overview of the options and features relevant to setup and deployment of a typical CATS tag.)

Turn on the Wifi for your CATS tag, connect to the tag’s Wifi network with your laptop (the Wifi network should appear in the list of available networks), and open the UI for your tag (if the wrong UI is opened, a prompt will inform you that “The ‘X.X.XX’ is not supported!”. Open the ‘X.X.XX’ UI instead.). The following screenshot shows the UI of a tag which is ready to be deployed.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/CATS%20UI%20Homescreen.JPG)

Here we will give some general information about the tag.
* The ID in the top left-hand corner is the name/number of the tag.
* The “UTC offset [+/-hours]” must be changed at every new field-site to be accurate.
* The “Module time (UTC)” must be set using the “set” button. Before you do this, set the time on your laptop using time.gov or some other source. It might take a few clicks of the “set” button to make the module time as accurate as possible. If you are within 1 second of your computer time, that is great.

This section will give a brief overview of each sensor as well as a general configuration.
* Accelerometer: We recommend setting this to 400 Hz for baleen whales. There is a small trade off between sampling frequency and battery use, but the benefits of high sample rate are: 1) more accurate speed from tag jiggle (needs > 50 Hz and generally above 200 Hz is sufficient) and 2) allows for the potential detection of baleen whales vocalizations.  
* Gyroscope: Since the accelerometer is high, we recommend this be set to 50, but for most analytical purposes 10 Hz or so is sufficient.
* Magnetometer: Same rationale as gyroscope
* Temperature (imu): The frequency (Hz) should be set to 10.
* GPS: The frequency (Hz) should be set to 10.
* Pitot: Most CATS tags do not have this feature yet, so the sensor should be turned "off".
* Temperature type K: Most CATS tags do not have this feature yet, so the sensor should be turned "off".
* Depth (100bar): The frequency (Hz) should be set to 10. This must be on in order to accurately determine the depth trace of the whale. In addition, any depth triggers for the camera require that the tag is measuring depth.
* Light intensity: The frequency (Hz) should be set to 10. This must be on if you are trying to use a light trigger for the camera. It’s best to always leave it on either way.
* Speed: Most CATS tags do not have this feature yet, so the sensor should be turned "off".

The following screenshots will show aspects of the camera configuration menus that might be useful to a general user. To access the camera configuration, click the “Cam Config.” Button in the bottom right-hand side of the UI screen.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/CATS%20UI%20Cam%20Setup%20General.JPG)

The "General" tab (pictured above) allows for manipulation of camera recording parameters. Here we present some general details about this process. 
* Setting any time to 0 seconds is equal to no limit.
* Min. Recording time after Sensor Trigger: This will depend on the necessities and goals of the fieldwork. If the goal is to capture long sequences of video, it’s good to set the minimum length of each video to be slightly longer (here set to 900 seconds, or 15 minutes).
* Max. Recording time after Sensor Trigger: This will set the maximum length of each video. Setting the maximum length to 1800 seconds (or 30 minutes) will make processing the videos easier and keep file sizes down. For 4k tags, max video length desired will likely be closer to 10 minutes.
* Rec. Time after Log. Trigger: This should be set to 0 seconds / no limit.
* Forced Pause after Recording: This is the amount of time that the camera must remain off before starting a new video. We typically keep this set at 10 seconds.
* Max allowable recording duration: This sets the maximum amount of video that can be recorded during a deployment. If the fieldwork is focused on inertial sensing data and not video, the max allowable recording duration can be set low. Alternatively, if the goal is to record large quantities of video, this value can be set very high or at 0 seconds / no limit.
* The “Start trigger delay” sets the amount of time between turning the tag on and the camera turning on. This could be helpful if you think that the tag may be on the pole for a long time before deployment. In that case, you could click “Time” and set the numbers of minutes or hours to wait before turning on the camera.
* The “Camera duty cycle” determines the hours of the day (in local time) when the camera will be allowed to turn on. If you do not want the tag to turn on for any reason during nighttime hours, you can unclick those hours (out of 24 starting at midnight). In the screengrab, we have set the tag to be able to turn on at any hour (all 24 boxes are clicked with a yellow x).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/CATS%20UI%20Cam%20Setup%20Trigger.JPG)

The "Trigger" tab (pictured above) allows you to activate/deactivate the camera based on various metrics such as light or depth.
* Light visibly spectrum: This is the light trigger. The goal of having a light trigger is to decrease the amount of time where the camera is recording at depth or during the night when there is no light to see anything interesting. In the screengrab, we have the “Min. value” set to 5 so that the tag will turn on with essentially any amount of light more than none. The “Max. value” is set to the maximum amount of light that can be sensed by the camera (65535).
* Light infrared spectrum: This is set to the same as the light trigger.
* Depth range (m): This is a depth trigger. If you would like the tag to only turn on within a given depth range, you may set it here. We have the minimum depth set to 0 meters, which amounts to no minimum, but often a depth trigger is desired to eliminate recordings on the boat. The maximum is set to 400 meters, which will likely be deep enough to also be lightless.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/CATS%20UI%20Cam%20Setup%20Video%20Setting.JPG)

The settings in the "Video setting" tab (pictured above) and the "Audio setting" tab (pictured below) typically do not change. The goal of the setup shown is to keep the camera and audio quality consistent. Some newer tags may have extra settings such as the ability to change the kHz of the audio. This can be set to 24 kHz or 48 kHz depending on how important the audio is to the fieldwork goals.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/CATS%20UI%20Cam%20Setup%20Audio%20Setting.JPG)

Once you have chosen the settings that you want, click “Save & Close” in the top right-hand corner of the "Camera setup" window.

If there are data/videos on the tag that you wish to download, please move on to the next segment _before_ trying to close the UI. If you are happy with the settings and you have successfully downloaded the data/videos or this is the initial setup of the tag, click “Save config” and wait for the UI to say that it is safe to disconnect the WiFi. Do so, then close the prompt window and UI window. You may then turn off the WiFi of the tag.

_**Downloading Data/Videos**_

Open the UI and click the “Download” button in the top right-hand corner of the UI homescreen. Choose to “Split CSV output” and select “128M” (see image below) to split the data ".csv" files and keep them at a manageable file size for subsequent data processing steps. Click “Download” and choose a file location of your choice.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/CATS%20UI%20Download%20Config.JPG)

To download videos, click “Video downl.”. Click or unclick any videos that you would like to download (see image below). Once you have made your selection, click “Download selected” and choose a file location of your choice. Once your videos are downloaded (and you are sure that they are working properly), you can wipe the videos from the tag and prepare it for another deployment by clicking “Delete all”.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/CATS%20UI%20Video%20Downloader.JPG)

Once you have downloaded your data, you should import it and make sure that the download occured successfully (see section X for more information on how to import data). Once you are sure that the data has downloaded and imported successfully, click “Save config” to wipe the data off of the tag. If you would like to close the UI but not wipe the tag, simply click the red "x" in the top right-hand corner of the screen and do _not_ click “Save config”.