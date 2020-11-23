_**Creating Templates (Satellite Pinging Schedules) For SPOT Tags**_

(_Disclaimer:_ Please skip this section if you are not planning on using SPOT tags for tracking and/or recovery of the CATS tags. Newer tag designs may have a different recovery method.)

If you would like to set up your SPOT tags, go to the Wildlife Computers [web portal](https://my.wildlifecomputers.com/) and login with username: _________ and password: _________

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/my.wildlifecomputers.com%20Homescreen.JPG)

Navigate to My Tags. A list of available SPOT tags should appear. Click on the Serial Number of the SPOT tag that you wish to edit. Click on the symbol in the upper-right-hand corner of the screen that looks like four small horizontal lines. This should open a section called the Template Manager. If there is a template that you would like to work from, select it from the dropdown menu next to “Copy settings from an online template“. Click the blue “copy” button. If you would like to delete a template, click the red “delete” button instead. 

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/my.wildlifecomputers.com%20Screengrab%201.JPG)

Navigate to the bottom of the screen and click the “Transmission Settings” tab to open it.
* “At Sea Mode” refers to the time that the tag is on the whale. During this period, it is difficult for the tag to ping and the hits to the satellite will typically be low quality, so it is advised to minimize the amount of pinging during this period. 
* “Hauled Out Mode” refers to the time that the tag is floating at the surface of the water. This is typically when you want the tag to be pinging to the satellite the most, as it is the time when you will be out looking for and retrieving the tag.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/my.wildlifecomputers.com%20Screengrab%202.JPG)

For either mode, you must set a pattern of pinging that adds up to either 12 or 24 hours. To do this, you must “Add Steps” based upon the coverage of satellites found on the ArgosWeb website. You want the tag to be pinging the most when satellites (preferably multiple if possible) are overhead and not pinging when there are no satellites nearby. Satellite coverage for a given global location is denoted by colored parabolas on the ArgosWeb website (shown below for the satellites over Hawaii).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/Satellite%20Pass%20Graph.JPG)

_Note:_ The satellite pattern shown on the ArgosWeb website starts at UTC midnight, so it is imperative that you determine your local UTC offset and calculate how that compares to your boat schedule. When creating a pinging schedule, realize that these times also start at UTC midnight, e.g. if you first add a 2-hour step, it will encompass the time period from UTC midnight to UTC 2:00am.

To create a pattern, choose to “Add Step” and choose the number of time that you would like the tag to ping for. Next, choose the number of pings that you would like the tag to make during that set period of time.

_Note:_ Remember that the tag can only ping once every 1.5 minutes, meaning 40 pings is the maximum amount that the tag can ping in a given hour. Also, if a multi-hour period is chosen and you would like the tag to ping a number of times per hour, the “Make Limit(s) Hourly” box must be checked. For example, if you would like to ping 10 times per hour for 4 hours, then you should put 4 for “Hour(s)”, 10 for “Hourly Location Transmission Limit” and check the “Make Limit(s) Hourly” box.

In creating a pattern, start with the “Initial Pattern” tab. For “At Sea Mode”, the initial pattern is generally sufficient. For “Hauled Out Mode”, it is advised that you choose an initial pattern that will last from the tag-off time until the next UTC midnight. Next, create a second pattern for “On Day 1” by pressing “add pattern” and entering 1 for “Days after deployment (relative)”. Finally, create a third pattern for anywhere from 3-7 days after deployment that will include lower ping numbers that are spaced in order to maximize the potential of recovering the tag (i.e. if you are going to be out on the water at 11am, have the tag ping at 11am and no other time if possible to conserve battery life and maximize coverage during boat-time). Go back to the “Transmission Modes” tab and scroll to the bottom of the page and click the box next to “never exit”.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/my.wildlifecomputers.com%20Screengrab%203.JPG)

Once you have created your pattern, check the “Transmission Parameters” tab under “Transmission Settings” and make sure that all of the satellite images are blue under “Argos Uplink Mask”.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/my.wildlifecomputers.com%20Screengrab%204.JPG)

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

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/Argos%20Login%20Screen.JPG)

From the home screen, click on the circle with the magnifying glass labeled “View your data”.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/Argos%20Screengrab%201.JPG)

If you are trying to locate the satellite hits for a single SPOT tag, click on the dropdown menu next to “Selection” and select “By platform ID number(s)”. In the space below, type in the PTT / Argos ID number for your SPOT tag (this should be six numbers long with no letters). Once you have entered that number, change “Time frame” to “For last days and hours” and set the number of days and hours into the past that you would like to look for satellite hits. Then press “Search”. A list of any available satellite hits should appear below.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/Argos%20Screengrab%202.JPG)

When looking at the resulting satellite hit data, the important portion of each row is the “Loc. date”, Longitude and Latitude, and “Loc. quality”.
* The loc. date is the time in UTC when the SPOT tag communicated with the satellite.
* The longitude and latitude the position of the spot at that point in time.
* The loc. quality denotes how good/accurate the satellite hit is. The scale ranges from B (worst) -> A -> 1 -> 2 -> 3 (best). If you are getting a series of 2’s and 3’s, that is a good position to start your search for your deployed tag. Lower quality hits are still useful if nothing better is available, but they should not be relied on as fully accurate and can be significantly off (e.g. 5 miles inland for a tag that was deployed on the water). Hits like those should be ignored.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/Argos%20Screengrab%203.JPG)

If you would like to check the satellite hits from your SPOT tag on a map, click on the circle on the home screen with the map labeled “Mapping”. This will open up a map similar to google maps. To find the points for a single SPOT tag, click on the magnifying glass along the bar to the left labeled “Search criteria”. Change “Most recent data” to “Last days and hours” and input the days and hours before present that you would like to search. Change “All platforms” to “Selection of platforms” and choose the desired SPOT tag rom the drop-down list. Press search and then double-click to zoom in to the points provided on the map Hover over locations on the map and the latitude and longitude will be displayed in the top right-hand corner. Clicking on individual points will bring up more information about that satellite hit, such as the location, time, and quality.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%201%20-%20UI%20and%20Setup/Argos%20Screengrab%204.JPG)