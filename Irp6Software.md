# IRP6 software structure, development and installation

Irp6 software in its current version bases on [[Robot Operating System (ROS)|http://wiki.ros.org/]] and supports the Ubuntu 16.04 Linux operating system and ROS Kinetic. We advice to pass [[the ROS tutorials|http://wiki.ros.org/ROS/Tutorials]] to become familiar with ROS, before one starts to program the robots. We also use git and GitHub as a standard, obligatory collaboration platform. Please learn how to use [[GitHub|https://github.com/]], before you start to develop your software.

The software to control IRp6 manipulators (IRpOS - IRp6 operating system) is composed out of the ROS and OROCOS packages. The There are three main modules of software to control Irp6 robot. Every module run as a ROS node:
   * Low level real-time [[Orocos|http://www.orocos.org/]] software driver. This module is obligatory and can run both in hardware mode to control real robots and in no-hardware mode for the testing purpose.
   * Non real-time, high level application specific node (usually a python script and python library)
   * A module to compute visual data, typically created with usage of DisCODe framework. When there is no camera in the system the DisCODe ROS node is no needed. The [[DisCODe documentation and tutorial|https://github.com/DisCODe/DisCODe/wiki]] can be found at our wiki.

The low level manipulator driver can be treated as a virtual effector of robot or as a hardware abstraction layer. The virtual effector is implemented in C++ in Orocos robot programming framework and is executed as the real time ROS node. Its role is to: maintain low level manipulator drives control, interpolate and execute trajectory, realize position-force control, realize impedance control etc.  From the other side it creates an intuitive and effective interface for high level applications, usually written in python and run as non-realtime ROS nodes. In general this part of software is ready to be used for the large class of robotic applications. 

The software can run in two major modes:
   * *hardware* to control the real manipulators
   * *nohardware* to run the software without usage of real robots

The software can run both in laboratories of Robot Programing Group (012, P109) at Electronic Faculty and on other PCs (students notebooks etc.). The Robot Programing Group laboratories are prepared to compile and run IRpOS, i.e. the required ROS and OROCOS packages are installed. On other PCs it is needed to be done by the user. In the Robot Programing Group laboratories there is a ready to run version of IRpOS located at /opt/ws_irp6. For the purpose of IRpOS development in Robot Programing Group laboratories or at other PCs the IRpOS packages can be compiled with the following procedure. The hardware mode can be run only in 012 laboratory. The software mode can be run on every PC with properly installed IRpOS. 


To work with IRp6 software:
   * You need to create your own Github account (if you do not have one)
   * Initially, the software needs to be installed and compiled. Please follow the [[installation procedure|IrposInstallation]] to create the catkin workspace and compile the source codes.
   * When there is a need to create or modify the software, we advice to use [[Eclipse|EclipseUsage]] IDE for C++. Although Eclipse has some drawbacks it is very effective in usage unless it does not work fine ;) 
   * You should organize the repositories in the catkin workspace. Most of them, interesting from the developer point view, are located in a *~/ws_irp6/uderlay/src/* directory. In particular, the *irp6_robot* repository contains general purpose irp6 packages and usually does not need to be modified by students. In general all of the software created for the purpose of student thesis should be located in individual GitHub repositories. Some advices are written in [[GitHub wiki for Irp6|IrposGitHub]].
   * It is convenient to update the Irp6 software every day, by running an update script in a new console:

```
cd ~/ws_irp6/underlay/src/irp6_robot
./aktualizuj.bash
```