## Shared Desktop and ARM Notebook Setup
* Install Ubuntu 14.04 (Trusty Tahr)
* Install and configure vim:
  * `sudo apt-get install vim`
  * Create a `.vimrc` file, starting with [this template](http://vim.wikia.com/wiki/Example_vimrc).
  * Add `set background=dark`
  * Set tab-stops and shift-widths to 2, instead of 4.
* Install ROS Jade
* `sudo apt-get install ros-jade-ackermann-msgs`
* `sudo apt-get install git`

## Setup Specific to the ARM Notebook
* `sudo apt-get install libgsl0-dev ros-jade-tf2`