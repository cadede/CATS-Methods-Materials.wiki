_**Creating Position File**_

(_Disclaimer:_ There are many different methods for working with GPS data. The process described in this tutorial relates to the most common format used by the CATS tags, but that format could change in future tag versions. Regardless of your GPS data format, or even if you do not have any GPS datapoints, be sure to work through this process and run the described "MainCATSprhTool" script cells as they create the pseudo-track of the animal's movement and allow for subsequent creation of the quicklook file.)

  
The first step in the GPS processing and pseudo-track creation is to pull the GPS positions from the tag data into a separate ".pos" file. In order to do this, you must navigate to the "ublox_convert.exe" application file (contained within the "CATS Tools" folder) and run it to open the UI (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%206%20-%20GPS%20and%20Pseudotrack/UBXConvert%201.JPG)

Click the "Load file" button in the upper right corner of the UI and select the ".ubx" file in the "raw" folder of your deployment (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%206%20-%20GPS%20and%20Pseudotrack/UBXConvert%202.JPG)

Once you have selected your file, it will be loaded into the UI. When this process is complete (see figure below), check that the start/end dates/times align with your expectations and click the "Convert" button to create a ".pos.stat" file, a ".obx" file, and a ".kml" file.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%206%20-%20GPS%20and%20Pseudotrack/UBXConvert%203.JPG)

Once you have successfully created these files, open the "MainCATSprhTool" script in Matlab, load in your prh file, and run the first unnumbered cell below the PRH creation cells. This cell create a series of graphs with on-screen instructions given for each. The first is a graph of possible GPS positions to use as a final position in your pseudo-track. If you do not choose one of these positions, the tag recovery location will be taken from the tag guide and used instead. The second graph contains a subplot of the depth with the first and final GPS positions marked as well as a subplot of all GPS positions (see figure below). Even if the tag recovery occured a significant time after the tag fell off of the animal (assumed), move this point (red box) to align with the end of your data. If these are your only GPS positions, they may not be completely accurate, but they help to bound the pseudo-track and are better than having no positions.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%206%20-%20GPS%20and%20Pseudotrack/GPS%202.jpg)

The third graph looks the same as the previous, except the bottom subplot is expanded and allows for the removal of bad GPS points (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%206%20-%20GPS%20and%20Pseudotrack/GPS%203.jpg)

Once you have locked in your changes and selections on these screens, another graph will appear with a raw pseudo-track (in blue) and a geo-referenced pseudo-track (in pink) that includes GPS positions (see figure below). If you do not have any GPS positions, there will be a single, raw pseudo-track (in pink).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%206%20-%20GPS%20and%20Pseudotrack/GPS%204.jpg)

At this point, the cell will ask you to find and load the "UTC location spreadsheet", a reference ".xls" file that includes the UTC time offset and latitude/longitude positions for multiple global locations (see figure below). This file is in the templates folder, but is not regularly updated, so if it is not accurate for your data or if the file cannot be found, you can also enter the UTC offset manually.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%206%20-%20GPS%20and%20Pseudotrack/GPS%206.JPG)

Once you have loaded this file and the cell has finished running, continue and run the following cell to save your pseudo-track and related files, including trackplot and netCDF (.nc) file structures. The netCDF creation process produces a graph of multiple prh variables: depth, pitch, roll, heading, and speed (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%206%20-%20GPS%20and%20Pseudotrack/Save%20GPS%201.jpg)

Check this graph for any noticeable errors and, if it looks accurate, move on to the final cell (quicklook file creation).

NOTE: MAKE SURE THAT YOUR LAST POINT IS MOVED TO BE A TIME WHERE THE TAG IS ON THE WHALE