## Overview
Overall node for background tasks in explorer UGV. Previously used to save data to bags, hence the name.  
## ROS Published Topics
**/way_point**: For sending waypoints to AEDE.  
**/poi_out**: For sending POI test message.  
**/refresh_mqtt**: To refresh subbed topics. (Not in use)   
## ROS Subscribed Topics  
**/tare_way_point**: Waypoint output by TARE.  
**/state_estimation**: Odometry of robot.  
**/toggle_wp**: To turn on and off `/tare_way_point` rebro.  
**`/del_model_in**: Name of Gazebo model to delete.
## Functions
To be filled in.