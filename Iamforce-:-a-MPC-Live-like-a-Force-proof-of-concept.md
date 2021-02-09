# IAMForce

This Proof of Concept shows how an AKAI MPC Live and a hacked Midiplus Smartpad can be mutated to simulate a Force controller.  
Even if this project was technically challenging, believe me, the original Akai Force product offers much more comfort for almost the same price...one less tinkering  !! The Akai Force is a great music creation instrument and brings a very cool user experience.

You will find the source of the c LD_PRELOAD library here : https://github.com/TheKikGen/MPC-LiveXplore/blob/master/src/preload_libs/tkgl_iamforcectrl.c

3 things had to be done to reach this goal: 

1. hook up to Alsa APIs to reconfigure the Public and Private ports no accessible from external application
1. change hardware ids on the fly in sysex and in the system it-self
1. write a specific [Kikpad](https://github.com/TheKikGen/kikpad) firmware  for the Smartpad to interpret MPC sysex, and manage colors 

## Hooking to Alsa APIs

MPC internal midi ports are opened as rawmidi, inducing an exclusive access to these ports. First,  3 virtuals "rawmidi" ports were created, 
then the snd_rawmidi_open Alsa function was "hooked" with a specific one, waiting for the right port name and simply gave it our virtual port when matching.  

Once the virtual ports were opened instead of their physical equivalent, it was necessary to reconnect them via Alsa sequencer to the real physical ports so that the midi messages circulate.  This was done with a function that does roughly the same thing as the Alsa command line utility 'aconnect'. 
 
Hopefully, creating a rawmidi virtual port uses the Alsa sequencer, and consequently, the port is not open in exclusive mode. So it is possible to connect a second midi device to it : the Kikpad.

## Change hardware Ids in the fly

Hardware type is checked 2 times by the MPC : in the /sys/firmware/devicetree/base/inmusic,product-code, and with an identity request sysex message.  If you change only one of these 2 identification mecanisms,  either the application will switch to classic "MPC" mode, or you won't be able to use the pads, because the application "knows" that you are not using the right controller.

This was done again by hooking snd_rawmidi_write and snd_rawmidi_read, as a "man in the middle" to transform on the fly the sysex header from Force to MPC, and vice versa, so the flow is coherent in the 2 directions.  Then, the system "open64" and "read" functions were hooked to listen for an access to the "inmusic,product-code", and and when the time comes, the product code of the Force was forced as the read function return, instead of the MPC live one.
