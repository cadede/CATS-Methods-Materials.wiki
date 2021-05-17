_**File Structure**_

The following is a suggested file structure that will allow you to make a quicklook file with all of the necessary information. If you are following this structure, the highest level should be a "CATS" folder. Within this, the important folders are "tag_data" (includes any files that are created through the tag data processing steps), "tag_data_raw" (includes the raw, unprocessed deployment data), "location data" (includes locational metadata such as identifying photos or videos of the deployment procedure), "Calibrations" (includes calibration files for each working tag), and the tag guide ".xls" file ([described here](https://github.com/wgough/CATS-Methods-Materials/wiki/Tag-Guide)).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%207%20-%20Quicklook%20and%20Tag%20Guide/File%20Struct%201.JPG)

Within the "tag_data_raw" folder, create a folder for each tagging location (e.g. Alaska, Falklands, Hawaii) and within each location folder, create a folder for each year. So the file path for a raw tag deployment might be: _"F:\CATS\tag_data_raw\Alaska\2019\mn190720-55"_. Within the "tag_data" folder, create a folder for each deployment that has the location in the file name, so a potential file path looks like: _"F:\CATS\tag_data\mn190720-55 (SE Alaska)"_. Place the finished prh file and any other files created by the "MainCATSprhTool" script into this folder (see figure below).

![](https://github.com/wgough/CATS-Methods-Materials-Photos/blob/master/Photo%20Figures/Part%207%20-%20Quicklook%20and%20Tag%20Guide/File%20Struct%202.JPG)
