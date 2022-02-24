This pages provides a description of the coast environment and demonstrates how to spawn UAVs and USV in this world. It also assume that you have gone through the [simple demo tutorial](https://github.com/osrf/mbzirc/wiki/Running-the-Demo) and are familiar with the basics of running the MBZIRC simulator and ROS development tools.

# The Coast environment

The entire coast environment is 6km by 6km. The competition area is roughly 10km<sup>2</sup> centered in the world. It features 7 vessels that are autonomously moving between way points within the competition area.

![coast environment](https://raw.githubusercontent.com/wiki/osrf/mbzirc/images/mbzirc_coast_env.png)


# Spawn Location

The starting gate consists of part water and part land. Here are example commands for spawning the the UAVs and USV.


1. launch the coast environment. This can take up to a minute due to size of the environment.

    ```sh
    ros2 launch ros_ign_gazebo ign_gazebo.launch.py ign_args:="-v 4 -r coast.sdf"
    ```

1. Spawn the USV:

    ```sh
    ros2 launch mbzirc_ign spawn.launch.py name:=usv world:=coast model:=usv type:=usv x:=-1450 y:=0 z:=0.3 R:=0 P:=0 Y:=0
    ```
1. Spawn a quadrotor with a forward looking camera:

    ```sh
    ros2 launch mbzirc_ign spawn.launch.py name:=quadrotor_1 world:=coast model:=mbzirc_quadrotor type:=uav x:=-1500 y:=0 z:=3.6 R:=0 P:=0 Y:=0 slot0:=mbzirc_hd_camera
    ```
1. Spawn a hexrotor with a forward looking 3d lidar:

    ```sh
    ros2 launch mbzirc_ign spawn.launch.py name:=hexrotor_1 world:=coast model:=mbzirc_hexrotor type:=uav x:=-1500 y:=3 z:=3.6 R:=0 P:=0 Y:=0  slot0:=mbzirc_3d_lidar
    ```