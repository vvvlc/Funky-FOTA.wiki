# How to use FOTA on Funky
## What do you need
1. Two [Funky V3](http://harizanov.com/wiki/wiki-home/funky-v3/) devices
 * first is used as Gateway
 * second is updated 
2. ISP for Funky, Funky is 3V device you cannot use Arduino UNO because it is 5V device (but you can use a Funky as ISP)

## Step by Step guide
1. Burn modified [Caterina.hex] (https://github.com/vvvlc/Funky-FOTA/blob/master/caterina-38d2b4ebc25134a8c4faa8b01f6d9e735e210981/caterina-lilypadusb/Caterina.hex)

Note: you can recompile it via [makefile](https://github.com/vvvlc/Funky-FOTA/blob/master/caterina-38d2b4ebc25134a8c4faa8b01f6d9e735e210981/caterina-lilypadusb/Makefile)
```
make clean
make
``` 
Identify address of ```__do_spm``` function in [Caterina.lss] (https://github.com/vvvlc/Funky-FOTA/blob/master/caterina-38d2b4ebc25134a8c4faa8b01f6d9e735e210981/caterina-lilypadusb/Caterina.lss#L121)
Find string ```<__do_spm>:``` in our case it is ```000070ac <__do_spm>:```, the address is ```0x70ac```

2. 