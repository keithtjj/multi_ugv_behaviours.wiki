## Overview
Overall node for background tasks in explorer UGV. Previously used to save data to bags, hence the name.  
## ROS Published Topics
**/way_point**: For sending waypoints to AEDE.  
**/poi_out**: For sending POI test message.  

## ROS Subscribed Topics  
**/tare_way_point**: Waypoint output by TARE.  
**/toggle_wp**: To turn on and off `/tare_way_point` rebro.  
**/del_model_in**: Name of Gazebo model to delete.  

## Functions
#### del_model(model:str)
Callback for `/del_model_in`.  
Calls Gazebo service to delete model named `model`.  
#### wp_rebro(data:PointStamped)
Callback for `/tare_way_point`.  
Rebro to `/way_point` when `tare_mode = True`.  
#### tare_switch(tog:Bool)
Callback for `/toggle_wp`.  
Set `tare_mode = tog.data`.