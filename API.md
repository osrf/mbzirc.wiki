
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

# UAV Sensors

Each UAV has a set of base sensors: IMU, Magnetometer and air pressure sensors. Additional perception sensors
can be mounted on a number of slots on the UAV. The <SLOT> string in the topic names are from `slot0` to `slot<n>`, where
`n` is the max number of slots on an UAV.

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
| IMU             | `/<ROBOT_NAME>/imu/data`                      | [sensor_msgs/msg/Imu](https://docs.ros2.org/galactic/api/sensor_msgs/msg/Imu.html)           |
| Magnetometer    | `/<ROBOT_NAME>/magnetic_field`                | [sensor_msgs/msg/MagneticField](https://docs.ros2.org/galactic/api/sensor_msgs/msg/MagneticField.html) |
| Pressure sensor | `/<ROBOT_NAME>/air_pressure`                  | [sensor_msgs/msg/FluidPressure](https://docs.ros2.org/galactic/api/sensor_msgs/msg/FluidPressure.html) |

# USV Sensors

| Sensor type     | ROS topic                                     | Message type              |
|-----------------|-----------------------------------------------|---------------------------|
| IMU             | `/<ROBOT_NAME>/imu/data`                      | [sensor_msgs/msg/Imu](https://docs.ros2.org/galactic/api/sensor_msgs/msg/Imu.html)           |


# Ignition Topics and Services

You may notice instructions that reference Ignition topics or services in the tutorials. These are meant for use during local development and testing. These Ignition topics and services will not be available during the competition run.
