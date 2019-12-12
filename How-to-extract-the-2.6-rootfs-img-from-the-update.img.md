I will focus on the Windows platform here but the principle stays the same for MacOs.

Beyond the hack aspect, this method can be used to restore a bricked MPC Live/X manually.

To do this, you need : 

* The MPCxxUpdaterWin.exe file from Akai.
* 7Zip 
* An hex editor. I recommend HxD.

## Extract the Update.img

<img border="0" width="" src="https://github.com/TheKikGen/MPC-LiveXplore/blob/master/pic/updateimg-7zip1.JPG?raw=true"  />

Extract the update.img file from the MPCxxUpdaterWin.exe with 7zip, and rename it to "Update-2.6.ori.img".

## Extract the rootfs volume from the specific Akai Update.img

<img border="0" width="" src="https://github.com/TheKikGen/MPC-LiveXplore/blob/master/pic/updateimg-7zip2.JPG?raw=true"  />


Since the version 2.6, the rootfs image is compressed with the XZ algorithm.  Open the Update-2.6.ori.img with your Hex editor and search for the XZ header "FD 37 7A 58 5A", then remove all bytes before that header.

Search again for the footer magic bytes "59 5A", and remove all bytes after the footer to the end of the file. Save the file as "Update-2.6-rootfs.xz".

<img border="0" width="" src="https://github.com/TheKikGen/MPC-LiveXplore/blob/master/pic/updateimg-7zip4.JPG?raw=true"  />

<img border="0" width="" src="https://github.com/TheKikGen/MPC-LiveXplore/blob/master/pic/updateimg-7zip3.JPG?raw=true"  />

## Uncompress the XZ file with 7ZIP

Open the Update-2.6-rootfs.xz and extract it to a subdirectory.

<img border="0" width="" src="https://github.com/TheKikGen/MPC-LiveXplore/blob/master/pic/updateimg-7zip5.JPG?raw=true"  />



