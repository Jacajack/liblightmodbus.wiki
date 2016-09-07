# Building liblightmodbus

Building `liblightmodbus` is fairly easy, but you might want to install it as a `deb` package, anyway, take a look below.

## PC

To compile `liblightmodbus` for PC follow these steps:

1. Clone git repository - `git clone https://github.com/Jacajack/liblightmodbus.git && cd liblightmodbus`
2. Run makefile - `make all`

If you'd like, you can install it as a static library on your system.
To do so, run `sudo make install`. This will install necessary header files, and a static library file.
Changes can be undone by running `sudo make uninstall`


## AVR

Compiling for AVR is even easier. You just need to have Python installed.

1. Clone git repository - `git clone https://github.com/Jacajack/liblightmodbus.git && cd liblightmodbus`
2. Run library creator - `./make-avr.py`

This will start simple terminal application, that will compile and link library for you.
Object files can be later found in `obj` directory. One that interests you is called `liblightmodbus.o` - it includes all options you had selected before.


