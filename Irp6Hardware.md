## Running programs on the real robots in 012 laboratory

### Turning on hardware using control panel

   * Make sure that emergency stop is nearby.
   * Switch power on by turning "ZAS" key right.
   * Press "LOG" button.
   * Wait a second, and turn on power of robot by pressing white key.
   * Use black keys to turn of power of particular robots 

### Running the software on PC
   * Use ssh to log in on gerwazy host:
<verbatim>ssh gerwazy</verbatim>
   * Set up environment variables:
<verbatim>source ~/ws_irp6/underlay/devel/setup.bash</verbatim>
   * Check if you are permitted to execute processes (your user have to be added to *terminal* and *iocard* group):
```
groups
```

* In new console source ros and run irp6-common.launch file (only one per PC is valid),

* in new console run deployer launch file, e.g.:
```
roslaunch irp6_bringup irp6-conv-hardware.launch
```
* in new console run rqt to synchronise and monitor robots
 * first source ROS
 * Then 
```
export ROS_MASTER_URI=http://gerwazy:11311
```
 * run rqt
```
rqt
```
 * in rqt activate Irp6 Dashboard plugin
* You can run RViz in other console
 * first source ROS
 * Then export ROS_MASTER_URI
 * finally run rviz
```
rosrun rviz rviz
```
 * If you run RViz the first time some extra operations are needed
  * click Add, then choose rviz->RobotModel
  * in GlobalOptions change FixedFrame to *world*

## Shutting down the IRp-6 hardware and driver

### On PC
   * Kill Orocos' component in console with "Ctrl+C" and "Ctrl+D".

### On robot control panel
   * Press emergency stop or "STOP" button on panel.
   * Switch power of by turning key "ZAS" left.