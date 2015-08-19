# Testing IRP6 programs without real robots

Use Ubuntu 14.04 Linux

   * Open new console
   * Set up environment variables:
```
source ~/ws_irp6/underlay/devel/setup.bash
```
   * Run launch file:
```
roslaunch irp6_bringup irp6-conv-nohardware.launch
```
   * Wait till deployer is loaded (it can take some time)
   * Open other console to run your python scripts
   * You can run RViz in the third console
      * first source ROS
      * Then 
```
rosrun rviz rviz
```
   * If you run RViz the first time some extra operations are needed
      * click Add, then choose rviz->RobotModel
      * in GlobalOptions change FixedFrame to *world*
   * the exemplary scripts to command the robot are located in *scripts* directory of *irp6_bringup* package