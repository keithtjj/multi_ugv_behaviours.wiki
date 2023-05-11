## Overview
Node for managing detections from YOLO node output.

## ROS Published Topics
**/goal_point** (PointStamped): Goal point for FAR.  
**/way_point** (PointStamped): For rebro `/far_way_point` to AEDE.  
**/arrival** (String): For communicating with `killer.py`.  
**/joy** (Joy): For controlling FAR.  
**/refresh_mqtt** (String): To refresh subbed topics (Not in use).

## ROS Subscribed Topics  
**/engaged** (Bool): For communicating with `killer.py`.  
**/poi_in** (PoseStamped): Incoming POI from explorer UGV.
**/far_reach_goal_status** (Bool): Status of navigation from FAR.
**/del_model_in** (String): Name of Gazebo model to delete.
**/toggle_wp** (Bool): Toggle `/far_way_point` rebro.
**/far_way_point** (PointStamped): Waypoint produced by FAR.

## Functions
#### del_model(model: String)
Callback for `/del_model_in`.  
Calls `/gazebo/delete_model` to delete model specified.

#### set_engage(bool: Bool)
Callback for `/engaged`.  
Set `engage = bool.data`.

#### save_poi(msg: PoseStamped)
Callback for `/poi_in`.  
Checks if name matches `poi_focus` and saves as a `PointStamped` to `poi_wp_list`.

#### update_goal_status(msg: Bool)
Callback for `/far_reach_goal_status`.  
When `True`, set `engage = True` and publish name of POI to `/arrival`.

#### tare_mode(tog: Bool)
Callback for `/toggle_wp`.  
Set `tare_mode = tog.data`.

#### wp_rebro(data: PointSamped)
Callback for `/far_way_point`.
Forward messages to `/way_point` when `tare_mode = True`.
