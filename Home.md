
####Architecture

![](http://canbus.pl/stuff/ux2can.png)

####How to build

Prerequisites:

- Installed libftd2xx driver.

- Installed libusb2can driver.

#####kernel driver
* `cd kernel; make`

#####user space deamon (ux2cand)
* `cd userspace; make`

Tested on Ubuntu 10.04 as host system.

####How to setup

Assuming can core, can dev & can raw modules are already avialable.

To load minimal necessary modules use helper script:
* `chmod 755 run_ux2can.sh`
* `./run_ux2can.sh`

which does the following:
* `sudo insmod net/can/can.ko`
* `sudo insmod drivers/net/can/can-dev.ko`
* `sudo insmod net/can/can-raw.ko`
* `sudo insmod drivers/net/can/ux2can.ko` - "This is our driver"
* `sudo ux2cand 1 1000` - runs the deamon for first device at 1000kbps (see usage)

And finally brings up can0 interface:
* `sudo ifconfig can0 up`

Type "ifconfig" to check whether everything is ok:
* `can0`
* `Link encap:UNSPEC HWaddr 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00`
*  `UP RUNNING NOARP MTU:16 Metric:1`
*  `RX packets:0 errors:0 dropped:0 overruns:0 frame:0`
*  `TX packets:0 errors:0 dropped:0 overruns:0 carrier:0`
*  `collisions:0 txqueuelen:10`
*  `RX bytes:0 (0.0 B) TX bytes:0 (0.0 B`

NOTE: Device number is hardcored at the moment in the driver's code which creates sysfs entry like: 
* `"/sys/devices/platform/ux2cand.1/"`

Under this directory three pipes can be found:
* fifo -> for data transmission in both directions
* status -> for updating kernel space CAN status
* conf - for updating kernel space CAN configuration



