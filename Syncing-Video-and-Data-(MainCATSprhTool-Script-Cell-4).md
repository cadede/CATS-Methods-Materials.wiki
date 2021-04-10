**_Imports:_** 
1) Data file (".mat") created by the "importCATSdata" script with variables: _Adata_, _Atime_, _data_
1) Movietimes files (".mat") created by Cell 1 of the "MainCATSprhTool" script
2) Variable outputs from previous cell

**_Outputs:_**
1) Added variables to the INFO (".mat") file: _CellNum_ (updated), _camon_, _audon_, _tagslip_, _GPS_, _whaleName_, _tagnum_, _DNorig_, _vidDN_, vidDurs_, _timedif_, _nocam_

**_Tutorial:_** 

This cell will align the time stamps from the videos with the data and set up some variables necessary for subsequent steps in the processing. In order for this cell to work properly, make sure that your "...movietimes.mat" file is present in the folder with the rest of your files. If that is the case, run this cell and move on to the next.