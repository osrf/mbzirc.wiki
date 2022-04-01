# Configuring UAV Platform Payloads

Each UAV platfrom (quadrotor and hexrotor) has eight available payload slots as follows:

1. `slot0`: front
2. `slot1`: rear
3. `slot2`: top
4. `slot3`: bottom
5. `slot4`: left
6. `slot5`: right
7. `slot6`: bottom left
8. `slot7`: bottom right

In each of these eight slots, various perceptive sensors may be installed.
The available sensors are listed in the repository in the [`mbzirc_ign/models/sensors`](https://github.com/osrf/mbzirc/tree/main/mbzirc_ign/models/sensors) directory

To choose a sensor for a payload slot, pass the argument to the spawn launch file:

```
ros2 launch mbzirc_ign spawn.launch.py name:=quadrotor_1 world:=simple_demo model:=mbzirc_quadrotor type:=uav x:=1 y:=2 z:=0.05 R:=0 P:=0 Y:=0 \
  slot0:=mbzirc_hd_camera \
  slot1:=mbzirc_vga_camera \
  slot3:=mbzirc_planar_lidar 
```

To modify the orientation of the payload sensor, pass the desired mounting position in degrees (note the quotation marks)

```
ros2 launch mbzirc_ign spawn.launch.py name:=quadrotor_1 world:=simple_demo model:=mbzirc_quadrotor type:=uav x:=1 y:=2 z:=0.05 R:=0 P:=0 Y:=0 \
  slot0:=mbzirc_hd_camera \
  slot0_rpy:="0 -5 0" \
  slot1:=mbzirc_vga_camera \
  slot1_rpy:="0 -90 0" \
  slot3:=mbzirc_planar_lidar \
  slot3_rpy:="0 10 0"
```

### Visualizing sensor slot locations

The base platform of each UAV model can be found in the [`mbzirc_ign/models`](https://github.com/osrf/mbzirc/tree/main/mbzirc_ign/models) directory. In each `[uav_type]_base` model, there is a `model.sdf` file containing the description of the UAV. Find and uncomment the `debug_link` links then re-install the workspace. Launch the simulation again to see green box visuals showing the location of the sensors:

![hex_sensor_slots](https://raw.githubusercontent.com/wiki/osrf/mbzirc/images/hex_sensor_slots.png)
![quad_sensor_slots](https://raw.githubusercontent.com/wiki/osrf/mbzirc/images/quad_sensor_slots.png)

## Configuring UAV Flight time

The flight time of each UAV can be figured. The flight time is simulated using a battery model that discharges linearly over time. Note that battery only starts draining after the UAV takes off, i.e. a velocity command is received.

To specify the flight time, pass a `flightTime` argument when spawning the UAV:

```
ros2 launch mbzirc_ign spawn.launch.py name:=quadrotor_1 world:=simple_demo model:=mbzirc_quadrotor type:=uav flightTime:=5
```

# Configuring USV Platform Payloads (New, to be released in v3)

Each UAV platfrom (quadrotor and hexrotor) has eight available payload slots as follows:

1. `slot0`: front
2. `slot1`: rear
3. `slot2`: left
4. `slot3`: right

In each of these four slots, various perceptive sensors may be installed.
The available sensors are listed in the repository in the [`mbzirc_ign/models/sensors`](https://github.com/osrf/mbzirc/tree/main/mbzirc_ign/models/sensors) directory

To choose a sensor for a payload slot, pass the argument to the spawn launch file:

```
ros2 launch mbzirc_ign spawn.launch.py name:=usv world:=simple_demo model:=usv type:=usv x:=15 y:=0 z:=0.3 R:=0 P:=0 Y:=0 \
  slot0:=mbzirc_hd_camera \
  slot1:=mbzirc_vga_camera \
  slot3:=mbzirc_planar_lidar 
```

To modify the orientation of the payload sensor, pass the desired mounting position in degrees (note the quotation marks)

```
ros2 launch mbzirc_ign spawn.launch.py name:=quadrotor_1 world:=simple_demo model:=usv type:=usv x:=15 y:=0 z:=0.3 R:=0 P:=0 Y:=0 \
  slot0:=mbzirc_hd_camera \
  slot0_rpy:="0 -5 0" \
  slot1:=mbzirc_vga_camera \
  slot1_rpy:="0 -90 0" \
  slot3:=mbzirc_planar_lidar \
  slot3_rpy:="0 10 0"
```

### Visualizing sensor slot locations

The base platform of the USV model can be found in the [`mbzirc_ign/models/mbzirc_usv_base`](https://github.com/osrf/mbzirc/tree/main/mbzirc_ign/models) directory. There is a `model.sdf` file containing the description of the USV. Find and uncomment the `debug_link` links then re-install the workspace. Launch the simulation again to see green box visuals showing the location of the sensors:

![usv_sensor_slots](https://raw.githubusercontent.com/wiki/osrf/mbzirc/images/usv_sensor_slots.png)


