When the MPC binay detects an "autorun.json", it will launch the script configured in the "script" tag with a sh system command.
![image](https://github.com/user-attachments/assets/f5efeee8-e989-4b4c-bde5-2fca6d8db7c1)

autorun.json
````
{
  "value0": {
    "files": [], 
    "scripts": [
      {
        "askQuestion": true, 
        "path": "install-content.sh", 
        "message": "Install content? This will only install on an MPC One.", 
        "noButtonText": "no", 
        "yesButtonText": "yes"
      }
    ]
  }
}
````
An  "autorun.check" file is here for script integrity. If you modify the script, it will not run because of that check. 
````
da90f08f7d7820f0ad4797e132de9eeec78af1404fe2eac36a121a7ebe4304da
````
It looks like a SHA256 key.

The corresponding shell script is the following : 
````
#!/bin/sh

set -eux

if [ ! -x /usr/bin/MPC ]
then
    echo "Looks like this is not an MPC - exiting"
    exit 1
fi

ACVA_VIDPID="09e8:0046"

if [ "`lsusb | grep $ACVA_VIDPID | cut -d ' ' -f 6`" != "$ACVA_VIDPID" ]
then
    echo "Looks like this is not an MPC One - exiting"
    exit 1
fi

systemctl stop inmusic-mpc

function startmpc {
    systemctl start inmusic-mpc
}
trap startmpc EXIT

AUTORUN_DIR=`dirname "$0"`
CONTENT_DIR=/media/acvs-content/Expansions

rm -rf $CONTENT_DIR/*

gunzip --stdout "$AUTORUN_DIR/content/acva-content.tar.gz" | tar -xvf - -C $CONTENT_DIR
````

When we compute the SHA256 key of that sh script file, we get : 
````
d5f9f6a6e6e9e8f7d7820f0ad4797e132de9eeec78af1404fe2eac36a121a7ebe
````
A part of the 2 keys is common :
````
Check file
<da90f08f7>
<d7820f0ad4797e132de9eeec78af1404fe2eac36a121a7ebe>
=> This is a part of the SHA256 computed above without the header d5f9f6a6e6e9e8f7
<4304da>
````




