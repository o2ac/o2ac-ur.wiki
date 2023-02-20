# Download the parts

- Camera attachment  
  ![camera-attachment-2](https://user-images.githubusercontent.com/4535737/220077527-40148f17-b6a5-46d9-8851-e40f97809a2f.png)
  - [STL](https://github.com/o2ac/o2ac-ur/blob/main/catkin_ws/src/o2ac_scene_description/meshes/originals/Camera%20Cable%20Fixation%20v2.stl)
  - [STEP](https://github.com/o2ac/o2ac-ur/blob/main/catkin_ws/src/o2ac_scene_description/meshes/originals/Camera%20Cable%20Fixation%20v2.step)
  - [Fusion 360](https://github.com/o2ac/o2ac-ur/blob/fusion360-files/catkin_ws/src/o2ac_scene_description/meshes/originals/Camera%20Cable%20Fixation%20v3.f3z)
- Cable guide  
  ![Screen Shot 2023-02-20 at 19 19 52](https://user-images.githubusercontent.com/4535737/220080959-32b4056f-6ca5-44d3-b1ef-b1b736619a00.png)
  - [STL](https://github.com/o2ac/o2ac-ur/blob/main/catkin_ws/src/o2ac_scene_description/meshes/originals/UR5_G5_PROTECTOR_20190715%20v5.stl)
  - [STEP](https://github.com/o2ac/o2ac-ur/blob/main/catkin_ws/src/o2ac_scene_description/meshes/originals/UR5_G5_PROTECTOR_20190715%20v5.step)
  - [Fusion 360](https://github.com/o2ac/o2ac-ur/blob/fusion360-files/catkin_ws/src/o2ac_scene_description/meshes/originals/UR5_G5_PROTECTOR_20190715%20v5.f3d)

# Attaching cameras 

To attach the cameras and cables, we designed 3D-printed parts.

The cable guide can be used with UR e-series and the camera holder can be used with 2F-85/2F-140 Robotiq grippers.

## Cable guiding

We added cable tie attachment points to a 3D part that replaces the cable protector of the UR e-series:

![cable-guide-ure-flow](https://user-images.githubusercontent.com/4535737/220028146-09e372c0-d833-4ddf-bee0-2a306dbd6ae1.png)

The cable wraps around J6 for safety, to protect the connectors from overload. 

We found it most practical to bundle the cables and attach the bundle with velcro between J2 and J3.

![cable-management](https://user-images.githubusercontent.com/4535737/220029469-2b51c7f4-4519-483d-b19d-bb8f19f97969.png)

## Attaching equipment to Robotiq grippers

Older Robotiq grippers do not come with screw holes to attach. We use the M6 screws that fasten the gripper to its base to attach the part.

![camera-attachment](https://user-images.githubusercontent.com/4535737/220076809-9a8016d9-61fc-413c-aef1-b35b8eb3adc8.png)

The protruding part that holds the camera can be changed to hold other things, such as [diabolo sticks](https://github.com/omron-sinicx/diabolo).