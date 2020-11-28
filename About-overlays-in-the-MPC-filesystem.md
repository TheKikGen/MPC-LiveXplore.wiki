
        __ __| |           |  /_) |     ___|             |           |
           |   __ \   _ \  ' /  | |  / |      _ \ __ \   |      _` | __ \   __|
           |   | | |  __/  . \  |   <  |   |  __/ |   |  |     (   | |   |\__ \
          _|  _| |_|\___| _|\_\_|_|\_\\____|\___|_|  _| _____|\__,_|_.__/ ____/



in Linux filesystem, an overlay filesystem combines two directories :
- an ‘upper’ filesystem 
- a ‘lower’ filesystem. 

When a name exists in both, the object in the ‘upper’ filesystem is visible while the object in the ‘lower’ 
is either hidden or, in the case of directories, merged with the ‘upper’ object.

Then whenever a lookup is requested in such a merged directory, the lookup is performed in each actual directory and 
the combined result is cached in the dentry belonging to the overlay filesystem.
 
If both actual lookups find directories, both are stored and a merged directory is created, otherwise only one is stored: 
the upper if it exists, else the lower.

still with me ?

The Akai update process write an entirely new rootfs partition to the internal ssd. Overlaying with the sdcard avoidd the user lost all system settings, like WIFI configuration, bluetooth peripheral, and for sure, ssh if exists!


/etc is mounted rw as :
lowerdir=/etc
upperdir=/media/az01-internal/system/etc/overlay
workdir=/media/az01-internal/system/etc/.work (a hidden directory)

/var is mounted rw, as 
lowerdir=/var
upperdir=/media/az01-internal/system/var/overlay,
workdir=/media/az01-internal/system/var/.work

both upper and lower objects are directories so a merged directory /etc and /var are formed.

The “workdir” is an empty directory on the same filesystem as upperdir caching the dentry belonging to the overlay filesystem.

so for example, your wifi configuration will not be lost when updating with a new firmware while allowing modifications o other configurations.
