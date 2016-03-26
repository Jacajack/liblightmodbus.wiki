# Slave device setup guide

## Adding to project
First of all, include `modlib.o` and `slave.o` in your project.

Later, include `modlib/modlib.h` and `modlib/slave.h` header files in your code, like this:
```c
#include "modlib/modlib.h"
#include "modlib/slave.h"
```

## Using basic master functions

To initialize library use this in your init funciton:
```c
void MODBUSSlaveInit( uint8_t Address, uint16_t *Registers, uint16_t RegisterCount )
```

|Parameter name  |Description                                     |
|----------------|------------------------------------------------|
|`Address`       |`uint8_t` - Slave device address                |
|`Registers`     |`uint16_t*` - Pointer to registers array        |
|`RegisterCount` |`uint16_t` - Registers count                    |

This funciton sets up all slave device structures etc.

Also, till this moment, you'll be able to access `MODBUSSlave` structure.
It contains information about current device status, we will come back to that later.

Now, all you can do is to wait for data coming from master, receive it and parse as shown below...

Use `uint8_t` array to store request.

Parsing frames is really easy, though, look at code below:
```c
void MODBUSParseRequest( uint8_t *Frame, uint8_t FrameLength )
```

This is funciton call needed to fully parse request, results will be directly applied to `MODBUSSlave.Registers` array.

