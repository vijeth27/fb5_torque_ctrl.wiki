Welcome to the fb5_torque_ctrl wiki!

This is a ROS package which is to be run on the on-board computer (Raspberry Pi with Raspbian Stretch and ROS Kinetic installed). The package has two primary scripts - one which communicates with the hardware microcontroller and gives PWM inputs, and the other which computes the torques (and thus PWM inputs) to be supplied. This package works in parallel with the C code on the bot micro-controller which can be found [here](https://github.com/vijeth27/FirebirdV_BTP). This repository on Github has its own Wiki explaining the its functioning. The fb5_torque_ctrl also requires the vicon_bridge package which maybe cloned from this [link](https://github.com/ethz-asl/vicon_bridge). Thus two other supporting components are required for the functioning of this package. 

This Wiki is structured as follows,
* First, the botInputOutput.py code in brief. This code is responsible for serial communication with the bot micro-controller and other hardware. It forwards PWM inputs to the sent to the bot motors and receives real-time encoder data from the bot wheels. botInputOutputWorking.py is just a copy made of the the original file. This file acts like a backup if some changes are made to the original file and it breaks.
* The torqueControllerXX.py codes calculate in real-time the torque that's required to be supplied and then forwards it on a topic for the botInputOutput script to subscribe to. Each of the scripts (torqueController.py is the project code and torqueControllerTracking.py and torqueControllerTest.py are simpler codes to test the dynamic level control and basic communication respectively.)\
* The remaining script are not directly a part of the project code and do not contribute to the functioning of the bot. They are merely simulation codes written before writing the hardware codes. A small description of each can be found as well. 

For any queries mail vijeth2797@gmail.com.
