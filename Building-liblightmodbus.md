## PC

To build `liblightmodbus` for PC follow these steps:

1. Clone git repository - `git clone https://github.com/Jacajack/liblightmodbus.git && cd liblightmodbus`
2. Run configuration generator - `./genconf.sh <your options>`
3. Run makefile - `make all`

The library can be then installed on your computer using `install` makefile target. Obviously, `uninstall` reverses the changes.

## AVR
1. Clone git repository - `git clone https://github.com/Jacajack/liblightmodbus.git && cd liblightmodbus`
2. Run configuration generator - `./genconf.sh --endian little <your options>`
3. Run AVR makefile - `make -f makefile-avr MCU=<your MCU>`