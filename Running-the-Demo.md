# Simple Demo world

1. Source the setup file

    ```
    cd ~/mbzirc_ws
    source install/setup.bash
    ```

1. Launch simple demo world

    ```
    ros2 launch ros_ign_gazebo ign_gazebo.launch.py ign_args:="-v 4 -r simple_demo.sdf"
    ```

    Note: this is equivalent to:

    ```
    ign gazebo -v 4 simple_demo.sdf
    ```

## Spawning UAVs

1. In a separate terminal, spawn a quadrotor UAV

    ```
    # remember to source the setup.bash
    source install/setup.bash

    ros2 launch mbzirc_ign spawn.launch.py name:=quadrotor_1 world:=simple_demo model:=mbzirc_quadrotor type:=uav x:=1 y:=2 z:=0.05 R:=0 P:=0 Y:=0 slot0:=mbzirc_hd_camera
    ```

1. In another terminal, you can take a look at the ROS2 topics available

    ```
    ros2 topic list
    ```

1. Make sure data are published, e.g. try echoing the IMU topic

    ```
    ros2 topic echo /quadrotor_1/imu/data
    ```

1. Launch `rqt_image_view` to see camera stream from the UAV

    ```
    ros2 run rqt_image_view rqt_image_view &
    ```

1. Publish a twist command with linear +z velocity to make the UAV take off

    ```
    ros2 topic pub --once /quadrotor_1/cmd_vel geometry_msgs/msg/Twist '{linear: {x: 0.0,y: 0.0, z: 0.5}, angular: {x: 0.0, y: 0.0, z: 0.0}}'
    ```

1. Publish zero velocity twist command to make the UAV hover in the air

    ```
    ros2 topic pub --once /quadrotor_1/cmd_vel geometry_msgs/msg/Twist '{linear: {x: 0.0,y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}'
    ```

1. View the TF tree

    ```
    # this generates frames.pdf
    ros2 run tf2_tools view_frames

    # view the TF tree using your favorite PDF viewer, e.g.
    evince frames.pdf
    ```

## Spawning a USV

1. In a separate terminal, spawn a USV

    ```
    # remember to source the setup.bash
    source install/setup.bash

    ros2 launch mbzirc_ign spawn.launch.py name:=usv world:=simple_demo model:=usv type:=usv x:=15 y:=0 z:=-1.1 R:=0 P:=0 Y:=0
    ```

1. To move the propeller
    ```
    ros2 topic pub --once /usv/left/thrust/cmd_thrust std_msgs/msg/Float64 'data: -1'
    ros2 topic pub --once /usv/right/thrust/cmd_thrust std_msgs/msg/Float64 'data: 1'
    ```

    This is equivalent to:

    ```
    ign topic -t /model/usv/joint/left_engine_propeller_joint/cmd_thrust -m ignition.msgs.Double -p 'data: -1'
    ign topic -t /model/usv/joint/right_engine_propeller_joint/cmd_thrust -m ignition.msgs.Double -p 'data: 1'
    ```

1. To rotate the thruster

    ```
    ros2 topic pub --once /usv/left/thrust/joint/cmd_pos std_msgs/msg/Float64 'data: -1'
    ros2 topic pub --once /usv/right/thrust/joint/cmd_pos std_msgs/msg/Float64 'data: 1'
    ```

    This is equivalent to:

    ```
    ign topic -t /usv/left/thruster/joint/cmd_pos -m ignition.msgs.Double -p 'data: -1'
    ign topic -t /usv/right/thruster/joint/cmd_pos -m ignition.msgs.Double -p 'data: -1'
    ```