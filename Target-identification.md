## Reporting targets

Targets are to be reported by streaming live video imagery to the operator. The video images should mark and label the target vessel, small object, or large object. 

This functionality is yet to be implemented. 

## Testing target reports 

The simulator currently provides Ignition services for validating target reports and time penalties. These services are for testing purpose only and will be replaced by the video streaming mechanism later. 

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
    ign service -s /mbzirc/report/targets --reqtype ignition.msgs.StringMsg_V --reptype ignition.msgs.Boolean --timeout 300 --req 'data: ["Vessel A", "small_object_a"]'
    ```

1. Move onto reporting the large target object. Run the command below 3 times and you should see `large_object_id_failure_1`, `large_object_id_failure_2`, and `large_object_id_failure_3` events logged. The run should also terminate (pause), and the `score.yml` will show a very large value.

    ```sh
    ign service -s /mbzirc/report/targets --reqtype ignition.msgs.StringMsg_V --reptype ignition.msgs.Boolean --timeout 300 --req 'data: ["Vessel A", "invalid_large_object"]'
```