## Overview
Node for managing detections from YOLO node output.

## ROS Published Topics
**/poi_out** (PoseStamped): For sending POI message.  

## ROS Subscribed Topics  
**/detection** (Detections): Output detections from YOLO node.  
**/registered_scan** (PointCloud2): Lidar scan in `map` frame.  
**/camera/camera_info** (CameraInfo): Camera info.  

## Functions
#### compare_pois(poi:PointStamped, r: int, name: str)
Checks if current POIs of type `name` is in range `r` of past POIs in `poi_list` of the same type.  
Returns `True` if no past POIs in range.

#### poi_callback(det_msg: Detections, scan_msg: PointCloud2, info_msg: CameraInfo)
Callback for `/detection /registered_scan /camera/camera_info`.  
Loop through all detections and find corresponding point in pointcloud.  
If not in range of past POIs, append to `poi_list` and publish to `/poi_out`.