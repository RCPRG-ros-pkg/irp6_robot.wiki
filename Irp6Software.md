# IRP6 software structure, development and installation

Irp6 software in its current version bases on [[http://wiki.ros.org/][Robot Operating System (ROS)]] and was tested on the Ubuntu 14.04 distribution of Linux operating system. We advice to pass [[http://wiki.ros.org/ROS/Tutorials][the ROS tutorials]] to become familiar with ROS, before one starts to program any robot in our team laboratories. We also use git and GitHub as a standard, obligatory collaboration platform. Please learn how to use [[https://github.com/][GitHub]], before you start to develop your software.

There are three main modules of software to control Irp6 robot. Every module run as a ROS node:
   * Low level real-time [[http://www.orocos.org/][Orocos]] software driver. This module is obligatory and can run both in hardware mode to control real robots and in no-hardware mode for the testing purpose.
   * No real-time, high level application specific node (usually a python script and Irpos python library)
   * A module to compute visual data, typically created with usage of DisCODe framework. When there is no camera in the system the DisCODe ROS node is no needed. The [[Software.DisCODe.WebHome][DisCODe documentation and tutorial]] can be found at our wiki.

The low level manipulator driver can be treated as a virtual effector of robot or hardware abstraction layer. The virtual effector is implemented in C++ in Orocos robot programming framework and is executed as the real time ROS node. Its role is to: maintain low level manipulator drives control, interpolate and execute trajectory, realize position-force control, realize impedance control etc.  From the other side it creates an intuitive and effective interface for high level applications, usually written in python and run as non-realtime ROS nodes. In general this part of software is ready to be used for the large class of robotic applications. 

To work with Irp6 software:
   * You need to create your own Github account (if you do not have one)
   * Initially, the software needs to be installed and compiled. Please follow the [[Robots.IrposInstallation][installation procedure]] to create the catkin workspace and compile the source codes.
   * When there is a need to create or modify the software, we advice to use [[Software.EclipseUsage][Eclipse]] IDE for C++. Although Eclipse has some drawbacks it is very effective in usage unless it does not work fine ;) 
   * You should organize the repositories in the catkin workspace. Most of them, interesting from the developer point view, are located in a *~/ws_irp6/uderlay/src/* directory. In particular, the *irp6_robot* repository contains general purpose irp6 packages and usually does not need to be modified by students. In general all of the software created for the purpose of student thesis should be located in individual GitHub repositories. Some advices are written in [[Robots.IrposGitHub][GitHub wiki for Irp6]].
   * It is convenient to update the Irp6 software every day, by running an update script in a new console:
<verbatim>cd ~/ws_irp6/underlay/src/irp6_robot
./aktualizuj.bash</verbatim>