# MPC Live Controller Midi messages

This analysis concerns mainly the MPC Live, and is probably applicable to the overall last generation MPC family, including the Force.  
It was done with a special library I wrote , that being used with LD_PRELOAD allows to dump all midi traffic between the MPC standalone software and the MPC controller on the console.  

You will find more details here : https://github.com/TheKikGen/MPC-LiveXplore/tree/master/src/preload_libs

![MPC CC internal controller mapping](https://github.com/TheKikGen/MPC-LiveXplore/blob/master/pic/MPC%20LIve%20Controller%20-%20Midi%20mapping.png?raw=true)

The MPC Live controller is connected internally to the USB bus.  So it is possible to see it with a classical "amidi -l linux command" : 

````
# amidi -l
Dir Device    Name
IO  hw:1,0,0  MPC Public
IO  hw:1,0,1  MPC Private
IO  hw:1,0,2  MPC MIDI Port A
IO  hw:1,0,3  MPC MIDI Port B
# 
````
The MPC Live has 2 "external" jack midi ports, that are connected to the USB port A / B by the MPC software.  
The PUBLIC port on cable 0 is used to handle specific sysex traffic, and notably pads leds and colors.   
The PRIVATE port on cable 1 is used to manage buttons, buttons led, and pad press.  

when launched, the first sysex message sent by the MPC software (MPC) is a universal identity request sysex message ( check [midi.org universal sysex messages](https://www.midi.org/specifications-old/item/table-4-universal-system-exclusive-messages) ) :

````
MPC      --> hw:1,0,0 = F0 7E 00 06 01 F7                                | .~....
````

The controller will reply by saying "hi I'm a MPC Live", and will send the serial number (replaced by X in the dump below) : 

````
                                           v---- 3B here is the identification code of the MPC LIVE
hw:1,0,1 --> MPC      = F0 7E 00 06 02 47 3B 00 19 00 01 01 01 7F 00 00  | .~...G;.........
                        00 00 41 31 XX XX XX XX XX XX XX XX XX XX XX XX  | ..A1XXXXXXXXXXXX
                        XX 00 F7                                         | X..
````

Then, the software sends some color pads initialization to set all pads to "black" :
````
F0 47 7F 3B 64 00 03 00 01 01 F7 
F0 47 7F 3B 64 00 03 01 01 01 F7 
F0 47 7F 3B 64 00 03 02 00 00 F7 
etc....    
````
The "pad color" sysex message has the following structure :  
F0 47 7F 3B 65 00 04 [Pad #] [R] [G] [B] F7

The full message :
````
MPC      --> hw:1,0,0 = F0 47 7F 3B 62 00 01 65 F7 F0 47 7F 3B 64 00 03  | .G.;b..e..G.;d..
                        00 01 01 F7 F0 47 7F 3B 64 00 03 01 01 01 F7 F0  | .....G.;d.......
                        47 7F 3B 64 00 03 02 00 00 F7 F0 47 7F 3B 64 00  | G.;d.......G.;d.
                        03 03 00 00 F7 F0 47 7F 3B 63 00 03 00 00 00 F7  | ......G.;c......
                        F0 47 7F 3B 63 00 03 01 00 00 F7 F0 47 7F 3B 41  | .G.;c.......G.;A
                        00 00 F7 F0 7E 00 06 01 F7                       | ....~....
````
Then again an identity request, and some more pad settings, with default colors :
  
````
hw:1,0,1 --> MPC      = F0 47 7F 3B 64 00 03 00 01 01 F7 F0 47 7F 3B 64  | .G.;d.......G.;d
                        00 03 01 01 01 F7 F0 47 7F 3B 64 00 03 02 00 00  | .......G.;d.....
                        F7 F0 47 7F 3B 64 00 03 03 00 0A F7              | ..G.;d......

hw:1,0,1 --> MPC      = F0 47 7F 3B 41 00 13 00 00 00 00 00 00 00 00 00  | .G.;A...........
                        00 00 00 00 00 00 00 00 00 00 F7                 | ...........

hw:1,0,1 --> MPC      = F0 7E 00 06 02 47 3B 00 19 00 01 01 01 7F 00 00  | .~...G;.........
                        00 00 41 31 XX XX XX XX XX XX XX XX XX XX XX XX  | ..A1XXXXXXXXXXXX
                        XX 00 F7                                         | X..

MPC      --> hw:1,0,0 = F0 47 7F 3B 65 00 04 00 00 00 00 F7 F0 47 7F 3B  | .G.;e........G.;
                        65 00 04 01 00 00 00 F7 F0 47 7F 3B 65 00 04 02  | e........G.;e...
                        00 00 00 F7 F0 47 7F 3B 65 00 04 03 00 00 00 F7  | .....G.;e.......
                        F0 47 7F 3B 65 00 04 04 00 00 00 F7 F0 47 7F 3B  | .G.;e........G.;
                        65 00 04 05 00 00 00 F7 F0 47 7F 3B 65 00 04 06  | e........G.;e...
                        00 00 00 F7 F0 47 7F 3B 65 00 04 07 00 00 00 F7  | .....G.;e.......
                        F0 47 7F 3B 65 00 04 08 00 00 00 F7 F0 47 7F 3B  | .G.;e........G.;
                        65 00 04 09 00 00 00 F7 F0 47 7F 3B 65 00 04 0A  | e........G.;e...
                        00 00 00 F7 F0 47 7F 3B 65 00 04 0B 00 00 00 F7  | .....G.;e.......
                        F0 47 7F 3B 65 00 04 0C 00 00 00 F7 F0 47 7F 3B  | .G.;e........G.;
                        65 00 04 0D 00 00 00 F7 F0 47 7F 3B 65 00 04 0E  | e........G.;e...
                        00 00 00 F7 F0 47 7F 3B 65 00 04 0F 00 00 00 F7  | .....G.;e.......
                        F0 47 7F 3B 5A 00 20 00 00 03 04 00 00 05 05 00  | .G.;Z. .........
                        00 00 01 02 0A 03 0F 00 00 00 01 00 00 00 00 00  | ................
                        00 00 01 00 00 00 00 F7                          | ........

MPC      --> hw:1,0,1 = B0 02 02 B0 03 02 B0 05 02 B0 06 02 B0 08 02 B0  | ................
                        73 02 B0 74 02 B0 23 03 B0 24 01 B0 25 01 B0 26  | s..t..#..$..%..&
                        01 B0 27 02 B0 28 01 B0 2A 02 B0 2B 02 B0 2C 01  | ..'..(..*..+..,.
                        B0 2D 01 B0 2E 03 B0 2F 01 B0 30 01 B0 49 01 B0  | .-...../..0..I..
                        50 01 B0 51 03 B0 52 01 B0 53 01 B0 34 02 B0 43  | P..Q..R..S..4..C
                        02 B0 7A 01 B0 31 01 B0 35 03 B0 36 01 B0 37 01  | ..z..1..5..6..7.
                        B0 33 01 B0 70 02 B0 71 03 B0 00 01 B0 0B 01 B0  | .3..p..q........
                        09 01 B1 10 02 B0 10 59 B1 11 01 B0 11 00 B1 12  | .......Y........
                        01 B0 12 00 B1 13 02 B0 13 59 B1 14 01 B0 14 00  | .........Y......
                        B1 15 01 B0 15 00 B1 16 02 B0 16 00 B1 17 02 B0  | ................
                        17 00 B1 18 01 B0 18 00 B1 19 02 B0 19 00 B1 1A  | ................
                        02 B0 1A 3F B1 1B 03 B0 1B 3F B1 1C 01 B0 1C 0D  | ...?.....?......
                        B1 1D 02 B0 1D 00 B1 1E 01 B0 1E 00 B1 1F 01 B0  | ................
                        1F 7F B0 75 01 B0 76 01 B0 7B 02 B0 32 02 B0 29  | ...u..v..{..2..)
                        02 B0 7D 02 B0 7E 02 B0 7F 02 B0 3B 02 B0 3C 02  | ..}..~.....;..<.
                        B0 3D 02 B0 3E 02 B0 3F 03 B0 4A 02 B0 4B 04 B0  | .=..>..?..J..K..
                        4C 02 B0 4D 02                                   | L..M.

MPC      --> hw:1,0,0 = F0 47 00 3B 50 00 10 05 04 0A 0A 07 0B 00 08 01  | .G.;P...........
                        0C 0C 0C 00 03 0F 0E F7                          | ........

MPC      --> hw:1,0,1 = B0 14 7F B0 15 3F B0 17 7F                       | .....?...

hw:1,0,1 --> MPC      = F0 47 7F 3B 51 00 20 03 0C 02 0B 05 0D 04 0E 02  | .G.;Q. .........
                        03 0D 05 0B 09 06 0C 05 04 0A 0A 07 0B 00 08 01  | ................
                        0C 0C 0C 00 03 0F 0E F7                          | ........
````
At this point, the "tap" starts to blink.  This is done by sending a led full light/dim Control Change midi message to the tap button :  

````
MPC      --> hw:1,0,1 = B0 35 01                                         | .5.

MPC      --> hw:1,0,1 = B0 35 03                                         | .5.

MPC      --> hw:1,0,1 = B0 35 01                                         | .5.
````
And that's globally all you have to know.    
All buttons are mapped as note on/off when pressed/released.  
Check the figure at the top of that note.  

You can send midi message on the command line with the amidi command.  ex :  

This lights the REC, OVERDUB, STOP and PLAY buttons:
````
$ amidi -p hw:1,0,0 -S 'b0 49 01 b0 50 01 b0 51 03 b0 52 01'
````
Light some pads : 
````
amidi -p hw:1,0,0 -S 'b0 49 01 b0 50 01 b0 51 03 b0 52 01'
````

# On the hardware side

The MIDI is operated by a [STM32F401](https://www.st.com/en/microcontrollers-microprocessors/stm32f401.html), an ARM Cortex M4 based MCU, running probably at 84 MHz.  The STM32F401 has usually from 128 to 512 Kbytes of Flash,96 Kbytes of SRAM, and : 
* 3x USARTs running at up to 10.5 Mbit/s,
* 4x SPI running at up to 42 Mbit/s,
* 3x I²C,
* 1x SDIO,
* 1x USB 2.0 OTG full speed,
* 2x full duplex I²S up to up to 32-bit/192KHz,
* 12-bit ADC reaching 2.4 MSPS,
* 10 timers, 16- and 32-bit, running at up to 84 MHz

Firmware images for several MPCs can be found at `usr/share/Akai/SME0/Firmware/`, named "update.dfu".  Firmware images use the DFuse format 1.0, and are flashed in DFU mode.
````
0000:0000 | 44 66 75 53  65 01 35 41  03 00 01 54  61 72 67 65 | DfuSe.5A...Targe
0000:0010 | 74 00 01 00  00 00 49 6E  74 65 72 6E  61 6C 20 46 | t.....Internal F
0000:0020 | 6C 61 73 68  00 00 00 00  00 00 00 00  00 00 00    | lash........... 
````

