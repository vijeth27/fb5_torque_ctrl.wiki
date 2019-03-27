If we set the IP address on the bot to a static IP, I was unable to access certain pages. The netmask appears to be set properly for the bot to access the internet, nonetheless, github.com couldn't be reached. So for cloning into a git repo we always temporarily disable the static IP and allow the Raspberry Pi to set an IP for itself.

**Remember to always turn the IP address to static IP before we run any ROS code as we have set the ROS_IP environment variable as the static IP of the bot.** The bot will be unable to communicate over ROS if the IP doesnt match.

Also the ROS_IP of the master has to be set as well. Essentially ROS_IP variable will be used to identify from where a particular topic is being published. If we do not perform this step then the following scenario will occur. Since the bot knows where the roscore is and the roscore knows what all the running rostopics are the rostopic list will be displayed by asking the core. But we will run into a problem when we try rostopic echo. Rostopic echo connects directly to the publisher node and not to the master (core node). And since the bot doesn't know the ROS_IP of the computer publishing the vicon data, the echo will not print anything. 
-----
The BIO code now supplys a minimum voltage even if the PWM is lower so that the bot moves along slowly. Idea is to prevent the sudden boosts that were occuring occasionally when the bot stops when the PWM is below a threshold. This has to be calibrated

If we git pull the code into any bot, one change has to made each time. Make sure the variable botNum in torqueVoronoi.py is set correctly. 

**Issue of encoder data for feedback**

The encoder data was very messy and thus the usage of encoder data for feedback proved to be challenging. We will now use the VICON data for everything including for computing the angular velocity feedback to the motors.The transformation matrix will then be used to compute bot linear and angular velocity as well as individual wheel velocity.

Since the laptop we are working on is generally on a Dynamics IP always check the match between ROS_IP and the computer IP. The ROS_MASTER_IP in the other bots also has to be updated to match the ip address of the laptop.
To do this take the following steps. 
1. `ifconfig` into the terminal on the laptop. Note down the IP address listed under `wlo1` (Assuming the Wifi is being used to establish connection.) 
2. `printenv | grep ROS` into the terminal and check the ROS_IP and ROS_MASTER_URI environment variables. ROS_IP should match the IP address we saw earlier and ROS_MASTER_URI = http://localhost:11311.
3. If any of this doesn't match open .bashrc and insert the lines - `ROS_MASTER_URI = http://localhost:11311` and `ROS_IP = **IP address from ifconfig**`
4. In each bot connected to this laptop we need to set the environment variables. We have to redo step 3 but with a change in the value being assigned to either of the variables. `ROS_MASTER_URI = http://_IP address of laptop obtained in step 1_:11311` for each bot. 
5. To set the ROS_IP of each bot we need to do an ifconfig in a terminal on each bot and obtain the IP address of the wl01 connection. `ROS_IP = _IP address from ifconfig for that bot_` has to be added to .bashrc on each bot.


