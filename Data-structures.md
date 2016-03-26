# Data structures

Defined in `modlib/master/mtypes.h` and `modlib/slave/stypes.h`

## Master

### Master status

`typedef struct {...} MODBUSMasterStatus;`

|Member      |Description                                                |
|------------|-----------------------------------------------------------|
|`Data`      |`MODBUSData*` - Array with data received from slave        |
|`Exception` |`MODBUSException` - Optional exception returned by slave   |
|`Request`   |`MODBUSRequestStatus` - Formatted request status           |
|`DataLength`|`uint8_t` - `Data` array length                            |
|`Error`     |`uint8_t` - Did slave return exception or some error occur?|
|`Finished`  |`uint8_t` - Is response frame completly parsed?            |

All master configuration is stored in structure of this type - `MODBUSMaster`.

### Slave data unit

`typedef struct {...} MODBUSData;`

|Member      |Description                                     |
|------------|------------------------------------------------|
|`Address`   |`uint8_t` - Address of slave data is coming from|
|`DataType`  |`enum` - Data type (coil, data register, etc.)  |
|`Register`  |`uint16_t` - Register, coil, etc. ID            |
|`Value`     |`uint16_t` - Register, coil, etc. value         |

### Exception

`typedef struct {...} MODBUSException;`

|Member      |Description                                     |
|------------|------------------------------------------------|
|`Address`   |`uint8_t` - Address of slave returning exception|
|`Funciton`  |`uint8_t` - ID of requested function            |
|`Code`      |`uint8_t` - Exception type                      |

### Request status

`typedef struct {...} MODBUSRequestStatus;`

|Member      |Description                                     |
|------------|------------------------------------------------|
|`Frame`     |`uint8_t*` - Request frame                      |
|`Length`    |`uint8_t` - Frame length in bytes               |

## Slave

### Slave status

`typedef struct {...} MODBUSSlaveStatus;`

|Member          |Description                                       |
|----------------|--------------------------------------------------|
|`Address`       |`uint8_t` - Slave device address                  |
|`Registers`     |`uint16_t*` - Pointer to holding registers array  |
|`RegisterCount` |`uint16_t` - Holding registers count              |
|`Response`      |`MODBUSResponseStatus` - Formatted response status|

### Response status

`typedef struct {...} MODBUSSlaveStatus;`

|Member      |Description                                     |
|------------|------------------------------------------------|
|`Frame`     |`uint8_t*` - Response frame                     |
|`Length`    |`uint8_t` - Frame length in bytes               |
