Welcome to the fb5_torque_ctrl wiki!

This is a ROS package which is to be run on the on-board computer (Raspberry Pi with Raspbian Stretch and ROS Kinetic installed). The package has two primary scripts - one which communicates with the hardware microcontroller and gives PWM inputs, and the other which computes the torques (and thus PWM inputs) to be supplied. This package works in parallel with the C code on the bot micro-controller which can be found [here](https://github.com/vijeth27/FirebirdV_BTP). This repository on Github has its own Wiki explaining the its functioning. The fb5_torque_ctrl also requires the vicon_bridge package which maybe cloned from this [link](https://github.com/ethz-asl/vicon_bridge). Thus two other supporting components are required for the functioning of this package. 

For any queries mail vijeth2797@gmail.com.
