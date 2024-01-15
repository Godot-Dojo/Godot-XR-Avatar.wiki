# Tracking Availability

The following shows the type of tracking data available in different situations:

| Tracker / Pose | Oculus PC | Oculus PC + SteamVR | Quest Hand Tracking |
| :---- | :---: | :---: | :---: |
| head / default | Yes | Yes | Yes |
| left_hand / default | Yes | Yes | Yes |
| left_hand / aim | Yes | Yes | Yes |
| left_hand / grip | Yes | Yes | Yes |
| left_hand / palm_pose | Yes | Yes | - |
| left_hand / skeleton | - | Yes | Yes |
| right_hand / default | Yes | Yes | Yes |
| right_hand / aim | Yes | Yes | Yes |
| right_hand / grip | Yes | Yes | Yes |
| right_hand / palm_pose | Yes | Yes | - |
| right_hand / skeleton | - | Yes | Yes |

# Aim and Grip Poses

![image](https://github.com/Godot-Dojo/Godot-XR-MP/assets/1863707/95937e6a-5374-4720-a37c-19e7be057e92)

Aim Pose:
- Position (tracked): Platform-specific
- Position (controller): At front-most tip of controller
- Y+ = up
- X+ = right
- Z- = forwards

Grip Pose:
- Position (tracked): Palm centroid with closed fist at surface of palm
- Position (controller): Inside controller corresponding to Palm centroid
- X+ = right (normal to palm surface)
- Z- = up along grip centroid 
- Y = X cross Z (nothing physically related)

# Palm Pose

![image](https://github.com/Godot-Dojo/Godot-XR-MP/assets/1863707/f7f80902-65df-4f27-aa69-a1a1cf72a2e1)

- Position (tracked or controller): Palm centroid at surface of palm
- Y+ = up
- X+ = right (normal to palm surface)
- Z- = forwards
