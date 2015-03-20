#summary Notes on OS installation, etc.

Linux kernel support for the BeagleBone Black has been a bit of a debacle.  Nearly all tutorials and documentation describe use of "capemgr", a kernel module that allows you to manipulate the device tree dynamically.  However, capemgr hasn't been available since version 3.8, and the current version is 3.14.  You have to downgrade the kernel version to 3.8.  (The "downgraded" version also allows you to shut the board off using the power button.)

I follow the instructions under "eMMC: BeagleBone Black" here: http://elinux.org/BeagleBoardUbuntu#eMMC:_BeagleBone_Black.  And then I do this:

    sudo apt-get install linux-image-3.8.13-bone67

Enabling UART1 is done like this:

    echo BB-UART1 > /sys/devices/bone_capemgr.*/slots