# Oculus Keypoint Retargeting and Calibration
Holo-Dex uses 4 out of the 5 fingers that can be tracked by the Oculus Hand Tracking API. We ignore the pinky in this case. We use joint-wise retargeting for the index, middle and ring fingers and finger-tip retargeting for the thumb. 

## Joint Retargeting in the Index, Middle and Ring fingers
Each finger is considered a separate kinematic chain and the joint angles are computed by measuring the angle between two consecutive bones in the chain.

The translatory angles are calculated between the following for each finger:
1. Metacarpal -> Proximal Phalanges
2. Proximal Phalanges -> Middle Phalanges
3. Middle Phalanges -> Distal Phalanges

We make use of the formula `theta = arccos(inner_product(bone_vector_1, bone_vector_2)/norm)` which is implemented in [`AllegroJointControl.calculate_finger_angles`](https://github.com/NYU-robot-learning/Holo-Bot/blob/7bbc936201b68df1086cc4e3ed3a5d309e91a802/holobot/utils/vectorops.py#L31). This is applied on following joints in the fingers (0 indexed): 
1. Index - 1, 2, 3
2. Middle - 5, 6, 7
3. Ring - 9, 10, 11

The rotation at base of the chain (knuckles) for joints 0, 4 and 8 can be calculated by measuring the slope between the vector connecting the knuckle and fingertip and the metacarpal. This is calculated using the function: [`AllegroJointControl.calculate_finger_rotation`](https://github.com/NYU-robot-learning/Holo-Bot/blob/main/holobot/robot/allegro/allegro_retargeters.py#L76)

These fingers do not need any calibration, since the calculated angles can be directly applied on the Allegro Hand.

## Joint Retargeting and Calibration in the Thumb finger
The morphology of the human thumb is different from the Allegro Hand's thumb finger. Also, the thumb's range of motion is skewed and not a regular polygon. To tackle these issues, we create a calibrated 3D space in the human hand frame for the thumb and Allegro Hand and perform a perspective transformation to retarget the robot's finger in real-time. The calibration procedure for the human hand can be found in [robot_operators.OculusThumbBoundCalibrator](https://github.com/SridharPandian/Holo-Dex/blob/main/holodex/components/robot_operators/calibrators.py#L122), where we register 8 3D coordinates in real time. The corresponding Allegro Hand coordinates are extracted separately by moving the Allegro Hand in gravity compensation mode. 

We them make use of OpenCV's [`perspective_transformation`](https://github.com/SridharPandian/Holo-Dex/blob/3a5c201124cd6a26b13cbdac5982640fd0607646/holodex/utils/vec_ops.py#L24) to compute the coerresponding `(x, y)` in the robot frame from the human hand frame. The full implementation of this transformation can be found at [`AllegroKDLControl.thumb_motion_3D`](https://github.com/SridharPandian/Holo-Dex/blob/main/holodex/robot/allegro_kdl_controller.py#L179). We them make use of an [`inverse kinematics solver`](https://github.com/SridharPandian/Holo-Dex/blob/main/holodex/robot/allegro_kdl.py#L51) which takes in the end effector position of the thumb finger's chain and calculates joint angles 12, 13, 14, 15.