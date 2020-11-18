**_CATSprh Script Cell 2_**

Once you have completed the video processing step (or if your deployment does not contain videos), move on to the second cell of the CATSprh script. Before running this cell, you will have to create a "header" file by filling in a provided ".xls" template with metadata about the deployment and information about tag slips. Start by naming this file with the deployment ID (eg. "mn170920-55"). In order to set this file up correctly, you will have to add in the deployment ID, the tag number, the location (latitude and longitude) where the animal was tagged, any time offset to account for time zone errors (typically this is 0 if the tag was set to the proper time zone correlated with deployment location), and the video number and time of any tag slips. For these tag slips, "Time1" is the first moment (in the video time) where the tag began to slip and "Time2" is he first moment when the tag stops moving. A time of 00:00.000 can be used for both times if a slip occurs before the numbered video begins. A filled-in example of the "header" file is shown below. 

![](https://github.com/wgough/CATS-Methods-Materials/blob/master/Photo%20Figures/Part%205%20-%20PRH%20Creation/Header%20File.JPG)

Once you have created the "header" file, run the second cell of the CATSprh script and it will request the ".mat" file from the data importation process and the "header" file that you just created. This cell should finish quickly and allow you to move on to the third cell.

**_CATSprh Script Cell 3**_

