Welcome to the moveit_benchmarking wiki!

## Dependencies:
Assuming you are using catkin_tools, the following are needed for ROS indigo
* Moveit! full package
* MongoDB Warehouse
* trac_ik_kinematics_plugin

## Set up
Download the whole repo and install it properly and catkin_make. 

## Kinematics Plugins
trac_ik_kinematics plugin is readily available for any manipulator whereas IKFast should be custom made. The updated package is custom made for cool400 manipulator (6 DOF arm kinematics)

## Implementation
Launch the warehouse db

`roslaunch cool400_description_<SOLVERNAME>_config warehouse.launch moveit_warehouse_database_path:=~/moveit_db`

By default the host will be at address 127.0.0.1 with port 33829. You can edit the moveit_warehouse_host and moveit_warehouse_port ROS arguments by editing the file 

cool400_description_SOLVERNAME_moveit_config/launch/warehouse_settings.launch

If you want a visual of implementation, launch demo.launch from launch dir

`roslaunch demo.launch`

which launches RViz gui where the performance can be tested using interactive markers.
To run benchmarks, cd into the launch dir and

`roslaunch run_benchmark_ompl.launch cfg:=<path of config1.cfg file>`

A .log file is created with the log data in it. Convert it to pdf using:

`rosrun moveit_ros_benchmarks moveit_benchmark_statistics.py <RESULTS.log> -p bechmark_results.pdf`  

search for the .log file in your system's hidden folders if you are unable to find it.


