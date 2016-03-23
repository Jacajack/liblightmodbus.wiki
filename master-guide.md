# Master device setup guide

## Adding to project
First of all, include `modlib.o` and `master.o` in your project.

Later, include `modlib/modlib.h` and `modlib/master.h` header files in your code, like this:
```c
#include "modlib/modlib.h"
#include "modlib/master.h"

```

## First steps

To initialize library use this in your init funciton:
```c
MODBUSMasterInit( );
```

This funciton sets up all master device structures etc.

Also, till this moment, you'll be able to access `MODBUSMaster` structure.
It contains information about current device status, we will come back to that later.

Now, you probably want to build frame and request slave for some data.
*Unfortunatly, modlib can't build frames yet (I need couple of days more), so this part will be explained in future...*

When you sent your request to slave, we should give it some time, to process request. Let's wait for response.

...

Now, receive response and use `uint8_t` array to store it.

Parsing frames is really easy, though, look at code below:
```c
MODBUSParseResponse( ReceivedFrame, ReceivedFrameLength, SentFrame, SentFrameLength );
```

This is funciton call needed to fully parse reponse, results will apear in `MODBUSMaster` structure.


...

When `MODBUSMaster.Finished == 1` and `MODBUSMaster.Error == 0` response is succesfully parsed.

Received register values are stored in `MODBUSMaster.Data` array of length `MODBUSMaster.DataLength`.

Each field contins those members:

|Field name  |Description                                     |
|------------|------------------------------------------------|
|`Address`   |`uint8_t` - Address of slave data is coming from|
|`DataType`  |`enum` - Data type (coil, data register, etc.)  |
|`Register`  |`uint16_t` - Register, coil, etc. ID            |
|`Value`     |`uint16_t` - Register, coil, etc. value         |

Although, when `MODBUSMaster.Error != 0`, exception code was returned by slave, or error occured when master was processing the repsponse.
Returned exception can be found in `MODBUSMaster.Exception`, and it contains following members:

|Field name  |Description                                     |
|------------|------------------------------------------------|
|`Address`   |`uint8_t` - Address of slave returning exception|
|`Funciton`  |`uint8_t` - ID of requested function            |
|`Code`      |`uint8_t` - Exception type                      |

Needless to say, all data in `MODBUSMaster` will be resetted when parsing function is called again.