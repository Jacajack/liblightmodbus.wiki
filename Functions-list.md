# Functions list
## Core

#####`MODBUSSwapEndian( ... )`
###### Declaration
`uint16_t MODBUSSwapEndian( uint16_t Data )`
###### Description
Swap endinness of given data
###### Parameters table
|Parameter   |Description                                                |
|------------|-----------------------------------------------------------|
|`Data`      |`uint16_t` - Data to have endiannes swapped                |
###### Returned data
`uint16_t` - data with swapped endianness

<hr>

#####`MODBUSCRC16( ... )`
###### Declaration
`uint16_t MODBUSCRC16( uint8_t *Data, uint16_t Length )`
###### Description
Calculate CRC16 redundancy check of data of given length
###### Parameters table
|Parameter   |Description                                                |
|------------|-----------------------------------------------------------|
|`Data`      |`uint8_t*` - Array with data                               |
|`Length`    |`uint16_t` - Length of data to use                          |
###### Returned data
`uint16_t` - CRC16 value


## Master
### Base

#####`MODBUSMasterInit( ... )`
###### Declaration
`void MODBUSMasterInit( )`
###### Description
Init master device

<hr>

#####`MODBUSParseException( ... )`
###### Declaration
`void MODBUSParseException( union MODBUSParser *Parser )`
###### Description
Parse exception frame and put results in `MODBUSMaster.Exception` structure, see [data structures](Data-structures).
###### Parameters table
|Parameter   |Description                                                |
|------------|-----------------------------------------------------------|
|`Data`      |`union MODBUSParser` - frame parser union with frame data  |

<hr>

#####`MODBUSParseResponse( ... )`
###### Declaration
`uint8_t MODBUSParseResponse( uint8_t *Frame, uint8_t FrameLength, uint8_t *RequestFrame, uint8_t RequestFrameLength )`
###### Description
Parse response received from slave device, after it parsed given request.
Parsed data is written into `MODBUSMaster.Data` array, see [data structures](Data-structures).
Function need data received from slave, as well as data sent to slave.
###### Parameters table
|Parameter             |Description                                      |
|----------------------|-------------------------------------------------|
|`Frame`               |`uint8_t*` - Array containing frame              |
|`FrameLength`         |`uint16_t` - Frame array length                  |
|`RequestFrame`        |`uint8_t*` - Array containing request frame      |
|`RequestFrameLength`  |`uint16_t` - REquest frame array length          |
###### Returned data
`uint8_t` - parsing errors (if 0, frame had been parsed successfully)


### Basic ( TODO )

## Slave ( TODO )
### Base
### Basic

