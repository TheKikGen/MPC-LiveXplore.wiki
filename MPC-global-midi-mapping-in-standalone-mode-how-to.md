
        __ __| |           |  /_) |     ___|             |           |
           |   __ \   _ \  ' /  | |  / |      _ \ __ \   |      _` | __ \   __|
           |   | | |  __/  . \  |   <  |   |  __/ |   |  |     (   | |   |\__ \
          _|  _| |_|\___| _|\_\_|_|\_\\____|\___|_|  _| _____|\__,_|_.__/ ____/

## Editing MPC global midi mapping in standalone mode how to.  

I recently investigated more deeply around the "Global midi learn" to propose a less specific midi control than I did with the anyctrl.so LD_PRELOAD library.  At the beginning, I was very frustrated, because you can't "learn" global parameters or set a template file in the MPC standalone app as you can do with the MPC PC application.  

But if you define yourself the global mapping in the MPC application or even with the free MPC Beats application (CTRL + SHIFT + L), you can export this mapping to a "xmm" file.  You can eventually use one of the factory predefined templates provided for several midi controller manufacturers.

![](https://scontent-cdg2-1.xx.fbcdn.net/v/t1.0-9/139833095_1137765223319562_6624153262342064811_n.jpg?_nc_cat=107&ccb=3&_nc_sid=825194&_nc_ohc=rzKGdG3QT_4AX_oQ9xC&_nc_ht=scontent-cdg2-1.xx&oh=7aedc96b48baffeb97d9346cb640b089&oe=604A0AE2)

Once you have a custom mapping file, copy it on your MPC internal sd-card at : 
 
`/media/az01-internal-sd/MPC Documents/Midi Learn/ `

If you reuse a template, all theses templates are already stored at : 

` /usr/share/Akai/SME0/Midi Learn`

To activate the global midi mapping mode, you must edit the standalone MPC.settings file at : 
 
`/media/az01-internal/Settings/MPC/MPC.settings  `

and add/replace  the following lines (search for "AbletonControlMode.Workspace" and insert/replace lines before) :  

``` 
 <VALUE name="MidiLearnEnabled" val="1"/>
 <VALUE name="MidiLearnPreviousMapping" val="(your xmm full path file name)"/>
``` 

E.g. : for my Kikpad controller :

``` 
  <VALUE name="MidiLearnEnabled" val="1"/>
  <VALUE name="MidiLearnPreviousMapping" val="/media/az01-internal-sd/MPC Documents/Midi Learn/KIKPAD.xmm"/>
``` 

e.g. for a Launchpad Mk2 : 

``` 
  <VALUE name="MidiLearnEnabled" val="1"/>
  <VALUE name="MidiLearnPreviousMapping" val="/usr/share/Akai/SME0/Midi Learn/Novation Launchpad Mk2.xmm"/>
``` 

Finally, you need to reboot you MPC.  

Important : you must highlight the "Control" box for your controller in the midi settings.  

You can define absolutely all MPC functions and buttons (PLAY, PLAY START, Pads, 16 QLInks, etc...) in that global mapping mode.

This doesn't work for the Force as no "control" mode exists.


NB : you need to [unlock the SSH access](https://github.com/TheKikGen/MPC-LiveXplore/wiki/Enabling-SSH-on-the-MPC-Live-X-one-Force) on your MPC to activate this undocumented feature.