_**File Structure**_

The following is a suggested file structure that will allow you to make a quicklook file with all of the necessary information. If you are following this structure, the highest level should be a "CATS" folder. Within this, the important folders are "tag_data" (includes any files that are created through the tag data processing steps), "tag_data_raw" (includes the raw, unprocessed deployment data), "location data" (includes locational metadata such as identifying photos or videos of the deployment procedure), "Calibrations" (includes calibration files for each working tag), and the tag guide ".xls" file that will be described in the following section (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%207%20-%20Quicklook%20and%20Tag%20Guide/File%20Struct%201.JPG)

Within the "tag_data_raw" folder, create a folder for each tagging location (e.g. Alaska, Falklands, Hawaii) and within each location folder, create a folder for each year. So the file path for a raw tag deployment might be: _"F:\CATS\tag_data_raw\Alaska\2019\mn190720-55"_. Within the "tag_data" folder, create a folder for each deployment that has the location in the file name, so a potential file path looks like: _"F:\CATS\tag_data\mn190720-55 (SE Alaska)"_. Place the finished prh file and any other files created by the CATSprh script into this folder (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%207%20-%20Quicklook%20and%20Tag%20Guide/File%20Struct%202.JPG)

_**Tag Guide**_

The tag guide is a ".xls" file that includes extensive metadata pertaining to each tag deployment (see figure below). Much of this data can be added/removed/changed based on the specific needs of the user, but there are a number of columns (denoted by specific column headers) that are used in the creation of the quicklook file. All date/time combinations use the format MM/DD/YY HH:MM:SS and a 24-hour day. All latitude and longitude positions are given in decimal degrees.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%207%20-%20Quicklook%20and%20Tag%20Guide/Tag%20Guide%201.JPG)

The necessary columns (headers) include:
* _ID_ - The specific identifier for a tag deployment (species, deployment date, and tag number).
* _Animal ID_ - The given name or identifying number for a specific animal.
* _Tag_On_ - The date and time that the tag was deployed onto an animal.
* _Tag_Off_ - The data and time that the tag was deployed onto an animal.
* _Lat_On_ - The latitude position where the tag was deployed onto an animal.
* _Long_On_ - The longitude position where the tag was deployed onto an animal.
* _Recover_Time_ - The date and time that the tag was recovered from the ocean.
* _Recover_Lat_ - The latitude position where the tag was recovered from the ocean.
* _Recover_Long_ - The longitude position where the tag was recovered from the ocean.
* _Total Tag On Time HH:MM:SS_ - The total time that the tag spent on the animal (calculated during the prh creation process).
* _Total Data Time_ - The total data time during the deployment (likely the same as the total time spent on the animal).
* _Total Video Time_ - The total video time during the deployment. 
* _Notes_ - Any descriptive/contextual notes (e.g. "Tagged with one other whale", "Swam under boat then breached for 10 minutes").

Other (optional) columns related to data ownership or data/video auditing could include:
* _Study_Area_ - The general location of the deployment (e.g. Antarctic, Monterey, South Africa).
* _Project_ - The project name or funding source (e.g. NSF, LTER).
* _Drone_ - The animal's body length measured from a UAV drone.
* _Biopsy_ - Yes/No if there was a biopsy sample taken from the tagged animal.
* _Pregnant_ - Yes/No if the tagged animal was known to be pregnant.
* _Tag Type_ - The specific model of tag used for the deployment (e.g. Wireless, 2K, 4K).
* _Primary Camera View_ - The primary view from the tag camera throughout the deployment (e.g. Forward Left, Right Dorsal).
* _Feed_ - Yes/No if the tagged animal is foraging during the deployment period.
* _Prey_ - The type of prey being eaten by a foraging animal (e.g. Krill, Anchovies, Sand Lance, Milk).
* _Calls_ - Yes/No if the there are audible calls in the data.
* _Other Whales_ - Yes/No if other whales are visible on the video.
* _Breaches_ - Yes/No if the animal breaches during the deployment.
* _Flukes_ - Yes/No if flukes are visible from the tagged animal or other animals.
* _Short Description_ - A short overview of the deployment (e.g. "Bubble nets, lots of whales", "Dolphins bow-riding")
* _Location_ - The specific geographic area where the tag was deployed (e.g. "Santa Barbara Channel, "Andvord Bay")

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%207%20-%20Quicklook%20and%20Tag%20Guide/Tag%20Guide%202.JPG)

_**Creating Quicklook File**_

The quicklook file is a single ".jpg" that includes a snapshot of the data and metadata from a single tag deployment (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%207%20-%20Quicklook%20and%20Tag%20Guide/Quicklook.jpg)

In order to create a quicklook file, you will need to create some files and place them in the right locations within your file structure. These files and their locations are described in the final cell of the CATSprh script that creates the quicklook file, but we will outline them here as well. First, create a "Pics&Vids" folder that contains an identifying photo of the animal (a fluke image for a humpback whale or a dorsal fin image for other species) and a photo of the tag placement on the whale (see A and B in the figure below). Next, open the "...geoPtrack.kml" file in [Google Earth](https://www.google.com/earth/) and create a zoomed in image of the tag pseudo-track (file name = deployment ID + "kml") and a second, slightly zoomed out version (file name = deployment ID + "map") that shows some of the surrounding geographical context (see C and D in the figure below). Create a "QL" folder and place these two files inside this folder. Finally, choose two interesting or contextually significant frames (file name = deployment ID + "cam" and "cam2") from the videos (if the deployment has video) and place these files within the "QL" folder (see E and F in the figure below). Place your two new folders ("Pics&Vids" and "QL") within the deployment folder in your "tag_data" folder.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%207%20-%20Quicklook%20and%20Tag%20Guide/Quicklook%20Pieces.jpg)

If you have a tag guide ".xls" file set up and placed correctly within your file structure, the quicklook creation process will pull metadata from it. Once you have your files in the right locations, run the final cell of the CATSprh script to create the quicklook file.