# Notes on OS installation, etc.

Linux kernel support for the BeagleBone Black has been the most challenging part of this project.  Nearly all tutorials and documentation describe use of "capemgr", a kernel module that allows you to easily manipulate the device tree at run-time.  However, capemgr hasn't been available since version 3.8.

### OS Installation
Installed Ubuntu 14.04.03 (Trusty Tahr).
* Changed password of `ubuntu` user
* Connect to the internet via Ethernet
* `sudo apt-get update; sudo apt-get upgrade`
* `sudo apt-get install vim`
* Created a `.vimrc` file, starting with [this template](http://vim.wikia.com/wiki/Example_vimrc).
* Added `set background=dark`
* Set tab-stops and shift-widths to 2, instead of 4.

### Shell Customization
* Edited my .bashrc:
    * Removed the username and hostname from the shell prompt.
    * Set the `VISUAL` environment variable to `vim`.

### Install ROS Jade
Original notes can be found [here](http://wiki.ros.org/jade/Installation/UbuntuARM).
* `sudo update-locale LANG=C LANGUAGE=C LC_ALL=C LC_MESSAGES=POSIX`
* `sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu trusty main" > /etc/apt/sources.list.d/ros-latest.list'`
* `wget https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -O - | sudo apt-key add -`
* `sudo apt-get update`
* `sudo apt-get install ros-jade-ros-base ros-jade-ackermann-msgs`

### Wifi Configuration
* Edited `/etc/network/interfaces`.  Uncommented the lines configuring `wlan0`.  Set the SSID and password.

### I/O Configuration
* `cd /opt/source/beaglebone-universal-io`
* `sudo git pull origin master`
* `sudo make install`

### GPS Configuration
* `sudo apt-get install gpsd`

`sudo apt-get install device-tree-compiler`


# Notes on OS installation, etc.

Linux kernel support for the BeagleBone Black has been the most challenging part of this project.  Nearly all tutorials and documentation describe use of "capemgr", a kernel module that allows you to manipulate the device tree dynamically.  However, capemgr hasn't been available since version 3.8.  My approach now is to stick with a Linux install that uses a version 3.8 kernel, though there isn't an ARM version of Ubuntu supported by the ROS community that uses a 3.8 kernel.

## Bring-up Notes
I have a new BBB, and these are my notes on what I've done.  A huge difference from what I've done before is that I'm sticking with Debian instead of switching to Ubuntu.  Debian is the default, supported OS for the BeagleBone Black, and compiling the core of ROS is documented and supported.

### Installation
* Installed 7-Zip on Windows 8.1 PC: http://www.7-zip.org/.
* Installed Win32 Disk Imager: http://sourceforge.net/projects/win32diskimager/.
* Downloaded latest "flasher" BBB image.
  * Page URL: http://elinux.org/Beagleboard:BeagleBoneBlack_Debian
  * Image description: BBB Rev C (4GB eMMC) 4GB eMMC Flasher
  * Image URL: https://rcn-ee.com/rootfs/bb.org/release/2015-03-01/lxde-4gb/BBB-eMMC-flasher-debian-7.8-lxde-4gb-armhf-2015-03-01-4gb.img.xz
* Wrote image to Class 10 16GB MicroSD card.
* Powered down BBB.  Inserted SD card.  Held down "User Boot" button (the button nearest the SD card slot) and connected the USB cable used to power the BBB.  Held the button down until the "Knight Rider" pattern started on the blue LEDs above the USB connector.  The BBB shut itself down when the reprogramming was finished.

### Shell Customization
* Edited my .bashrc: (root and non-root users)
    * Enabled the "ll -> ls -l" alias.
    * Removed the username and hostname from the shell prompt.
    * Set the `VISUAL` environment variable to `vim`.

### Wifi Configuration
* Edited `/boot/uEnv.txt`.  Uncommented the line that disables the HDMI port.  This reduces interference with the Wifi adapter I plug into the USB port.
* Edited `/etc/network/interfaces`.  Uncommented the lines configuring `wlan0`.  Set the username and password.

### I/O Configuration
* `cd /opt/source/beaglebone-universal-io`
* `sudo git pull origin master`
* `sudo make install`

### GPS Configuration
* `sudo apt-get install gpsd gpsd-clients`

### ROS Compilation/Installation
Working from the instructions at http://wiki.ros.org/indigo/Installation/Debian, I did the following:
* `sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu wheezy main" > /etc/apt/sources.list.d/ros-latest.list'`
* `wget https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -O - | sudo apt-key add -`
* `sudo sh -c 'echo "deb http://http.debian.net/debian wheezy-backports main" > /etc/apt/sources.list.d/backports.list'`
* `sudo apt-get update`
* `sudo apt-get upgrade`
* `sudo apt-get install python-setuptools`
* `sudo /usr/bin/easy_install pip`
* `sudo pip install -U rosdep rosinstall_generator wstool rosinstall`
* `sudo rosdep init`
* `rosdep update`
* `sudo apt-get install cmake checkinstall python-empy python-nose libgtest-dev libtinyxml-dev libboost-all-dev liblz4-dev libbz2-dev`
* `mkdir ~/ros_catkin_ws/external_src`
* `cd ~/ros_catkin_ws/external_src`
* `git clone https://github.com/ros/console_bridge.git`
* `cd console_bridge`
* `cmake .`
* `sudo checkinstall make install`
* `cd ~/ros_catkin_ws`
* `sudo ./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release --install-space /opt/ros/indigo`
* Added `source /opt/ros/indigo/setup.bash` to the end of my `.bashrc`.  (Root and non-root user.)

### Build and Install common_msgs
* `mkdir -p common_msgs_ws/src`
* `cd common_msgs_ws/src`
* `catkin_init_workspace`
* `git clone https://github.com/ros/common_msgs`
* `cd ..`
* `catkin_make`
* `sudo bash`
* `catkin_make -DCMAKE_INSTALL_PREFIX=/opt/ros/indigo install`

### Build and Install Orocos KDL
* `mkdir -p orocos_kdl_ws/src`
* `cd orocos_kdl_ws/src`
* `catkin_init_workspace`
* `git clone https://github.com/orocos/orocos_kinematics_dynamics`
* `cd ..`
* `catkin_make`
* `sudo bash`
* `catkin_make -DCMAKE_INSTALL_PREFIX=/opt/ros/indigo install`

### Build and Install tf
* `mkdir -p tf_ws/src`
* `cd tf_ws/src`
* `catkin_init_workspace`
* `git clone https://github.com/ros/geometry`
* `cd ..`
* `catkin_make`
* `sudo bash`
* `catkin_make -DCMAKE_INSTALL_PREFIX=/opt/ros/indigo install`

### Build and Install dynamic_reconfigure
* `mkdir -p dynamic_reconfigure_ws/src`
* `cd dynamic_reconfigure_ws/src`
* `catkin_init_workspace`
* `git clone https://github.com/ros/dynamic_reconfigure`
* `cd ..`
* `catkin_make`
* `sudo bash`
* `catkin_make -DCMAKE_INSTALL_PREFIX=/opt/ros/indigo install`

### Build and Install razor_imu_9dof
* `mkdir -p razor_ws/src`
* `cd razor_ws/src`
* `catkin_init_workspace`
* `git clone https://github.com/KristofRobot/razor_imu_9dof.git`
* `cd ..`
* `catkin_make`
* `sudo bash`
* `catkin_make -DCMAKE_INSTALL_PREFIX=/opt/ros/indigo install`
* `cd /opt/ros/indigo/share/razor_imu_9dof/config`
* `cp razor.yaml my_razor.yaml`
* `apt-get install python-netifaces`