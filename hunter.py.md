## Overview
Node for managing detections from YOLO node output.

## ROS Published Topics
**/poi_out** (PoseStamped): For sending POI message.  

## ROS Subscribed Topics  
**/state_estimation** (Odometry): Odometry of robot.  
**/detection** (Detections): Output detections from YOLO node.

## Functions
#### compare_pose(r: int, name: str)
Checks if current POIs of type `name` is in range `r` of past POIs in `poi_list` of the same type.  
Returns `True` if no past POIs in range

#### process_detects(detects: Detections)
Loops through detections in `detects`.  
If `compare_pose` returns `True`, append to `poi_list` and publish on `/poi_out`.