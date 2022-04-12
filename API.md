
The MBZIRC simulator provides a set of ROS2 topics for controlling robots and reading data from the sensors.

# Unmanned Aerial Vehicles (UAVs)

UAVs are velocity controlled using `Twist` messages. The velocities are expressed in the body frame of the UAVs.

| ROS Topic               | Description                     | Message type |
|-------------------------|---------------------------------|--------------|
| `/<ROBOT_NAME>/cmd_vel` | Target velocity (m/s) |[geometry_msgs/msg/Twist](https://docs.ros2.org/galactic/api/geometry_msgs/msg/Twist.html) |

# Unmanned Surface Vehicle (USV)

There are two thrusters on the USV, which are controlled individually. Each thruster takes a thrust force and a joint position (steering) command.

| ROS Topic               | Description                     | Message type |
|-------------------------|---------------------------------|--------------|
| `/<ROBOT_NAME>/left/thruster/cmd_thrust` | Target thrust (N)  |[std_msgs/msg/Float64](https://docs.ros2.org/galactic/api/std_msgs/msg/Float64.html) |
| `/<ROBOT_NAME>/right/thruster/cmd_thrust` | Target thrust (N)  |[std_msgs/msg/Float64](https://docs.ros2.org/galactic/api/std_msgs/msg/Float64.html) |
| `/<ROBOT_NAME>/left/thruster/joint/cmd_pos` | Target joint position (± 1.57079 rad) |[std_msgs/msg/Float64](https://docs.ros2.org/galactic/api/std_msgs/msg/Float64.html) |
| `/<ROBOT_NAME>/right/thruster/joint/cmd_pos` | Target joint position (± 1.57079 rad) |[std_msgs/msg/Float64](https://docs.ros2.org/galactic/api/std_msgs/msg/Float64.html) |

# Manipulator

The robot manipulator is mounted on the USV and uses the USV robot namespace in its topic names. It offers 
a position control interface.


| ROS Topic               | Description                     | Message type |
|-------------------------|---------------------------------|--------------|
| `/<ROBOT_NAME>/arm/joint/azimuth/cmd_pos` | Target joint position (± 1.0472 rad)  |[std_msgs/msg/Float64](https://docs.ros2.org/galactic/api/std_msgs/msg/Float64.html) |
| `/<ROBOT_NAME>/arm/joint/shoulder/cmd_pos` | Target joint position (± 1.5708 rad)  |[std_msgs/msg/Float64](https://docs.ros2.org/galactic/api/std_msgs/msg/Float64.html) |
| `/<ROBOT_NAME>/arm/joint/elbow/cmd_pos` | Target joint position ([-1.5708, 1.4072] rad)  |[std_msgs/msg/Float64](https://docs.ros2.org/galactic/api/std_msgs/msg/Float64.html) |
| `/<ROBOT_NAME>/arm/joint/pitch/cmd_pos` | Target joint position (± 2.3562 rad)  |[std_msgs/msg/Float64](https://docs.ros2.org/galactic/api/std_msgs/msg/Float64.html) |
| `/<ROBOT_NAME>/arm/joint/roll/cmd_pos` | Target joint position (± 1.5708 rad)  |[std_msgs/msg/Float64](https://docs.ros2.org/galactic/api/std_msgs/msg/Float64.html) |
| `/<ROBOT_NAME>/arm/joint/wrist/cmd_pos` | Target joint position (± 6.2832 rad)  |[std_msgs/msg/Float64](https://docs.ros2.org/galactic/api/std_msgs/msg/Float64.html) |

## Finger Gripper

The finger style gripper also provides a position control interface.

| ROS Topic               | Description                     | Message type |
|-------------------------|---------------------------------|--------------|
| `/<ROBOT_NAME>/arm/gripper/joint/finger_left/cmd_pos` | Target joint position (rad)  |[std_msgs/msg/Float64](https://docs.ros2.org/galactic/api/std_msgs/msg/Float64.html) |
| `/<ROBOT_NAME>/arm/gripper/joint/finger_right/cmd_pos` | Target joint position (rad)  |[std_msgs/msg/Float64](https://docs.ros2.org/galactic/api/std_msgs/msg/Float64.html) |

## Suction Gripper

| ROS Topic               | Description                     | Message type |
|-------------------------|---------------------------------|--------------|


# UAV Sensors

Each UAV has a set of base sensors: IMU, Magnetometer and air pressure sensors. 

| Sensor type     | ROS topic                                     | Message type              |
|-----------------|-----------------------------------------------|---------------------------|
| IMU             | `/<ROBOT_NAME>/imu/data`                      | [sensor_msgs/msg/Imu](https://docs.ros2.org/galactic/api/sensor_msgs/msg/Imu.html)           |
| Magnetometer    | `/<ROBOT_NAME>/magnetic_field`                | [sensor_msgs/msg/MagneticField](https://docs.ros2.org/galactic/api/sensor_msgs/msg/MagneticField.html) |
| Pressure sensor | `/<ROBOT_NAME>/air_pressure`                  | [sensor_msgs/msg/FluidPressure](https://docs.ros2.org/galactic/api/sensor_msgs/msg/FluidPressure.html) |

# USV Sensors

The base USV platform has an IMU sensor.

| Sensor type     | ROS topic                                     | Message type              |
|-----------------|-----------------------------------------------|---------------------------|
| IMU             | `/<ROBOT_NAME>/imu/data`                      | [sensor_msgs/msg/Imu](https://docs.ros2.org/galactic/api/sensor_msgs/msg/Imu.html)           |


# UAV and USV Payload Sensors

Additional perception sensors can be mounted on a number of slots on the UAV and USV. The <SLOT> string in the topic names are from `slot0` to `slot<n>`, where `n` is the max number of slots on a UAV / USV.

| Sensor type     | ROS topic                                     | Message type              |
|-----------------|-----------------------------------------------|---------------------------|
| Planar Lidar    | `/<ROBOT_NAME>/<SLOT>/front_scan`                    | [sensor_msgs/msg/LaserScan](https://docs.ros2.org/galactic/api/sensor_msgs/msg/LaserScan.html)     |
| 3D Lidar        | `/<ROBOT_NAME>/<SLOT>/points`                        | [sensor_msgs/msg/PointCloud2](https://docs.ros2.org/galactic/api/sensor_msgs/msg/PointCloud2.html)   |
| 2D camera       | `/<ROBOT_NAME>/<SLOT>/image_raw`               | [sensor_msgs/msg/Image](https://docs.ros2.org/galactic/api/sensor_msgs/msg/Image.html)         |
|                 | `/<ROBOT_NAME>/<SLOT>/camera_info`             | [sensor_msgs/msg/CameraInfo](https://docs.ros2.org/galactic/api/sensor_msgs/msg/CameraInfo.html)         |
|                 | `/<ROBOT_NAME>/<SLOT>/optical/image_raw`       | [sensor_msgs/msg/Image](https://docs.ros2.org/galactic/api/sensor_msgs/msg/Image.html)         |
|                 | `/<ROBOT_NAME>/<SLOT>/optical/camera_info`     | [sensor_msgs/msg/CameraInfo](https://docs.ros2.org/galactic/api/sensor_msgs/msg/CameraInfo.html)    |
| RGBD camera     | `/<ROBOT_NAME>/<SLOT>/points`     | [sensor_msgs/msg/PointCloud2](https://docs.ros2.org/galactic/api/sensor_msgs/msg/PointCloud2.html)   |
|                 | `/<ROBOT_NAME>/<SLOT>/camera_info`             | [sensor_msgs/msg/CameraInfo](https://docs.ros2.org/galactic/api/sensor_msgs/msg/CameraInfo.html)         |
|                 | `/<ROBOT_NAME>/<SLOT>/image_raw`               | [sensor_msgs/msg/Image](https://docs.ros2.org/galactic/api/sensor_msgs/msg/Image.html)         |
|                 | `/<ROBOT_NAME>/<SLOT>/optical/points`       | [sensor_msgs/msg/PointCloud2](https://docs.ros2.org/galactic/api/sensor_msgs/msg/PointCloud2.html)         |
|                 | `/<ROBOT_NAME>/<SLOT>/optical/camera_info`     | [sensor_msgs/msg/CameraInfo](https://docs.ros2.org/galactic/api/sensor_msgs/msg/CameraInfo.html)         |
|                 | `/<ROBOT_NAME>/<SLOT>/optical/image_raw`       | [sensor_msgs/msg/Image](https://docs.ros2.org/galactic/api/sensor_msgs/msg/Image.html)         |


# Manipulator sensors

A camera is mounted on the wrist of the manipulator. The joint states are also available - note that only the position and velocity fields are populated.

| Sensor type     | ROS topic                                     | Message type              |
|-----------------|-----------------------------------------------|---------------------------|
| 2D camera       | `/<ROBOT_NAME>/<SLOT>/image_raw`               | [sensor_msgs/msg/Image](https://docs.ros2.org/galactic/api/sensor_msgs/msg/Image.html)         |
|                 | `/<ROBOT_NAME>/<SLOT>/camera_info`             | [sensor_msgs/msg/CameraInfo](https://docs.ros2.org/galactic/api/sensor_msgs/msg/CameraInfo.html)         |
|                 | `/<ROBOT_NAME>/<SLOT>/optical/image_raw`       | [sensor_msgs/msg/Image](https://docs.ros2.org/galactic/api/sensor_msgs/msg/Image.html)         |
|                 | `/<ROBOT_NAME>/<SLOT>/optical/camera_info`     | [sensor_msgs/msg/CameraInfo](https://docs.ros2.org/galactic/api/sensor_msgs/msg/CameraInfo.html)    |
| Joint states    | `/<ROBOT_NAME>/arm/joint_states`     | [sensor_msgs/msg/JointState](https://docs.ros2.org/galactic/api/sensor_msgs/msg/JointState.html)    |

## Gripper sensors

The gripper has a force torque sensor on each of its fingers. The joint states are also available - note that only the position and velocity fields are populated.

| Sensor type     | ROS topic                                     | Message type              |
|-----------------|-----------------------------------------------|---------------------------|
| Force Torque    | `/<ROBOT_NAME>/arm/gripper/joint/finger_left/wrench`               | [geometry_msgs/msg/Wrench](https://docs.ros2.org/galactic/api/geometry_msgs/msg/Wrench.html)         |
|     | `/<ROBOT_NAME>/arm/gripper/joint/finger_right/wrench`               | [geometry_msgs/msg/Wrench](https://docs.ros2.org/galactic/api/geometry_msgs/msg/Wrench.html)         |
| Joint states    | `/<ROBOT_NAME>/arm/gripper/joint_states`     | [sensor_msgs/msg/JointState](https://docs.ros2.org/galactic/api/sensor_msgs/msg/JointState.html)    |


# Competition Topics

The simulator offers a number of topics to retrieve information and feedback on the competition run, such as run time remaining, current phase, and current score. It also provides 2 important endpoints needed for the identification and intervention phases of the competition: One for streaming live video from the vehicles back to the operator, and another for report target vessels, small objects, and large objects.

| ROS Topic               | Description                     | Message type |
|-------------------------|---------------------------------|--------------|
| `/clock` | Current sim time  |[rosgraph_msgs/msg/Clock](https://docs.ros2.org/galactic/api/rosgraph_msgs/msg/Clock.html) |
| `/mbzirc/run_clock` | Count down clock to indicate end of setup phase / run  |[rosgraph_msgs/msg/Clock](https://docs.ros2.org/galactic/api/rosgraph_msgs/msg/Clock.html) |
| `/mbzirc/run_clock` | Count down clock till end of setup / run  |[rosgraph_msgs/msg/Clock](https://docs.ros2.org/galactic/api/rosgraph_msgs/msg/Clock.html) |
| `/mbzirc/score` | Current score (time elapsed + penalty)  |[std_msgs/msg/Float32](https://docs.ros2.org/galactic/api/std_msgs/msg/Float32.html) |
| `/mbzirc/phase` | Current phase  | [std_msgs/msg/String](https://docs.ros2.org/galactic/api/std_msgs/msg/String.html) |
| `/mbzirc/target/stream/start` | Endpoint to stream live video imagery to |[sensor_msgs/msg/Image](https://docs.ros2.org/galactic/api/sensor_msgs/msg/Image.html) |
| `/mbzirc/target/stream/report` | Endpoint for reporting targets | ros_ign_interfaces/msg/StringVec |
| `/mbzirc/target/stream/status` | Status of target stream reports| [std_msgs/msg/String](https://docs.ros2.org/galactic/api/std_msgs/msg/String.html) |


# Ignition Topics and Services

You may notice instructions that reference Ignition topics or services in the tutorials. These are meant for use during local development and testing. These Ignition topics and services will not be available during the competition run.
