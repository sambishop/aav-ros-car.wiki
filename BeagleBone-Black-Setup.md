# Notes on OS installation, etc.

Linux kernel support for the BeagleBone Black has been the most challenging part of this project.  Nearly all tutorials and documentation describe use of "capemgr", a kernel module that allows you to easily manipulate the device tree at run-time.  However, capemgr hasn't been available since version 3.8.

### OS Installation
Installed Ubuntu 14.04.03 (Trusty Tahr).
* Changed password of `ubuntu` user
* Connect to the internet via Ethernet
* `sudo apt-get update; sudo apt-get upgrade`
* `sudo apt-get install linux-image-3.8.13-bone79 linux-firmware-image-3.8.13-bone79`
* `sudo apt-get install vim`
* Created a `.vimrc` file, starting with [this template](http://vim.wikia.com/wiki/Example_vimrc).
* Added `set background=dark`
* Set tab-stops and shift-widths to 2 instead of 4.

### Shell Customization
* Edited my .bashrc:
    * Removed the username and hostname from the shell prompt.
    * Set the `VISUAL` environment variable to `vim`.

### Install ROS Indigo
Original notes can be found [here](http://wiki.ros.org/indigo/Installation/UbuntuARM).
* `sudo update-locale LANG=C LANGUAGE=C LC_ALL=C LC_MESSAGES=POSIX`
* `sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu trusty main" > /etc/apt/sources.list.d/ros-latest.list'`
* `wget https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -O - | sudo apt-key add -`
* `sudo apt-get update`
* `sudo apt-get install ros-indigo-ros-base ros-indigo-ackermann-msgs ros-indigo-tf2`

### Wifi Configuration
* Edited `/etc/network/interfaces`.  Uncommented the lines configuring `wlan0`.  Set the SSID and password.

### GPS Configuration
* `sudo apt-get install gpsd`

### I/O Configuration
* `sudo apt-get install device-tree-compiler`
* `git clone https://github.com/cdsteinkuehler/beaglebone-universal-io.git
cd beaglebone-universal-io/`
* `sudo make install`

### Remove/Disable Unnecessary Services
* `sudo apt-get remove apache2 apache2-bin apache2-data`
* `echo manual | sudo tee /etc/init/avahi-daemon.override`
* `sudo apt-get remove avahi-daemon`
* `sudo apt-get remove dnsmasq`

### Setup and Install ROS Packages
* Add `source /opt/ros/indigo/setup.bash` to .bashrc
* `git clone https://github.com/sambishop/aav-ros-car.git`
* `cd aav-ros-car/car_ws`
* `sudo apt-get install g++ libgsl0-dev`
