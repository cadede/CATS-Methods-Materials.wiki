_**Creating Position File**_

(_Disclaimer:_ There are many different methods for working with GPS data. The process described in this tutorial relates to the most common format used by the CATS tags, but that format could change in future tag versions. Regardless of your GPS data format, or even if you do not have any GPS datapoints, be sure to work through this process and run the described CATSprh script cells as they create the pseudo-track of the animal's movement and allow for subsequent creation of the quicklook file.)

  
The first step in the GPS processing and pseudo-track creation is to pull the GPS positions from the tag data into a separate ".pos" file. In order to do this, you must navigate to the "ublox_convert.exe" application file (contained within the "CATS Tools" folder) and run it to open the UI (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%206%20-%20GPS%20and%20Pseudotrack/UBXConvert%201.JPG)

Click the "Load file" button in the upper right corner of the UI and select the ".ubx" file in the "raw" folder of your deployment (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%206%20-%20GPS%20and%20Pseudotrack/UBXConvert%202.JPG)

Once you have selected your file, it will be loaded into the UI. When this process is complete (see figure below), check that the start/end dates/times align with your expectations and click the "Convert" button to create a ".pos.stat" file, a ".obx" file, and a ".kml" file.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%206%20-%20GPS%20and%20Pseudotrack/UBXConvert%203.JPG)

Once you have successfully created these files, open the CATSprh script in Matlab and run the first unnumbered cell below the PRH creation cells. This cell will...