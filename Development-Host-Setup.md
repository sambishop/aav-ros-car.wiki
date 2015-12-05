## Shared Desktop and ARM Notebook Setup
* Install Ubuntu 14.04 (Trusty Tahr)
* Install and configure vim:
  * `sudo apt-get install vim`
  * Create a `.vimrc` file, starting with [this template](http://vim.wikia.com/wiki/Example_vimrc).
  * Add `set background=dark`
  * Set tab-stops and shift-widths to 2, instead of 4.
* `sudo apt-get install libgsl0-dev git screen`
* Add `export VISUAL=vim` to `.bashrc`

## Setup Specific to the Desktop
* `sudo apt-get install ros-indigo-ackermann-msgs ros-indigo-ros-control ros-indigo-ros-controllers ros-indigo-desktop-full ros-indigo-gazebo-ros-control ros-indigo-hector-gazebo-plugins ros-indigo-robot-localization`

## Setup Specific to the ARM Notebook
* `sudo apt-get install ros-indigo-ackermann-msgs ros-indigo-robot-localization ros-indigo-ros-core ros-indigo-tf2`