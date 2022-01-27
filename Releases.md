## Release Notes:

**2022-01-14** 

* Simple demo world with a quadrotor, a hexrotor, one target vessel, and a USV.
* tagged `v1`

## Running Docker

Docker image of each release is pushed to Dockerhub: 
https://hub.docker.com/repository/docker/osrf/mbzirc

Use the [run.bash](https://github.com/osrf/mbzirc/blob/main/docker/run.bash) script to launch a docker container of a released image, e.g. to launch the latest release (requires [nvidia-docker2](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html))

```
bash run.bash osrf/mbzirc:mbzirc_sim_latest /bin/bash
```