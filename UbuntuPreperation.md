## Preparation of Ubuntu to install IRpOS
The irp6 control software was tested on ROS kinetic version on Ubuntu 16.04 Linux. This system is installed in the WUT RCPRG laboratories and we advise to use the same system for the testing purpose at home.

The first stages are needed only at home (the lab PCs are already prepared for the next steps)

   * Be sure that *ros-kinetic-desktop* package is installed http://wiki.ros.org/kinetic/Installation/Ubuntu
   * Install system dependencies
      * *sudo apt-get install libncurses5-dev ruby-full omniorb omniidl libomniorb4-dev libxerces-c-dev doxygen libreadline-dev google-mock ros-kinetic-controller-manager-msgs libcomedi0 libcomedi-dev python-catkin-tools python-wstool*