# Slave device setup guide

## Adding to project
Easiest way of doing so is to [compile Modlib](Compiling-Modlib).

Later add following to your header file:
```c
#include <modlib/modlib.h>
#include <modlib/slave.h>
```

And this flag `-lmodlib` to your compiler call.


## Using basic master functions

To initialize library call this function in your init funciton:
```c
uint8_t MODBUSSlaveInit( uint8_t Address )
```

This funciton sets up all slave device structures etc.

|Parameter name  |Description                                     |
|----------------|------------------------------------------------|
|`Address`       |`uint8_t` - Slave device address                |


After that (or before), add for example following:
```c
MODBUSSlave.Registers = <pointer to uint16_t array>;
MODBUSSlave.RegisterCount = <array length>;
```


Also, till this moment, you'll be able to access `MODBUSSlave` structure.
It contains information about current device status, we will come back to that later.

Now, all you can do is to wait for data coming from master, receive it and parse as shown below...

Use `uint8_t` array to store request.

Parsing frames is really easy, though, look at code below:
```c
uint8_t MODBUSParseRequest( uint8_t *Frame, uint8_t FrameLength )
```

This is funciton call needed to fully parse request, results will be directly applied to `MODBUSSlave.Registers` array.

Parsing frames triggers creating responses for master. Those are stored in `MODBUSSlave.Response`. When `MODBUSSlave.Finished == 1` and `MODBUSSlave.Response.Length > 0` response is ready and it can be sent back to master.

