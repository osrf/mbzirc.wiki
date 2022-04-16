## Release Notes:

### 2022-04-15
* Added Oberon7 manipulator
* Added Oberon7 gripper and suction gripper
* Added 4 sensor slots to USV
* Enabled multicopter UAVs to have grippers attached
* Added start gate and dock to the coast environment
* Added API for fixed wing UAV to take-off from runway in start gate
* Integrated RF based inter-robot communication model
* Added support for vessel identification over video stream
* Extended game logic plugin to validate targets in video stream
* Implemented time penalties for target retrieval failure
* Added fog in simple demo and coast environments - need to be manually triggered
* Provided scripts for configuring wave and wind parameters based on historic weather data
* Added kill switch - triggered when robots move beyond 2nd geofence
* Tagged `v3`

### 2022-02-25
* Added Coast environment that features wave model, wind effect, and 7 trajectory following vessels
* Replaced simple demo world water plane with waves
* Added dust storms to simple demo and coast environments - need to be manually triggered
* Added hydrodynamics plugin to the USV and vessels.
* Added 4 more sensor slots of the UAVs - for a total of 8 sensor slots
* Added fixed wing UAV with attitude controller - requires additional mechanism for takeoff.
* Add Game Logic plugin with scoring system
* Tagged `v2`

### 2022-01-14 
* Created Simple demo world
* Added 1 target vessel to the simple demo world
* Added 2 UAVs models: a quadrotor and a hexrotor with 4 slots for mounting sensors
* Added a USV model
* Tagged `v1`

## Running Docker

Docker image of each release is pushed to Dockerhub: 
https://hub.docker.com/repository/docker/osrf/mbzirc

Use the [run.bash](https://github.com/osrf/mbzirc/blob/main/docker/run.bash) script to launch a docker container of a released image, e.g. to launch the latest release (requires [nvidia-docker2](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html))

```
bash run.bash osrf/mbzirc:mbzirc_sim_latest /bin/bash
```