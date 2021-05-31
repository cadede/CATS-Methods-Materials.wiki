**_Imports:_** 
1) Data file (".mat") created by the "importCATSdata" script with variables: _Adata_, _Atime_, _data_
2) Variable outputs from [previous cell](https://github.com/wgough/CATS-Methods-Materials/wiki/Calibrating-Swimming-Speed-(MainCATSprhTool-Script-Cell-11))

**_Primary Outputs:_**
1) Added/adjusted and saved variables to the INFO (".mat") file: _CellNum_, _prhfile_, _INFO_
2) PRH (".mat") file with variables: _Aw_, _At_, _Gw_, _Gt_, _fs_, _pitch_, _roll_, _head_, _p_, _T_, _Light_, _Mt_, _Mw_, _GPS_, _DN_, _speed_, _speedstats_, _JigRMS_, _tagon_, _camon_, _vidDN_, _vidNam_, _vidDurs_, _viddeploy_, _flownoise_, _INFO_

**_Important Variables Created:_**
1) _Aw_ variable with accelerometer data calibrated and converted into the animal's orientation frame
2) _Gw_ variable with gyroscope data calibrated and converted into the animal's orientation frame
3) _Mw_ variable with magnetometer data calibrated and converted into the animal's orientation frame
4) _INFO_ variable structure with variables: _b_, _inc_, _dec_, _whaleName_, _tagnum_, _notes_, _timedif_, _CAL_, _W_, _tagprh_, _calperiod_, _calperiodI_, _Wchange_, _tagslip_, _TempInternal_, _NoPressure_, _UTC_, _prhcreated_, _creator_, _Hzs_, _aud_

**_Tutorial:_** 

Run this cell and it will save all relevant variables into a single "XXHzprh.mat" file with the ID and sample rate of your deployment in the file name. This file includes everything necessary to analyze calibrated inertial sensor data. Other aspects such as the creation of videos with synced data require the "movieTimes.mat" file created in the first cell of the "MainCATSprhTool" script. Creation of the pseudo-track and the input of any GPS positions will also need to be performed separately. A method of working with GPS data from ".ubx" files is outlined in a separate section of this wiki. Creation of the quicklook file (a single image with relevant deployment data) is also detailed in a separate wiki section and will requires the creation of a tag guide with deployment-specific metadata.