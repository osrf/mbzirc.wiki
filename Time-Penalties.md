**This page is intended for testing and development purposes.**

## Boundary Penalties

### Geofence

The entire competition area is geofenced. If at any time a vehicle, UAV or USV, moves outside the boundary of the competition area, a penalty is incurred. There is a buffer distance for the vehicle to move back by before another penalty is incurred. This is so that we do not immediately trigger another penalty, e.g. when the USV moves back and forth at the perimeter due to wave motion.

The Game Logic plugin provides parameters for users to specify the geofence area. For example:

```xml
      <geofence>
        <!-- center: x, y, z in world frame -->
        <center>0 0 10.96</center>
        <!-- size: x, y, z in world frame -->
        <size>3162.28 3162.28 221.92</size>
      </geofence>
```

The boundary for the coast world is defined [here](https://github.com/osrf/mbzirc/blob/main/mbzirc_ign/worlds/coast.sdf#L1032-L1035).

### Testing geofence boundary

The simulator currently provides Ignition services for testing boundary time penalties. These services are for testing purpose only and will not be available during simulation evaluation.

To test:

1. launch coast world
    ```
    ros2 launch ros_ign_gazebo ign_gazebo.launch.py ign_args:="-v 4 -r coast.sdf"
    ```

1. Spawn the USV

    ```
    ros2 launch mbzirc_ign spawn.launch.py name:=usv world:=coast model:=usv type:=usv x:=-1450 y:=0 z:=0.3 R:=0 P:=0 Y:=0
    ```

1. In a separate terminal, monitor the `events.yml` log file, e.g.

    ```
    tail -f /tmp/ign/mbzirc/logs/events.yml
    ```

1. Move the USV out of bounds and see 2 events triggered: `started` and `exceed_boundary_1` in `events.yml`. A time penalty of 300 is also added to the `total_score` (total score is elapsed sim time + penalty).

    ```
    ign service -s /world/coast/set_pose --reqtype ignition.msgs.Pose --reptype ignition.msgs.Boolean --timeout 300 --req 'name: "usv", position: {y: 2000.0}'
    ```

1. Move the USV back within bounds, e.g. 

    ```
    ign service -s /world/coast/set_pose --reqtype ignition.msgs.Pose --reptype ignition.msgs.Boolean --timeout 300 --req 'name: "usv", position: {y: 1000.0}'
    ```


1. Move the USV out of bounds again and see 2 more events triggered: `exceed_boundary_2` and `finished`. The 2nd `exceed_boundary` causes termination of the run.

    ```
    ign service -s /world/coast/set_pose --reqtype ignition.msgs.Pose --reptype ignition.msgs.Boolean --timeout 300 --req 'name: "usv", position: {y: 2000.0}'
    ```



## Target Identification Penalties

### Reporting targets

Targets are to be reported by streaming live video imagery to the operator. The video images should mark and label the target vessel, small object, or large object. 

This functionality is yet to be implemented. 

### Testing target reports 

The simulator currently provides Ignition services for validating target reports and time penalties. These services are for testing purpose only and will be replaced by the video streaming mechanism later. 

The Game Logic plugin provides parameters for users to specify the target vessel, target small object, and target large object. For example:

```xml
      <target>
        <!-- Name of target vessel -->
        <vessel>Vessel A</vessel>
        <!-- Name of target small object -->
        <small_object>small_box_a</small_object>
        <!-- Name of target large object -->
        <large_object>large_box_a</large_object>
      </target>
```

The targets in the coast world is defined [here](https://github.com/osrf/mbzirc/blob/main/mbzirc_ign/worlds/coast.sdf#L1036-L1040).

Here are steps to test target reporting:

1. launch coast world

    ```
    ros2 launch ros_ign_gazebo ign_gazebo.launch.py ign_args:="-v 4 -r coast.sdf"
    ```

1. Monitor the `score.yml` and `events.yml `log files:

    ```sh
    # Open a separate terminal and monitor score.yml file
    watch -n 1 -d cat /tmp/ign/mbzirc/logs/score.yml

    # Open another separate terminal and monitor events.yml log file:
    tail -f /tmp/ign/mbzirc/logs/events.yml
    ```

1. Open yet another terminal for testing reporting targets by making Ignition service calls. First start the run:

    ```sh
    ign service -s /mbzirc/start --reqtype ignition.msgs.Boolean --reptype ignition.msgs.Boolean --timeout 300 --req 'data: true'
    ```

1. Test reporting incorrect target vessel. You should see an `vessel_id_failure` report in events.yml log, and time penalty added to `score.yml` (score is current time + time penalty so you should see an increase of 180s in score)

    ```sh
    ign service -s /mbzirc/report/targets --reqtype ignition.msgs.StringMsg_V --reptype ignition.msgs.Boolean --timeout 300 --req 'data: ["Invalid Vessel"]'
    ```

    The service call expects a string array data in the form of: `data: [target_vessel, target_small_object, target_large_object]`
 
    * `target_vessel` must not be empty
    * `target_small_object` can only be reported after `target_vessel` is successfully identified
    * `target_large_object` can only be reported after `target_small_object` is successfully identified


1. Report the correct target vessel. You should see an `vessel_id_success` report in `events.yml` log.

    ```sh
    ign service -s /mbzirc/report/targets --reqtype ignition.msgs.StringMsg_V --reptype ignition.msgs.Boolean --timeout 300 --req 'data: ["Vessel A"]'
    ```

1. Once the target vessel is identified, you will be able to ID the small target object. The command below reports an incorrect small target object. An `small_object_id_failure_1` event should be triggered and logged in `events.yml`, and the score will increase by 240s.

    ```sh
    ign service -s /mbzirc/report/targets --reqtype ignition.msgs.StringMsg_V --reptype ignition.msgs.Boolean --timeout 300 --req 'data: ["Vessel A", "invalid_small_object"]'
    ```

1. Now report the correct small target object and see an `small_object_id_success` event triggered.

    ```sh
    ign service -s /mbzirc/report/targets --reqtype ignition.msgs.StringMsg_V --reptype ignition.msgs.Boolean --timeout 300 --req 'data: ["Vessel A", "small_box_a"]'
    ```

1. Move onto reporting the large target object. Run the command below 3 times and you should see `large_object_id_failure_1`, `large_object_id_failure_2`, and `large_object_id_failure_3` events logged. The run should also terminate and simulation should now be paused. The `events.yml` should also show a `finished` event and the `score.yml` will show a very large value.

    ```sh
    ign service -s /mbzirc/report/targets --reqtype ignition.msgs.StringMsg_V --reptype ignition.msgs.Boolean --timeout 300 --req 'data: ["Vessel A", "", "invalid_large_object"]'
    ```