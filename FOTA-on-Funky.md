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

### Install RFM69 and WirelessPrograming libraries
Copy [RFM69](https://github.com/vvvlc/Funky-FOTA/tree/master/libraries/RFM69-1472d9d4750abc83184ee642713afb046e7a288a) and [WirelessPrograming libraries](https://github.com/vvvlc/Funky-FOTA/tree/master/libraries/WirelessProgramming-522a88e3559338d2bf10e04d0db0405377e74854) in your Arduino Library folder. For details see [how to install libraries - Manual installation](https://www.arduino.cc/en/Guide/Libraries)  

### Setup Funky as Gateway
Compile and upload example for RFM69 - [WirelessProgramming_gateway](https://github.com/vvvlc/Funky-FOTA/blob/master/libraries/RFM69-1472d9d4750abc83184ee642713afb046e7a288a/Examples/WirelessProgramming_gateway/WirelessProgramming_gateway.ino) into Funky that does not have modified Caterina. From now on this Funky serves as gateway you need to identify its serial port. Gateway has NetworkID: 250, NodeID: 254.

### Setup Funky as Node
Upload RFM69 - [WirelessProgramming_node](https://github.com/vvvlc/Funky-FOTA/blob/master/libraries/RFM69-1472d9d4750abc83184ee642713afb046e7a288a/Examples/WirelessProgramming_node/WirelessProgramming_node.ino) example to the second Funky that contains modified Catarina.

From now on this second Funky can receive request to upload new firmware.

Node firmware
* communicates via Serial1 @ 9600 baud rate (you can change it via ```#define SerialX Serial1```) 
* d - displays content of internal flash on certain addresses ```0x0000```, ```0x3800``` and ```0x3870```
* R - shows RFM69 registers

Node has NetworkID: 250, NodeID: 254.

### FOTA 
1. Modify [WirelessProgramming_node](https://github.com/vvvlc/Funky-FOTA/blob/master/libraries/RFM69-1472d9d4750abc83184ee642713afb046e7a288a/Examples/WirelessProgramming_node/WirelessProgramming_node.ino) or use any sketch as example. Pay attention to its size that must be less than 14334B!!!
1. Find location of HEX file and prepare it for FOTA by [prepareFotaHEX.sh](https://github.com/vvvlc/Funky-FOTA/blob/master/libraries/WirelessProgramming-522a88e3559338d2bf10e04d0db0405377e74854/prepareFotaHEX.sh).
```
./prepareFotaHEX.sh my.hex
```
This generates my.hex.padded.hex that is ready for FOTA.
3. Send it to noda via Gateway
```
./WirelessProgramming.py -d -t 123 -s /dev/ttyACM0 -f my.hex.padded.hex
```
 *    -d debug (more messages)
 *    -t id of target node
 *    -s serial port of Gateway
 *    -f padded hexfile prefixed with length

Expected output of python script
```
TO:123
Moteino: [TO:123:OK]
TARGET SET OK
File found, passing to Moteino...
FLX?

FLX?

Moteino: [FLX?OK]
HANDSHAKE OK!
TX > FLX:0:100000000C94E2000C940A010C940A010C940A016D
Moteino: FLX:0:OK
TX > FLX:1:100010000C940A010C940A010C940A010C940A0134
Moteino: FLX:1:OK
TX > FLX:2:100020000C940A010C940A010C9466060C94F804D2
Moteino: FLX:2:OK
....
TX > FLX:277:10114A0000000000000000FC0643072607360712CD
Moteino: FLX:277:OK
TX > FLX:278:04115A000723070060
Moteino: FLX:278:OK
Moteino: [FLX?OK]
HANDSHAKE OK!
SUCCESS!
```

After successful transfer Node gets restarted with new firmware.
Note: It is responsibility of application to call 
```C
CheckForWirelessHEX(radio, NULL, true);
```
that handles incoming requests for firmware update.