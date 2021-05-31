**_Imports:_** 
1) Data file (".mat") created by the "importCATSdata" script with variables: _Adata_, _Atime_, _data_
2) Variable outputs from [previous cell](https://github.com/wgough/CATS-Methods-Materials/wiki/Whale-Orientation-Frame-(MainCATSprhTool-Script-Cells-8.1-and-8.2))

**_Primary Outputs:_**
1) Added/adjusted and saved variables to the INFO (".mat") file: _CellNum_, _flownoise_, _AUD_, _Jig_

**_Important Variables Created:_**
1) _AUD_ variable structure with metadata about the audio data
2) _flownoise_ variable with speed data calculated from flow noise
3) _Jig_ variable with speed data calculated from tag jiggle

**_Tutorial:_** 

The calculation of swimming speed is split across two cells. The first calculates the speed from the intensity of the flow noise (hydrophone signal) while the second calculates the speed from the intensity of the tag jiggle (small-scale movements in the accelerometer signal). Run these two cells and then move on to the [next cell](https://github.com/wgough/CATS-Methods-Materials/wiki/Calibrating-Swimming-Speed-(MainCATSprhTool-Script-Cell-11)).
