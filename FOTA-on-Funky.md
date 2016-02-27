# How to use FOTA on Funky
## What do you need
1. Two [Funky V3](http://harizanov.com/wiki/wiki-home/funky-v3/) devices
 * first is used as Gateway
 * second is updated 
2. ISP for Funky, Funky is 3V device you cannot use Arduino UNO because it is 5V device (but you can use a Funky as ISP)

## Step by Step guide
### Burn modified [Caterina.hex] (https://github.com/vvvlc/Funky-FOTA/blob/master/caterina-38d2b4ebc25134a8c4faa8b01f6d9e735e210981/caterina-lilypadusb/Caterina.hex)
```
avrdude -v -v -patmega32u4 -cstk500v1 -b19200 -e -Ulock:w:0x3F:m -Uefuse:w:0xce:m -Uhfuse:w:0xd8:m -Ulfuse:w:0xff:m -P/dev/ttyACM0
avrdude -v -v -patmega32u4 -cstk500v1 -b19200 -Uflash:w:Caterina.hex:i -Ulock:w:0x2F:m   -P/dev/ttyACM0
```
If you want you can recompile Caterina via [makefile](https://github.com/vvvlc/Funky-FOTA/blob/master/caterina-38d2b4ebc25134a8c4faa8b01f6d9e735e210981/caterina-lilypadusb/Makefile)
```
make clean
make
``` 
Identify address of ```__do_spm``` function in [Caterina.lss] (https://github.com/vvvlc/Funky-FOTA/blob/master/caterina-38d2b4ebc25134a8c4faa8b01f6d9e735e210981/caterina-lilypadusb/Caterina.lss#L121)
Find string ```<__do_spm>:``` in our case it is ```000070ac <__do_spm>:```, the address is ```0x70ac```

In case you have different address than ```0x70ac```, you have to modify [WirelessHEX69.cpp](https://github.com/vvvlc/Funky-FOTA/blob/master/libraries/WirelessProgramming-522a88e3559338d2bf10e04d0db0405377e74854/WirelessHEX69.cpp#L48) to fix location of SPM wrapper function.
``` C
#define SLLOCJMP ((do_spm_t)(0x70ac>>1))
```
### install [RFM69](https://github.com/vvvlc/Funky-FOTA/tree/master/libraries/RFM69-1472d9d4750abc83184ee642713afb046e7a288a) and [WirelessPrograming libraries](https://github.com/vvvlc/Funky-FOTA/tree/master/libraries/WirelessProgramming-522a88e3559338d2bf10e04d0db0405377e74854) in your Arduino IDE
### compile and upload example for RFM69 - [WirelessProgramming_gateway](https://github.com/vvvlc/Funky-FOTA/blob/master/libraries/RFM69-1472d9d4750abc83184ee642713afb046e7a288a/Examples/WirelessProgramming_gateway/WirelessProgramming_gateway.ino) into Funky that does not have modified Caterina. This Funky serves as gateway.

