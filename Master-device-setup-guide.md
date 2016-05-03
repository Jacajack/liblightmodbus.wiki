# Master device setup guide

## Adding to project
Easiest way to do it, is to [compile Modlib](Compiling-Modlib) and install it on your computer.

Then, add following to your header file:
```c
#include <modlib/modlib.h>
#include <modlib/master.h>
```

And let compiler know, to link Modlib, by adding this flag `-lmodlib`.


## Using basic master functions

To initialize library use this in your init funciton:
```c
uint8_t MODBUSMasterInit( )
```

This funciton sets up all master device structures etc.

Also, till this moment, you'll be able to access `MODBUSMaster` structure.
It contains information about current device status, we will come back to that later.

Now, you probably want to build frame and request slave for some data.
There are some functions capable of doing that, for example:
```c
uint8_t MODBUSBuildRequest03( uint8_t Address, uint16_t FirstRegister, uint16_t RegisterCount )
```
or
```c
uint8_t MODBUSBuildRequest06( uint8_t Address, uint16_t Register, uint16_t Value )
```

Formatted frame will be returned in `MODBUSMaster.Request.Frame` array of length `MODBUSMaster.Request.Length`.


When you sent your request to slave, we should give it some time, to process request. Let's wait for response.

...

Now, receive response and use `uint8_t` array to store it.

Parsing frames is really easy, though, look at code below:
```c
uint8_t MODBUSParseResponse( uint8_t *Frame, uint8_t FrameLength, uint8_t *RequestFrame, uint8_t RequestFrameLength )
```

This is funciton call needed to fully parse reponse, results will apear in `MODBUSMaster` structure.

If non-zero exit code is returned, response couldn't be fully parsed for some reason.

...

When `MODBUSMaster.Finished == 1` and `MODBUSParseResponse( ) == 0` response has been succesfully parsed.

Received register values are stored in `MODBUSMaster.Data` array of length `MODBUSMaster.DataLength`.

Each field contins those members:

|Field name  |Description                                               |
|------------|----------------------------------------------------------|
|`Address`   |`uint8_t` - Address of slave data is coming from          |
|`DataType`  |`MODBUSDataType` - Data type (coil, data register, etc.)  |
|`Register`  |`uint16_t` - Register, coil, etc. ID                      |
|`Value`     |`uint16_t` - Register, coil, etc. value                   |

Although, when `MODBUSParseResponse( )` did not return 0, exception code was returned by slave, or error occured when master was processing the repsponse.


Returned exception can be found in `MODBUSMaster.Exception`, and it contains following members:

|Field name  |Description                                     |
|------------|------------------------------------------------|
|`Address`   |`uint8_t` - Address of slave returning exception|
|`Funciton`  |`uint8_t` - ID of requested function            |
|`Code`      |`uint8_t` - Exception type                      |

Needless to say, all data in `MODBUSMaster` will be resetted when parsing function is called again.