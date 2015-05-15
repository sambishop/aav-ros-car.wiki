#Notes on OS installation, etc.

Linux kernel support for the BeagleBone Black has been a bit of a debacle.  Nearly all tutorials and documentation describe use of "capemgr", a kernel module that allows you to manipulate the device tree dynamically.  However, capemgr hasn't been available since version 3.8, and the current version is 3.14.  You have to downgrade the kernel version to 3.8.  (The "downgraded" version also allows you to shut the board off using the power button.)

I follow the instructions under "eMMC: BeagleBone Black" here: http://elinux.org/BeagleBoardUbuntu#eMMC:_BeagleBone_Black.  And then I do this:

    sudo apt-get install linux-image-3.8.13-bone67

Enabling UART1 is done like this:

    echo BB-UART1 > /sys/devices/bone_capemgr.*/slots

## Bring-up Notes
I have a new BBB, and these are my notes on what I've done.  A huge difference from what I've done before is that I'm sticking with Debian instead of switching to Ubuntu.  Debian is the default, supported OS for the BeagleBone Black, and compiling the core of ROS is trivial.

### Installation
* Installed 7-Zip on Windows 8.1 PC: http://www.7-zip.org/.
* Installed Win32 Disk Imager: http://sourceforge.net/projects/win32diskimager/.
* Downloaded latest "flasher" BBB image.
  * Page URL: http://elinux.org/Beagleboard:BeagleBoneBlack_Debian
  * Image description: BBB Rev C (4GB eMMC) 4GB eMMC Flasher
  * Image URL: https://rcn-ee.com/rootfs/bb.org/release/2015-03-01/lxde-4gb/BBB-eMMC-flasher-debian-7.8-lxde-4gb-armhf-2015-03-01-4gb.img.xz
* Wrote image to Class 10 16GB MicroSD card.

### Wifi Configuration
* `sudo apt-get update`
* `sudo apt-get upgrade`
* Edited `/boot/uEnv.txt`.  Uncommented the line that disables the HDMI port.  This reduces interference with the Wifi adapter I plug into the USB port.
* Edited `/etc/network/interfaces`.  Uncommented the lines configuring `wlan0`.
* `cd /opt/scripts/tools/`
* `sudo ./update_kernel.sh`
* `ntpdate -b -s -u pool.ntp.org`
* `git clone https://github.com/adafruit/wifi-reset.git`
* `cd wifi-reset/`
* `chmod +x install.sh`
* `sudo ./install.sh`