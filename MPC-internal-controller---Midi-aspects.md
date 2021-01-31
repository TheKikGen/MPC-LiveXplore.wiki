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
At this point, the "tap" starts to blink.  This is done by sending an led full light/dim Control Change midi message to the tap button :  

````
MPC      --> hw:1,0,1 = B0 35 01                                         | .5.

MPC      --> hw:1,0,1 = B0 35 03                                         | .5.

MPC      --> hw:1,0,1 = B0 35 01                                         | .5.
````
And that's globally all you have to know.    
All buttons are mapped as note on/off when pressed/released.  
Check the figure at the top of that note.  




















Sent at the start of MPC application :
F0 7E 00 06 01 F7
Controller answer :
15 bytes Serial number                              X  X  X  X  X  X  X  X  X  X  X  X  X  X  X
F0 7E 00 06 02 47 3B 00 19 00 01 01 01 7F 00 00 00 00 XX XX XX XX XX XX XX XX XX XX XX XX XX XX XX 00 F7

MIDI Initialisation (extract)

HOST asks controller identification on cable 0
-Host to Cable 0 => f0 7e 00 06 01 f7

 CTL sends id and serial (3B = MPC LIVE) to cable 0 and cable 1 
0040   04 f0 7e 00 04 06 02 47 04 3b 00 19 04 00 01 01
0050   04 01 7f 00 04 00 00 00 04 XX XX XX 04 XX XX XX
0060   04 XX XX XX 04 XX XX XX 04 XX XX XX 06 00 f7 00

0070   14 f0 7e 00 14 06 02 47 14 3b 00 19 14 00 01 01
0040   14 01 7f 00 14 00 00 00 14 XX XX XX 14 XX XX XX
0050   14 XX XX XX 14 XX XX XX 14 XX XX XX 16 00 f7 00

Cable 0 => f0 7e 00 06 02 47 3b 00 19 00 01 01 01 7f 00 00 00 00 (15 bytes SERIAL) 00 f7
Cable 1 => f0 7e 00 06 02 47 3b 00 19 00 01 01 01 7f 00 00 00 00 (15 bytes SERIAL) 00 f7

HOST
0040   04 f0 47 7f 04 3b 62 00 07 01 65 f7 04 f0 47 7f
Cable 0 => f0 47 7f 3b 62 00 01 65 f7 
0050   04 3b 64 00 04 03 00 01 06 01 f7 00 04 f0 47 7f
Cable 0 => f0 47 7f 3b 64 00 03 00 01 01 f7
0060   04 3b 64 00 04 03 01 01 06 01 f7 00 04 f0 47 7f
Cable 0 => f0 47 7f 3b 64 00 03 01 01 01 f7
0070   04 3b 64 00 04 03 02 00 06 00 f7 00 04 f0 47 7f
Cable 0 => f0 47 7f 3b 64 00 03 02 00 00 f7
0040   04 3b 64 00 04 03 03 00 06 00 f7 00 04 f0 47 7f
Cable 0 => f0 47 7f 3b 64 00 03 03 00 00 f7
0050   04 3b 63 00 04 03 00 00 06 00 f7 00 04 f0 47 7f
Cable 0 => f0 47 7f 3b 63 00 03 00 00 00 f7
0060   04 3b 63 00 04 03 01 00 06 00 f7 00 04 f0 47 7f
Cable 0 => f0 47 7f 3b 63 00 03 01 00 00 f7
0070   04 3b 41 00 06 00 f7 00 04 f0 7e 00 07 06 01 f7
Cable 0 => f0 47 7f 3b 41 00 00 f7
Cable 0 => f0 7e 00 07 06 01 f7

CTL
0040   14 f0 47 7f 14 3b 64 00 14 03 00 01 16 01 f7 00
0050   14 f0 47 7f 14 3b 64 00 14 03 01 01 16 01 f7 00
0060   14 f0 47 7f 14 3b 64 00 14 03 02 00 16 00 f7 00
0070   14 f0 47 7f 14 3b 64 00 14 03 03 00 16 0a f7 00

0040   14 f0 47 7f 14 3b 41 00 14 13 00 04 14 00 00 00
0050   14 14 00 00 14 00 00 00 14 00 00 00 14 00 00 00
0060   17 00 00 f7 04 f0 7e 00 04 06 02 47 04 3b 00 19
0070   04 00 01 01 04 01 7f 00 04 00 00 00 04 41 31 31

0040   04 37 30 32 04 32 30 36 04 31 30 33 04 36 37 37
0050   06 00 f7 00 14 f0 7e 00 14 06 02 47 14 3b 00 19
0060   14 00 01 01 14 01 7f 00 14 00 00 00 14 41 31 31
0070   14 37 30 32 14 32 30 36 14 31 30 33 14 36 37 37

0040   16 00 f7 00

HOST

0040   1b b0 02 02 1b b0 03 02 1b b0 05 02 1b b0 06 02
0050   1b b0 08 02 1b b0 73 02 1b b0 74 02 1b b0 23 03
0060   1b b0 24 01 1b b0 25 01 1b b0 26 01 1b b0 27 01
0070   1b b0 28 01 1b b0 2a 02 1b b0 2b 02 1b b0 2c 01
Cable 1 => 
b0 02 02 
b0 03 02 
b0 05 02 
b0 06 02 
b0 08 02 
b0 73 02 
b0 74 02 
b0 23 03 
b0 24 01 
b0 25 01 
b0 26 01 
b0 27 01 
b0 28 01 
b0 2a 02 
b0 2b 02 
b0 2c 01

0040   04 f0 47 7f 04 3b 65 00 04 04 00 00 07 00 00 f7
0050   04 f0 47 7f 04 3b 65 00 04 04 01 00 07 00 00 f7
0060   04 f0 47 7f 04 3b 65 00 04 04 02 00 07 00 00 f7
0070   04 f0 47 7f 04 3b 65 00 04 04 03 00 07 00 00 f7


f0 47 7f 3b 65 00 04 00 00 00 00 f7
f0 47 7f 3b 65 00 04 01 00 00 00 f7
f0 47 7f 3b 65 00 04 02 00 00 00 f7
f0 47 7f 3b 65 00 04 03 00 00 00 f7



0040   1b b0 2d 01 1b b0 2e 01 1b b0 2f 01 1b b0 30 03
0050   1b b0 49 01 1b b0 50 01 1b b0 51 03 1b b0 52 01
0060   1b b0 53 01 1b b0 34 02 1b b0 43 02 1b b0 7a 01
0070   1b b0 31 01 1b b0 35 02 1b b0 36 01 1b b0 37 01

0040   04 f0 47 7f 04 3b 65 00 04 04 04 00 07 00 00 f7
0050   04 f0 47 7f 04 3b 65 00 04 04 05 00 07 00 00 f7
0060   04 f0 47 7f 04 3b 65 00 04 04 06 00 07 00 00 f7
0070   04 f0 47 7f 04 3b 65 00 04 04 07 00 07 00 00 f7

0040   1b b0 33 01 1b b0 70 02 1b b0 71 01 1b b0 00 03
0050   1b b0 5d 03 1b b0 0b 01 1b b0 09 01 1b b1 10 02
0060   1b b0 10 00 1b b1 11 01 1b b0 11 00 1b b1 12 01
0070   1b b0 12 54 1b b1 13 02 1b b0 13 59 1b b1 14 01

0040   04 f0 47 7f 04 3b 65 00 04 04 08 00 07 00 00 f7
0050   04 f0 47 7f 04 3b 65 00 04 04 09 00 07 00 00 f7
0060   04 f0 47 7f 04 3b 65 00 04 04 0a 00 07 00 00 f7
0070   04 f0 47 7f 04 3b 65 00 04 04 0b 00 07 00 00 f7

0040   1b b0 14 00 1b b1 15 02 1b b0 15 00 1b b1 16 03
0050   1b b0 16 3f 1b b1 17 02 1b b0 17 00 1b b1 18 01
0060   1b b0 18 00 1b b1 19 02 1b b0 19 00 1b b1 1a 02
0070   1b b0 1a 3f 1b b1 1b 03 1b b0 1b 3f 1b b1 1c 01

0040   04 f0 47 7f 04 3b 65 00 04 04 0c 00 07 00 00 f7
0050   04 f0 47 7f 04 3b 65 00 04 04 0d 00 07 00 00 f7
0060   04 f0 47 7f 04 3b 65 00 04 04 0e 00 07 00 00 f7
0070   04 f0 47 7f 04 3b 65 00 04 04 0f 00 07 00 00 f7

0040   1b b0 1c 0d 1b b1 1d 02 1b b0 1d 00 1b b1 1e 01
0050   1b b0 1e 00 1b b1 1f 01 1b b0 1f 7f 1b b0 75 01
0060   1b b0 76 01 1b b0 7b 02 1b b0 32 02 1b b0 29 02
0070   1b b0 7d 02 1b b0 7e 02 1b b0 7f 02 1b b0 3b 02

0040   04 f0 47 7f 04 3b 5a 00 04 20 00 00 04 03 04 00
0050   04 00 05 05 04 00 00 00 04 01 02 0a 04 03 0f 00
0060   04 00 00 01 04 00 00 00 04 00 00 00 04 00 01 00
0070   04 00 00 00 05 f7 00 00 1b b0 3c 02 1b b0 3d 02

0040   04 f0 47 7f 04 3b 65 00 04 04 00 00 07 00 00 f7
0050   04 f0 47 7f 04 3b 65 00 04 04 01 00 07 00 00 f7
0060   04 f0 47 7f 04 3b 65 00 04 04 02 00 07 00 00 f7
0070   04 f0 47 7f 04 3b 65 00 04 04 03 00 07 00 00 f7

0040   1b b0 3e 02 1b b0 3f 03 1b b0 4a 02 1b b0 4b 02
0050   1b b0 4c 02 1b b0 4d 02 1b b0 4b 04 1b b0 13 55
0060   1b b0 7b 01 1b b0 34 03 1b b0 1f 3f 1b b0 1f 7f
0070   1b b0 71 03 1b b0 10 59 1b b0 34 02 1b b0 2e 03

0040   04 f0 47 7f 04 3b 65 00 04 04 04 00 07 00 00 f7
0050   04 f0 47 7f 04 3b 65 00 04 04 05 00 07 00 00 f7
0060   04 f0 47 7f 04 3b 65 00 04 04 06 00 07 00 00 f7
0070   04 f0 47 7f 04 3b 65 00 04 04 07 00 07 00 00 f7
9382	18.694886	host	2.5.1	USB	128	URB_BULK out


from : mungwell

The penny has dropped, looking through the log again and reading this reversing of the Akai Fire:
https://blog.segger.com/decoding-the-akai-fire-part-2/

I realized that that its the CC commands for lighting the button LEDS. Yeah!!

This lights the REC, OVERDUB, STOP and PLAY buttons:
$ amidi -p hw:1,0,0 -S 'b0 49 01 b0 50 01 b0 51 03 b0 52 01'

From the above link, we might find that the Pad LEDs are done via SysEx....

amidi -p hw:1,0,0 -S 'b0 49 01 b0 50 01 b0 51 03 b0 52 01'

