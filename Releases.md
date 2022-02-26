## Release Notes:

**2022-02-25** 
* Added Coast environment that features wave model, wind effect, and 7 trajectory following vessels
* Replaced simple demo world water plane with waves
* Added dust storms to simple demo and coast environments - needs to be manually triggered
* Added hydrodynamics plugin to the USV and vessels.
* Added 4 more sensor slots of the UAVs - for a total of 8 sensor slots
* Added fixed wing UAV with attitude controller - requires additional mechanism for takeoff.
* Add Game Logic plugin with scoring system
* Tagged `v2`

**2022-01-14** 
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