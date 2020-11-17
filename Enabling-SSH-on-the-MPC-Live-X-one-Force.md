For those who want to try the "ssh" experience on their MPC LIVE/X/one/Force, you can download modified Akai 2.8 img here.

This firmware image has the full Akai format, so it can be flashed with standard AKAI's update tools.   Download, unzip;  connect your MPC in update mode as usual and launch the FirmwareUpdater app.  There is little risk to make this update, since only the SSH configuration file and the MPC startup script have been modified. However, I decline any responsibility in case of problems with your hardware.  You perform this operation at your own risk!

To enable SSH, the network must be active. You must therefore connect your MPC to WIFI or a wired network. Once connected, locate the IP address of your MPC on the network, then use an SSH command to connect remotely to the MPC Linux OS. e.g. "$ ssh root@<MPC IP addr>" on a command line.  

Accept the usual SSH security warnings by answering "yes" to add permanently your MPC IP to the list of known hosts. No password is required.  The "root" account is obviously root, so be careful what you do...

_LIVE/X/ONE_

https://drive.google.com/drive/folders/1ZZVQT1f-D156KYx1DKEsKCp6KV2snpqq?usp=sharing

_FORCE_

https://drive.google.com/drive/folders/1Pdj-liZmR5Pa0Qy9Dcj_nF7q-TXS1D4Y?usp=sharing

_USB Update : Single MPC image 2.8.1_

A rapid patch of the 2.8.1 firmware to get a root SSH access to your MPC Live/X/One.  Nothing else was changed. Copy to the root of an USB key to proceed as mentioned in the Akai MPC update procedure.
 
https://drive.google.com/file/d/1bEnjQCoJf7HNhCkk6VvpFhRQe59lmg-H/view?usp=sharing&fbclid=IwAR2MuHVgsh0XRDBTbxPIxsgFjTfblIYZr1I5YiJ6pe-r1byYUYPed5V1phI

***
Below is the previous manual procedure to do it with the 2.4 version of MPC Live.

You need to have the fastboot utility on your computer.
https://drive.google.com/open?id=1DYlFwQ5ElKaLnuQgDGbEXt7IDc6OHOen

It's not a big risk, because you can reflash the official Akai image at any time, but I decline any responsibility if you screw up....I've already done it at least 10 times on my own MPC Live.

1. Upload and decompress the image into a folder, then open a command line in root/administrator mode on the same folder.

2. Connect the USB cable from the MPC to your PC. Re-boot the MPC in update mode ( "Preferences" menu, Shift key, then "Update" button at the bottom), as for a normal Akai update.

3. Check that the MPC Live is in "fastboot" mode, by entering the command :

          $ sudo fastboot devices
          Answer is >>A1XXXXXXXXXXXXX	fastboot
You should see your serial number appear.

4. to flash the file system of your MPC, and reboot, enter the following commands:

          $ sudo fastboot oem inmusic-unlock-magic-7de5fbc22b8c524e
          >>...
          >>OKAY [  0.000s]
          >>finished. to

then flash the decompressed image (possibly change the name of the img file):

          $ sudo fastboot flash rootfs MPC2.4.0-rootfs-tkgl-v1.img
          >>target reported max download size of 1879048192 bytes
          >>erasing 'rootfs'...
          >>OKAY [  3.631s]
          >>sending 'rootfs' (409601 KB)...
          >>OKAY [ 30.779s]
          >>writing 'rootfs'...
          >>OKAY [ 33.336s]
          >>finished. total time: 67.745s

Reboot the MPC Live with the command :

          $ sudo fastboot reboot

There you go. If all goes well, you will enable WIFI in the preferences, and you get the IP address of your MPC on your network. Then you enter the command:

          $ ssh root@<MPC ip addr>

Accept the warning, and you should normally get the Linux prompt.

          # ls -l /


The hack is permanent (until you update again).

The minimal /etc/ssh/sshd_config configuration file is :

          PermitRootLogin yes
          AuthorizedKeysFile	.ssh/authorized_keys
          PasswordAuthentication yes
          PermitEmptyPasswords yes
          ChallengeResponseAuthentication no
          UsePAM yes
          Subsystem	sftp	/usr/libexec/sftp-server

