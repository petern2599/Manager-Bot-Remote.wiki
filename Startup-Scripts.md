# Description:
The following are typed into the command line in the terminal console.

## Basic Startup
1. First head into the main workspace with the code, for example:
`cd ros2_ws`
2. Next launch the startup launch file
`ros2 launch inventory_management_bringup startup.launch.py`

This starts the "Robot Caller Server" which is used to locate an available robot to be an escort for the user. It will identify an available waiting area and command the robot to navigate over to that location. Additionally, it will isolate the send a list of aisles the robot will have to visit to locate the desired items.

This also starts the "Inventory Validator Node" which subscribes to a topic with the DetectedLabels message type of the labels detected through the camera. It will return a message to indicate whether it is recognized in the PostgreSQL database and if the item is past its estimated checkout time.