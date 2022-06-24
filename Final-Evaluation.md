**This page is in a draft state**

The page provides information on the infrastructure setup will be using for final evaluation. It also includes details on team solution submission.


# Simulation infrastructure

Final evaluation will be run on cloud machines on [AWS EC2](https://aws.amazon.com/ec2/). Here is the set-up:

![communication infra](https://raw.githubusercontent.com/wiki/osrf/mbzirc/images/mbzirc_infra.png)

* The simulator will be run in a container in its own dedicated machine instance.
* Other separate machines instances will be launched to run the submitted team solutions.
    * Multiple team solutions will be run on one machine instance. For example, UAV1 and UAV2 may run on the same machine instance.
* The team solution communicates to the simulator over a bridge container which will be co-located in the same machine instance as the team solution container.

We will use [g3.4xlarge](https://aws.amazon.com/ec2/instance-types/g3/) instance type for all machine instances. Simulation will run headless (no GUI) on the cloud machines.

For practice before final evaluation, you can either reproduce our infrastructure setup locally or on AWS EC2. Take a look at the [Simulation setup using Docker Compose](https://github.com/osrf/mbzirc/wiki/Simulation-setup-using-Docker-Compose) page on how to reproduce the simulation setup on a local machine. For testing on AWS EC@, we recommend testing with the same AWS instance type as we can not guarantee that the simulation will run properly on a different cloud provider / instance type.

# Submission

Submission should include:
* One solution docker image
    * Only one solution image should be submitted. The same solution will be used for all vehicles. An argument will be passed to the container to indicate the vehicle it is associated with.
* One [yaml configuration file](https://github.com/osrf/mbzirc/wiki/UAV-and-USV-Payload-Configurations#configuring-a-group-of-vehicles-via-yaml-to-be-released) containing all vehicles and sensor payloads to be spawned into simulation.

Please see the [Preparing Solution Docker Image](https://github.com/osrf/mbzirc/wiki/Preparing-Solution-Docker-Image) page for information on how to prepare your Docker image for submission.

Scripts will be provided for teams to upload their solution.

**We will be providing more information and instructions on preparing team solution docker image for submission soon**



