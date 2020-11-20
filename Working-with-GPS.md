_**Creating Position File**_

The first step in the GPS processing and pseudo-track creation is to pull the GPS positions from the tag data into a separate ".pos" file. In order to do this, you must navigate to the "ublox_convert.exe" application file (contained within the "CATS Tools" folder) and run it to open the UI (see figure below).

**Add UBXConvert 1**

Click the "Load file" button in the upper right corner of the UI and select the ".ubx" file in the "raw" folder of your deployment (see figure below).

**Add UBXConvert 2**

Once you have selected your file, it will be loaded into the UI. When this process is complete (see figure below), check that the start/end dates/times align with your expectations and click the "Convert" button to create a ".pos.stat" file, a ".obx" file, and a ".kml" file.

Once you have successfully created these files, open the CATSprh script in Matlab and run the first unnumbered cell below the PRH creation cells. This cell will...