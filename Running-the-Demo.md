Follow the instructions in the [README.md](https://github.com/osrf/mbzirc) to install the simulator.

## Launching the Simple Demo world

1. Source the setup file if the simulator is built from source.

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

    ![simple_demo](https://raw.githubusercontent.com/wiki/osrf/mbzirc/images/simple_demo.png)

## Spawning UAVs

There are two UAVs available: A quadrotor and a hexrotor.

1. In a separate terminal, spawn a quadrotor UAV

    ```
    # remember to source the setup.bash
    source install/setup.bash

    ros2 launch mbzirc_ign spawn.launch.py name:=quadrotor_1 world:=simple_demo model:=mbzirc_quadrotor type:=uav x:=1 y:=2 z:=1.05 R:=0 P:=0 Y:=0 slot0:=mbzirc_hd_camera slot1:=mbzirc_rgbd_camera
    ```
    
    Note: You will likely see some red error messages such as `Could not find the 'robot' element in the xml file`. These are safe to ignore.

    ![simple_demo](https://raw.githubusercontent.com/wiki/osrf/mbzirc/images/mbzirc_quadrotor.png)

    To spawn a hexrotor change the `model:=mbzirc_quadrotor` argument to `model:=mbzirc_hexrotor` and be sure to give it a unique `name`

1. In another terminal, you can take a look at the ROS2 topics available

    ```
    ros2 topic list
    ```

    You will see the topics printed out in the console:

    ```
    /parameter_events
    /quadrotor_1/air_pressure
    /quadrotor_1/cmd_vel
    /quadrotor_1/imu/data
    /quadrotor_1/magnetic_field
    /quadrotor_1/pose
    /quadrotor_1/pose_static
    /quadrotor_1/slot0/camera_info
    /quadrotor_1/slot0/image_raw
    /quadrotor_1/slot0/optical/camera_info
    /quadrotor_1/slot0/optical/image_raw
    /rosout
    /tf
    /tf_static    
    ```

1. Make sure data are published, e.g. try echoing the IMU topic

    ```
    ros2 topic echo /quadrotor_1/imu/data
    ```

    Here is a sample output of the IMU data:
    ```
    ---
    header:
      stamp:
        sec: 201
        nanosec: 260000000
      frame_id: quadrotor_1/base_link/imu_sensor
    orientation:
      x: 1.4501223094714753e-16
      y: -2.7930139195879006e-11
      z: -1.3878542264038845e-17
      w: 1.0
    orientation_covariance:
    - 0.0
    - 0.0
    - 0.0
    - 0.0
    - 0.0
    - 0.0
    - 0.0
    - 0.0
    - 0.0
    angular_velocity:
      x: -0.00825
      y: 0.01225
      z: -0.0025
    angular_velocity_covariance:
    - 0.0
    - 0.0
    - 0.0
    - 0.0
    - 0.0
    - 0.0
    - 0.0
    - 0.0
    - 0.0
    linear_acceleration:
      x: 0.05
      y: 0.015
      z: 9.75
    linear_acceleration_covariance:
    - 0.0
    - 0.0
    - 0.0
    - 0.0
    - 0.0
    - 0.0
    - 0.0
    - 0.0
    - 0.0
    ---
    ```

1. Launch `rqt_image_view` to see the front (slot 0) camera stream from the UAV

    ```
    ros2 run rqt_image_view rqt_image_view &
    ```

    Select the `/quadrotor_1/slot0/image_raw` topic from the drop down list

    ![rqt_image_view](https://raw.githubusercontent.com/wiki/osrf/mbzirc/images/simple_demo_rqt_image_view.png)

1. Launch `rviz` too see point cloud data from the rear (slot 1) RGBD camera

    ```
    ros2 run rviz2 rviz2
    ```

    Set `Fixed Frame` in the left panel to `/quadrotor_1/base_link`

    Click on `Add` button below the left panel, select the `By topic` tab and choose the `/quadrotor_1/slot1/points` > `PointCloud2` topic to see colored point clouds in the 3D view.

   ![rviz2](https://raw.githubusercontent.com/wiki/osrf/mbzirc/images/simple_demo_pc_rviz2.png)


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

    ![quadrotor TF](https://raw.githubusercontent.com/wiki/osrf/mbzirc/images/quadrotor_tf.png)

## Spawning a USV

1. In a separate terminal, spawn a USV

    ```
    # remember to source the setup.bash
    source install/setup.bash

    ros2 launch mbzirc_ign spawn.launch.py name:=usv world:=simple_demo model:=usv type:=usv x:=15 y:=0 z:=0.3 R:=0 P:=0 Y:=0
    ```

    ![simple_demo](https://raw.githubusercontent.com/wiki/osrf/mbzirc/images/mbzirc_usv.png)

1. To move the propeller
    ```
    ros2 topic pub --once /usv/left/thrust/cmd_thrust std_msgs/msg/Float64 'data: 15'
    ros2 topic pub --once /usv/right/thrust/cmd_thrust std_msgs/msg/Float64 'data: 15'
    ```

    This is equivalent to:

    ```
    ign topic -t /model/usv/joint/left_engine_propeller_joint/cmd_thrust -m ignition.msgs.Double -p 'data: 15'
    ign topic -t /model/usv/joint/right_engine_propeller_joint/cmd_thrust -m ignition.msgs.Double -p 'data: 15'
    ```

1. To rotate the thruster

    ```
    ros2 topic pub --once /usv/left/thrust/joint/cmd_pos std_msgs/msg/Float64 'data: -1'
    ros2 topic pub --once /usv/right/thrust/joint/cmd_pos std_msgs/msg/Float64 'data: 1'
    ```

    This is equivalent to:

    ```
    ign topic -t /usv/left/thruster/joint/cmd_pos -m ignition.msgs.Double -p 'data: -1'
    ign topic -t /usv/right/thruster/joint/cmd_pos -m ignition.msgs.Double -p 'data: 1'
    ```