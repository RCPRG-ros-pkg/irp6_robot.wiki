## Installation IRPOS (based on ROS/OROCOS) system from sources

The irp6 control software was tested on jade version of Ubuntu Linux. This system is installed in the WUT RCPRG laboratories and we advise to use the same system for the testing purpose at home.

The first stages are needed only at home (the lab PCs are already prepared for the next steps)

   * Be sure that ROS is installed http://wiki.ros.org/jade/Installation/Ubuntu
   * Install system dependencies (ubuntu 14.04)
      * *sudo apt-get install ncurses-dev ruby-full OmniORB omniidl libomniorb4-dev libxerces-c-dev doxygen libreadline-dev google-mock ros-jade-controller-manager-msgs libcomedi0 libcomedi-dev python-catkin-tools python-wstool*
   * Install system dependencies (ubuntu 16.04)
      * *sudo apt-get install ncurses-dev ruby-full OmniORB omniidl libomniorb4-dev libxerces-c-dev doxygen libreadline-dev google-mock ros-jade-controller-manager-msgs libcomedi0 libcomedi-dev python-catkin-tools python-wstool*
      * *sudo apt-get install libncurses5-dev ruby-full omniorb omniidl libomniorb4-dev libxerces-c-dev doxygen libreadline-dev google-mock ros-kinetic-controller-manager-msgs libcomedi0 libcomedi-dev python-catkin-tools python-wstool*

Then, both at home and at the lab do the following:

   * Download [[script|https://raw.githubusercontent.com/RCPRG-ros-pkg/RCPRG_rosinstall/master/irp6_setup.sh]] file (use save as)
   * open console
   * source ros setup
```
source /opt/ros/jade/setup.bash
```
   * go to the directory where *irp6_setup.sh* is downloaded
   * change the *irp6_setup.sh* mode
```
chmod +x irp6_setup.sh
```
   * Before continue make sure that your github account is configured properly.
      * if not look at this help *https://help.github.com/articles/generating-ssh-keys*
   * Run the script with the destination directory as an argument. [It automatically downloads and installs the entire workspace.] 
```
./irp6_setup.sh ~/ws_irp6
```