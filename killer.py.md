## Overview
Node for engaging targets detected by exploring UGV running `hunter.py`.

## ROS Published Topics
**/cmd_vel** (TwistStamped): Velocity commands for UGV.  
**/engage** (Bool): For communicating with `navi.py`.  
**/del_model_out** (String): Name of Gazebo model to delete.

## ROS Subscribed Topics  
**/arrival** (String): For communicating with `navi.py`.  
**/state_estimation** (Odometry): Odometry of robot.  
**/detection** (Detections): Output detections from YOLO node.

## Functions
#### get_pose(data: Odometry)
Callback for `/state_estimation` subscriber.  
Saves UGV pose to `current_pose`.

#### arrived(target: String)
Callback for `/arrival`subscriber.    
Sets `arrival = True` and `poi_type = target.data`

#### process_detects(detects: Detections)
Loops through detections in `detects`.    
If name matches `poi_type`, execute corresponding behaviour.  
Set `arrival = False` and publish `/engage` once done.

#### del_model_sel(m: String)
Determine which Gazebo model to delete based on `current_pose`.
