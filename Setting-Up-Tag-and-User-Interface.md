_**Turning On A CATS Tag**_

To turn on the Wifi network for a tag, swipe a weak magnet over the specific spot on the dorsal surface of the tag (shown below) until an orange (could be another color, depending on the tag design) light blinks once. Turn off the Wifi by swiping the same magnet once in the same location. When the Wifi is on, the tag will display a constant blue (could be another color, depending on the tag design) light.

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/Swipe%20and%20Light.png)

To turn on the tag (diary/camera), swipe a weak magnet over the the specific spot on the dorsal surface of the tag (shown in the image above) until an orange light blinks once, then wait, then swipe the same location again when a second orange light blinks (approximate 1 second after the first blink). If you successfully swiped the tag twice, the tag will run through a series of light blinks starting with 7-9 green blinks, a red + green blink, then a red + green long blink.

When only the data is on (not the camera/audio), the tag will blink a green light once every 6-10 seconds. If the camera and/or audio is on, the tag will blink a green light once every 3-4 seconds.

Turn off the tag by swiping the same way: once until an orange light blinks, then wait, then again when a second orange light blinks. You will see a light sequence and then the tag will stop displaying lights.

_**The CATS UI**_

(_Disclaimer:_ This is not an exhaustive list of all features contained in the CATS UI. Instead, it is meant to to give an overview of the options and features relevant to setup and deployment of a typical CATS tag.)

Turn on the Wifi for your CATS tag, connect to the tag’s Wifi network with your laptop (the Wifi network should appear in the list of available networks), and open the UI for your tag (if the wrong UI is opened, a prompt will inform you that “The ‘X.X.XX’ is not supported!”. Open the ‘X.X.XX’ UI instead.). The following screenshot shows the UI of a tag which is ready to be deployed.

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/CATS%20UI%20Homescreen.JPG)

Here we will give some general information about the tag.
* The ID in the top left-hand corner is the name/number of the tag.
* The “UTC offset [+/-hours]” must be changed at every new field-site to be accurate.
* The “Module time (UTC)” must be set using the “set” button. Before you do this, set the time on your laptop using time.gov or some other source. It might take a few clicks of the “set” button to make the module time as accurate as possible. If you are within 1 second of your computer time, that is great.

This section will give a brief overview of each sensor as well as a general configuration.
* Accelerometer: The frequency (Hz) should be set to 400. This will sample at 400 times per second. This is important for the “tag jiggle” speed method during the PRH processing.
* Gyroscope: This frequency (Hz) should be set to 50. During PRH processing, this will be decimated down to 10Hz, but for initial data collection it is good to get more.
* Magnetometer: Same as the gyroscope. Set the frequency (Hz) to 50.
* Temperature (imu): The frequency (Hz) should be set to 10.
* GPS: The frequency (Hz) should be set to 10.
* Pitot: The frequency (Hz) should be set to “off”.
* Temperature type K: The frequency (Hz) should be set to “off”.
* Depth (100bar): The frequency (Hz) should be set to 10. This must be on in order to accurately determine the depth trace of the whale. In addition, any depth triggers for the camera require that the tag is measuring depth.
* Light intensity: The frequency (Hz) should be set to 10. This must be on if you are trying to use a light trigger for the camera. It’s best to always leave it on either way.
* Speed: The frequency (Hz) should be set to “off”. This speed method is not very accurate. Also, the speed of the animal is determined more accurately during the PRH processing through the “tag jiggle” method, so it is not necessary for the tag to measure it at this stage.

The following screenshots will show aspects of the camera configuration menus that might be useful to a general user. To access the camera configuration, click the “Cam Config.” Button in the bottom right-hand side of the UI screen.

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/CATS%20UI%20Cam%20Setup%20General.JPG)

The "General" tab (pictured above) allows for manipulation of camera recording parameters. Here we present some general details about this process. 
* Setting any time to 0 seconds is equal to no limit.
* Min. Recording time after Sensor Trigger: This will depend on the necessities and goals of the fieldwork. If the goal is to capture long sequences of video, it’s good to set the minimum length of each video to be slightly longer (here set to 900 seconds, or 15 minutes).
* Max. Recording time after Sensor Trigger: This will set the maximum length of each video. Setting the maximum length to 1800 seconds (or 30 minutes) will make processing the videos easier and keep file sizes down.
* Rec. Time after Log. Trigger: This should be set to 0 seconds / no limit.
* Forced Pause after Recording: This is the amount of time that the camera must remain off before starting a new video. We typically keep this set at 10 seconds.
* Max allowable recording duration: This sets the maximum amount of video that can be recorded during a deployment. If the fieldwork is focused on inertial sensing data and not video, the max allowable recording duration can be set low. Alternatively, if the goal is to record large quantities of video, this value can be set very high or at 0 seconds / no limit.
* The “Start trigger delay” sets the amount of time between turning the tag on and the camera turning on. This could be helpful if you think that the tag may be on the pole for a long time before deployment. In that case, you could click “Time” and set the numbers of minutes or hours to wait before turning on the camera.
* The “Camera duty cycle” determines the hours of the day (in local time) when the camera will be allowed to turn on. If you do not want the tag to turn on for any reason during nighttime hours, you can unclick those hours (out of 24 starting at midnight). In the screengrab, we have set the tag to be able to turn on at any hour (all 24 boxes are clicked with a yellow x).

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/CATS%20UI%20Cam%20Setup%20Trigger.JPG)

The "Trigger" tab (pictured above) allows you to activate/deactivate the camera based on various metrics such as light or depth.
* Light visibly spectrum: This is the light trigger. The goal of having a light trigger is to decrease the amount of time where the camera is recording at depth or during the night when there is no light to see anything interesting. In the screengrab, we have the “Min. value” set to 5 so that the tag will turn on with essentially any amount of light more than none. The “Max. value” is set to the maximum amount of light that can be sensed by the camera (65535).
* Light infrared spectrum: This is set to the same as the light trigger.
* Depth range (m): This is a depth trigger. If you would like the tag to only turn on within a given depth range, you may set it here. We have the minimum depth set to 0 meters, which amounts to no minimum. The maximum is set to 400 meters, which will likely be deep enough to also be lightless.

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/CATS%20UI%20Cam%20Setup%20Video%20Setting.JPG)

The settings in the "Video setting" tab (pictured above) and the "Audio setting" tab (pictured below) typically do not change. The goal of the setup shown is to keep the camera and audio quality consistent. Some newer tags may have extra settings such as the ability to change the kHz of the audio. This can be set to 24 kHz or 48 kHz depending on how important the audio is to the fieldwork goals.

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/CATS%20UI%20Cam%20Setup%20Audio%20Setting.JPG)

Once you have chosen the settings that you want, click “Save & Close” in the top right-hand corner of the "Camera setup" window.

If there are data/videos on the tag that you wish to download, please move on to the next segment _before_ trying to close the UI. If you are happy with the settings and you have successfully downloaded the data/videos or this is the initial setup of the tag, click “Save config” and wait for the UI to say that it is safe to disconnect the WiFi. Do so, then close the prompt window and UI window. You may then turn off the WiFi of the tag.

_**Downloading Data/Videos**_

Open the UI and click the “Download” button in the top right-hand corner of the UI homescreen. Choose to “Split CSV output” and select “128M” (see image below) to split the data ".csv" files and keep them at a manageable file size for subsequent data processing steps. Click “Download” and choose a file location of your choice.

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/CATS%20UI%20Download%20Config.JPG)

To download videos, click “Video downl.”. Click or unclick any videos that you would like to download (see image below). Once you have made your selection, click “Download selected” and choose a file location of your choice. Once your videos are downloaded (and you are sure that they are working properly), you can wipe the videos from the tag and prepare it for another deployment by clicking “Delete all”.

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/CATS%20UI%20Video%20Downloader.JPG)

Once you have downloaded your data, you should import it and make sure that the download occured successfully (see section X for more information on how to import data). Once you are sure that the data has downloaded and imported successfully, click “Save config” to wipe the data off of the tag. If you would like to close the UI but not wipe the tag, simply click the red "x" in the top right-hand corner of the screen and do _not_ click “Save config”.

_**Creating Templates (Satellite Pinging Schedules) For SPOT Tags**_

(_Disclaimer:_ Please skip the following segments if you are not planning on using the SPOT tags for tracking and/or recovery of the CATS tags. Newer tag designs may have a different recovery method.)

If you would like to set up your SPOT tags, go to the Wildlife Computers [web portal](https://my.wildlifecomputers.com/) and login with username: _________ and password: _________

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/my.wildlifecomputers.com%20Homescreen.JPG)

Navigate to My Tags. A list of available SPOT tags should appear. Click on the Serial Number of the SPOT tag that you wish to edit. Click on the symbol in the upper-right-hand corner of the screen that looks like four small horizontal lines. This should open a section called the Template Manager. If there is a template that you would like to work from, select it from the dropdown menu next to “Copy settings from an online template“. Click the blue “copy” button. If you would like to delete a template, click the red “delete” button instead. 

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/my.wildlifecomputers.com%20Screengrab%201.JPG)

Navigate to the bottom of the screen and click the “Transmission Settings” tab to open it.
* “At Sea Mode” refers to the time that the tag is on the whale. During this period, it is difficult for the tag to ping and the hits to the satellite will typically be low quality, so it is advised to minimize the amount of pinging during this period. 
* “Hauled Out Mode” refers to the time that the tag is floating at the surface of the water. This is typically when you want the tag to be pinging to the satellite the most, as it is the time when you will be out looking for and retrieving the tag.

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/my.wildlifecomputers.com%20Screengrab%202.JPG)

For either mode, you must set a pattern of pinging that adds up to either 12 or 24 hours. To do this, you must “Add Steps” based upon the coverage of satellites found on the ArgosWeb website. You want the tag to be pinging the most when satellites (preferably multiple if possible) are overhead and not pinging when there are no satellites nearby. Satellite coverage for a given global location is denoted by colored parabolas on the ArgosWeb website (shown below for the satellites over Hawaii).

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/Satellite%20Pass%20Graph.JPG)

_Note:_ The satellite pattern shown on the ArgosWeb website starts at UTC midnight, so it is imperative that you determine your local UTC offset and calculate how that compares to your boat schedule. When creating a pinging schedule, realize that these times also start at UTC midnight, e.g. if you first add a 2-hour step, it will encompass the time period from UTC midnight to UTC 2:00am.

To create a pattern, choose to “Add Step” and choose the number of time that you would like the tag to ping for. Next, choose the number of pings that you would like the tag to make during that set period of time.

_Note:_ Remember that the tag can only ping once every 1.5 minutes, meaning 40 pings is the maximum amount that the tag can ping in a given hour. Also, if a multi-hour period is chosen and you would like the tag to ping a number of times per hour, the “Make Limit(s) Hourly” box must be checked. For example, if you would like to ping 10 times per hour for 4 hours, then you should put 4 for “Hour(s)”, 10 for “Hourly Location Transmission Limit” and check the “Make Limit(s) Hourly” box.

In creating a pattern, start with the “Initial Pattern” tab. For “At Sea Mode”, the initial pattern is generally sufficient. For “Hauled Out Mode”, it is advised that you choose an initial pattern that will last from the tag-off time until the next UTC midnight. Next, create a second pattern for “On Day 1” by pressing “add pattern” and entering 1 for “Days after deployment (relative)”. Finally, create a third pattern for anywhere from 3-7 days after deployment that will include lower ping numbers that are spaced in order to maximize the potential of recovering the tag (i.e. if you are going to be out on the water at 11am, have the tag ping at 11am and no other time if possible to conserve battery life and maximize coverage during boat-time). Go back to the “Transmission Modes” tab and scroll to the bottom of the page and click the box next to “never exit”.

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/my.wildlifecomputers.com%20Screengrab%203.JPG)

Once you have created your pattern, check the “Transmission Parameters” tab under “Transmission Settings” and make sure that all of the satellite images are blue under “Argos Uplink Mask”.

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/my.wildlifecomputers.com%20Screengrab%204.JPG)

Scroll to the top of the page and save your template if you would like by clicking on the “Create” button next to “Create and online template from current settings”. Name your template something easily remembered such as Hawaii February 2020. Then scroll to the bottom of the page and click “Propose Changes”. The next time you enter the Tag Agent application and plug in this SPOT tag, your proposed changes can be accepted to the tag automatically and implemented on the next deployment.

_**Working with the Tag Agent Program and Setting Up Argos SPOT tags for Deployment**_

Navigate to the [Downloads](https://wildlifecomputers.com/support/downloads/) page of the Wildlife Computers website and download the SPOT Tag Agent software. Follow all installation instructions. If instructed, download the USB Driver software from the website as well.

Once installed, open the Tag Agent program and wait for the initial screen (with a penguin) to appear. Plug the included USB cable into the computer at this time and the application should read that the USB is connected. Next, connect the other end of the USB cable to the butt end of the Argos SPOT tag. To do so, carefully remove the small black stopper with pliers. Be careful not to lose the stopper. Once the connector is exposed, align the USB cable with the pins in the SPOT connector.

Once the SPOT is connected, the Tag Agent application should read that the SPOT is connected and a new screen should appear that shows various data about the tag. If you have pending pattern changes, you may be prompted to accept them at this point. You may also be asked to update the tag’s internal clock. It is a good idea to do so, provided that the clock on your computer has been recently calibrated to the correct time using time.gov or some accurate source. Once you have control, click the “Disconnect” button.

If you are preparing a tag for deployment, click “standby” and physically disconnect the tag when prompted. This will put the tag into a standby mode and will cause it to be activated when it touches saltwater during the deployment.

_Note:_ If you are setting up SPOT tags for the first time on a field expedition, it is advised that you first turn the tags to “active” and set them outside for ~1 hour to calibrate to their new location before being deployed. After they are set to “active” and left outside in view of the sky for a period of time, they can be immediately switched to “standby” and are ready for deployment.

When the SPOT tags are ready to be put away at the end of a field season, they should be set to “inactive” and stored in a secure location.

_**Overview of the ArgosWeb website**_

Go to Argos Systems [web portal](https://argos-system.clsamerica.com/argos-cwi2/login.html) and create an account or login using your username and password.

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/Argos%20Login%20Screen.JPG)

From the home screen, click on the circle with the magnifying glass labeled “View your data”.

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/Argos%20Screengrab%201.JPG)

If you are trying to locate the satellite hits for a single SPOT tag, click on the dropdown menu next to “Selection” and select “By platform ID number(s)”. In the space below, type in the PTT / Argos ID number for your SPOT tag (this should be six numbers long with no letters). Once you have entered that number, change “Time frame” to “For last days and hours” and set the number of days and hours into the past that you would like to look for satellite hits. Then press “Search”. A list of any available satellite hits should appear below.

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/Argos%20Screengrab%202.JPG)

When looking at the resulting satellite hit data, the important portion of each row is the “Loc. date”, Longitude and Latitude, and “Loc. quality”.
* The loc. date is the time in UTC when the SPOT tag communicated with the satellite.
* The longitude and latitude the position of the spot at that point in time.
* The loc. quality denotes how good/accurate the satellite hit is. The scale ranges from B (worst) -> A -> 1 -> 2 -> 3 (best). If you are getting a series of 2’s and 3’s, that is a good position to start your search for your deployed tag. Lower quality hits are still useful if nothing better is available, but they should not be relied on as fully accurate and can be significantly off (e.g. 5 miles inland for a tag that was deployed on the water). Hits like those should be ignored.

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/Argos%20Screengrab%203.JPG)

If you would like to check the satellite hits from your SPOT tag on a map, click on the circle on the home screen with the map labeled “Mapping”. This will open up a map similar to google maps. To find the points for a single SPOT tag, click on the magnifying glass along the bar to the left labeled “Search criteria”. Change “Most recent data” to “Last days and hours” and input the days and hours before present that you would like to search. Change “All platforms” to “Selection of platforms” and choose the desired SPOT tag rom the drop-down list. Press search and then double-click to zoom in to the points provided on the map Hover over locations on the map and the latitude and longitude will be displayed in the top right-hand corner. Clicking on individual points will bring up more information about that satellite hit, such as the location, time, and quality.

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/Argos%20Screengrab%204.JPG)