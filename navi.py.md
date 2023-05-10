## Overview
Node for managing detections from YOLO node output.

## ROS Published Topics
**/goal_point**: Goal point for FAR.  
**/way_point**: For rebro `/far_way_point` to AEDE.  
**/arrival**: For communicating with `killer.py`.  
**/joy**: For controlling FAR.  
**/refresh_mqtt**: To refresh subbed topics (Not in use).

## ROS Subscribed Topics  
**/engaged**: For communicating with `killer.py`.  
**/poi_in**: Incoming POI from explorer UGV.
**/far_reach_goal_status**: Status of navigation from FAR.
**/del_model_in**: 
**/toggle_wp**:
**/far_way_point**:

## Functions
#### compare_pose(r: int, name: str)
