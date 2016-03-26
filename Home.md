# MODLIB
Modlib is very simple and lightweight C library for MODBUS protocol communication.
It is ought to run on AVR mcus, as well as on PCs.

# What can it do?
Currently, Modlib is under heavy development and isn't fully functional yet.
Full support for Modbus protocol's main functions is planned.

Library is targetted to run on small devices, such as microcontrollers.
Code uses dynamic memory alocation and Modbus frames parsing using unions, for minimized resources use.

# How to use it?
It depends on what you want your device to be...
[Here](Master-device-setup-guide) is guide for master devices, and [there](Slave-device-setup-guide) is for slave devices.
You can implement both, that's easy, just read through both guides carefully.

