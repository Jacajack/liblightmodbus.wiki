# Errors management in Modlib

Almost every function in Modlib returns error code, when completes.
Here is table how to interpret those values:

|Value|Macro                            |Information                                                       |
|:---:|:-------------------------------:|------------------------------------------------------------------|
|0    |`MODBUS_ERROR_OK`                |Function execution succesful                                      |
|1    |`MODBUS_ERROR_PARSE`             |Frame wasn't parsed for some reason (eg. function not supported)  |
|2    |`MODBUS_ERROR_EXCEPTION`         |Exception frame sent or received                                  |
|4    |`MODBUS_ERROR_CRC`               |Frame contained an invalid CRC value                              |
|8    |`MODBUS_ERROR_ALLOC`             |Error occured when attempted to allocate memory                   |
|16   |`MODBUS_ERROR_OTHER`             |Function exited because of other reason (eg. an invalid parameter)|
|32   |`MODBUS_ERROR_FRAME`             |Frame contained invalid data (when slave sent in bad data)        |