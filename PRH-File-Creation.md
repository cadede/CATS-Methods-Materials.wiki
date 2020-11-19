**_CATSprh Script Cell 2 - Data Import_**

Once you have completed the video processing step (or if your deployment does not contain videos), move on to the second cell of the CATSprh script. Before running this cell, you will have to create a "header" file by filling in a provided ".xls" template with metadata about the deployment and information about tag slips. Start by naming this file with the deployment ID (e.g. "mn170920-55"). In order to set this file up correctly, you will have to add in the deployment ID, the tag number, the location (latitude and longitude) where the animal was tagged, any time offset to account for time zone errors (typically this is 0 if the tag was set to the proper time zone correlated with deployment location), and the video number and time of any tag slips. For these tag slips, "Time1" is the first moment (in the video time) where the tag began to slip and "Time2" is he first moment when the tag stops moving. A time of 00:00.000 can be used for both times if a slip occurs before the numbered video begins. A filled-in example of the "header" file is shown below. 

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/Header%20File.JPG)

Once you have created the "header" file, run the second cell of the CATSprh script and it will request the ".mat" file from the data importation process and the "header" file that you just created. This cell should finish quickly and allow you to move on to the third cell.

_**CATSprh Script Cell 3 - Truncation**_

This cell will truncate the data in order to lower the file size and remove unnecessary segments (e.g. if the tag was turned/left on for a long period on the boat before/after the deployment). Run this cell and the following graph will appear with the depth and accelerometer data plotted. The data within the yellow box will be included and any white portions will be removed. If you are satisfied with the automatically generated period (some short amount of extra data is fine on both ends of the deployment), press enter twice to lock in your selection. If you would like to change the selection, follow the on-screen prompts (press enter, then press either the 1 or 2 keys to change the start or end of the selection, respectively.

**Add in Truncation 1 Photo**

Once you have locked in your selection, another graph will appear showing the new, truncated depth trace (shown below) and the command window will display the new "data start" and "data end" dates/times.

**Add in Truncation 2 Photo**

Check both the graphical and text outputs and make sure that they align with your expectations and haven't truncated anything important from the time period on the whale. Once you are satisfied, move on to the fourth cell.

_**CATSprh Script Cell 4 - Syncing Video and Data**_

This cell is very quick and will set up some variables necessary for subsequent steps in the processing. Run this cell and move on to the fifth cell.

_**CATSprh Script Cell 5 - Tag On/Off Times**_

