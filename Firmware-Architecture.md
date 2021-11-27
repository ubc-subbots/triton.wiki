## Introduction
This serves as a document outlining the design of the firmware systems, which includes the types of connections between sensors/actuators/boards, and what sensors/actuators are found on which boards. It also briefly talks about how this design will be integrated in with the software.

## Terminology
- **TX2** - A Nvidia created supercomputer which runs Ubuntu linux 
- **Teensy** - A USB-based microcontroller which can run Arduino scripts
- **Teensyduino** - A software add-on used to run Arduino scripts on a teensy
- **micro-ros** - A library containing ROS nodes to interface between a microcontroller and CPU in ROS
- **PWM/I2C** - Protocols used in sensor to microcontroller communication
- **Docker Compose** - A container platform used to run and orchestrate instances of operating systems

## Background
- To understand more on `micro-ros`, which is the library we will use to integrate the TX2 with the Teensy, check out their [website](https://micro.ros.org/).
- For more info on Teensyduino, see [here](https://www.pjrc.com/teensy/teensyduino.html).

## Detailed Description
The firmware system can be thought of as containing two parts, one part containing the TX2, and the other containing the Teensy. First let's briefly talk about how these two parts will communicate. The TX2 will run our software using Docker Compose, where one container will contain our ROS system (i.e all the nodes that process data from sensors and produce actions to send to actuators), and the other is a part of the `micro-ros` library which serves as an agent to communicate with the Teensy. The Docker Compose file containing these two services can be viewed [here](https://github.com/ubc-subbots/triton/blob/master/docker/docker-compose.yaml). Essentially, the TX2 runs both containers, and the `micro-ros` containers makes it so that we can receive ROS messages from the Teensy (which is the simplest way to interface with the data coming from the Teensy). As long as the TX2 is running the `micro-ros` agent, the software running on the Teensy 

## Resources
- A [tutorial](https://manzurmurshid.medium.com/how-to-connect-teensy-3-2-with-micro-ros-and-ros2-foxy-6c8f99c9b66a) on connecting a teensy to a CPU using micro-ros (not what I directly used however is still a good resource)


