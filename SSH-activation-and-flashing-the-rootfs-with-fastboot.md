For those who want to try the "ssh" experience on their MPC LIVE/X, a link to an image of the rootfs modified to enable ssh based on version 2.4. You need to have the fastboot utility on your computer.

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

