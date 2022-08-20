The final evaluation runs will be done on Open Robotics's cloud simulation platform that will execute the run over multiple machine instances. To reproduce a similar setup that will be used, we provide a script to generate a Docker-Compose config file for launching multiple containers locally on a single machine.

The script is located in the `mbzirc/docker/compose`. Please see the [`README.md`](https://github.com/osrf/mbzirc/blob/45dfa418297fd4e759c5d8ee4ebb5d3e75bad224/docker/compose/README.md) file for usage instructions. 

You will need the following in order to launch a simulation with Docker Compose:
1. [Solution Docker image](https://github.com/osrf/mbzirc/wiki/Preparing-Solution-Docker-Image)
1. [Team configuration file](https://github.com/osrf/mbzirc/wiki/UAV-and-USV-Payload-Configurations#configuring-a-group-of-vehicles-via-yaml-to-be-released)


We will demonstrate how the setup works with the example [`mbzirc_seed`](https://github.com/osrf/mbzirc/tree/main/mbzirc_seed) solution and its [team config file](https://github.com/osrf/mbzirc/blob/main/mbzirc_seed/config/team.yaml).

1. First run the `gen_docker_compose.py` script to generate a Docker Compose yaml file. The `mbzirc_seed` argument is the name of the docker image which we built using these [Docker files](https://github.com/osrf/mbzirc/tree/main/docker/mbzirc_seed). 

    ```sh
    python3 gen_docker_compose.py --config `ros2 pkg prefix mbzirc_seed`/share/mbzirc_seed/config/team.yaml --image mbzirc_seed
    ```

    This should generate a `mbzirc_compose.yaml` file containing 1 simulation container, 3 bridge containers, and 3 solution containers.

1. To launch the whole simulation setup, run:

    ```sh
    docker compose -f mbzirc_compose.yaml up -d
    ```

    Once launched, the gazebo window should pop up. After a while, simulation should start running and the 2 quadrotors and 1 USV will be moving.

    ![mbzirc_seed_coast](https://raw.githubusercontent.com/wiki/osrf/mbzirc/images/mbzirc_seed_coast.png)


1. To bring down all the containers, run

    ```
    docker compose -f mbzirc_compose.yaml down 
    ```
 
## Troubleshooting

* If you have an issue spawning more than 8 or 9 robots in simulation after launching the whole setup using docker compose, please try commenting out the [ROS_LOCALHOST_ONLY=1](https://github.com/osrf/mbzirc/blob/v4/docker/compose/gen_docker_compose.py#L79) line.