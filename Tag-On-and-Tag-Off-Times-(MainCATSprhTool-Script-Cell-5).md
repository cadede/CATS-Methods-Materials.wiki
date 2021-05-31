**_Imports:_** 
1) Data file (".mat") created by the "importCATSdata" script with variables: _Adata_, _Atime_, _data_
2) Variable outputs from [previous cell](https://github.com/wgough/CATS-Methods-Materials/wiki/Syncing-Video-and-Data-(MainCATSprhTool-Script-Cell-4))

**_Primary Outputs:_**
1) Added/adjusted and saved variables to the INFO (".mat") file: _CellNum_, _tagon_, _nopress_

**_Important Variables Created:_**
1) _tagon_ variable with data for when the tag was attached to the animal
2) _nopress_ variable that determines if there is pressure (depth) data in the dataset

**_Tutorial:_** 

This cell will allow you to choose the exact moments when the tag is deployed (tag on) and when the tag falls off of the animal (tag off). Run the cell and a graph will appear that looks similar to the previous graph in the third cell (choosing your truncation period) with the depth and acceleration plotted (see figure below). This time, however, the overlaid yellow box denotes the time that the tag is on the whale. 

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/TagOnOff%201.jpg)

Zoom in to the edges of the box (right clicking with the mouse will zoom) and left click to change the boundaries. For the starting boundary, you will typically be looking near for a large acceleration spike that directly proceeds a change in the overall magnitude and visual shape of the accelerometer signal (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/TagOnOff%202.jpg)

For the ending boundary, you will typically be looking for a similarly large acceleration spike (and change in the magnitude/shape of the acceleromater signal) that corresponds to a shift in the depth trace from curving to a straight upward trend (if the tag fell off at depth and is floating towards the surface) or a period of zero depth (if the tag fell off at the surface or during a breach). See the figure below for an example of this ending boundary.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/TagOnOff%203.jpg)

Once you have chosen your boundaries, press enter to lock in your selection. The command window will now display the "Tagon" and "Tagoff" date/times as well as the the total "Cam(era) Time" and "Aud(io) Time" (see figure below). Now is a good time to put this information in the appropriate place in your "TAG GUIDE" for later metadata.

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/TagOnOff%204.JPG)

If you are satisfied with your boundaries and text output, move on to the [next cell](https://github.com/wgough/CATS-Methods-Materials/wiki/Preliminary-Calibrations-(MainCATSprhTool-Script-Cell-6)).