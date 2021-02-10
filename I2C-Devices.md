``````

# ls /sys/bus/i2c/devices
0-0040  0-0041  0-0051  0-005a  1-002d  3-000b  4-0041  i2c-0   i2c-1   i2c-3   i2c-4   i2c-5
# ls /sys/bus/i2c/devices/0-0041
driver     modalias   name       of_node    power      regulator  subsystem  uevent
# ls /sys/bus/i2c/devices/0-0041/name
/sys/bus/i2c/devices/0-0041/name
# cat /sys/bus/i2c/devices/0-0041/name
syr828
# cat /sys/bus/i2c/devices/0-0040/name
syr827
# cat /sys/bus/i2c/devices/0-0051/name
hym8563
# cat /sys/bus/i2c/devices/0-005a/name
act8846
# cat /sys/bus/i2c/devices/0-002d/name
cat: can't open '/sys/bus/i2c/devices/0-002d/name': No such file or directory
# cat /sys/bus/i2c/devices/1-002d/name
usb5537b
# cat /sys/bus/i2c/devices/3-000b/name
bq40z50
# cat /sys/bus/i2c/devices/4-0041/name
ili2116
# 
``````
