# Goals

The design goals of the Godot-XR-Avatar project are as follows:
* Support extending to different types of XR toolkits, including:
  - Basic XR Rig
  - Godot-XR-Tools Rig
* Support extending to different types of avatar control, including:
  - Primitive models
  - Non-humanoid models
  - Humanoid models with basic hands
  - Humanoid models with tracked hands (future)
* Support synchronizing avatars over a network


# Overview

The Godot-XR-Avatar project consists of:
- Avatar Scripts (to drive avatar models)
- Avatar Driver Scripts (to drive avatars from XR Rigs)
- Demo Avatars

Avatars are kept separate from XR Rigs for:
- Ease of swapping avatars
- Ease of avatar network synchronization


# Scripts

The following class diagram describes the hierarchy of scripts

```mermaid
classDiagram
  class XRAvatarDriver {
    +avatar : XRAvatarBase
    +get_origin() XROrigin3D
    +get_camera() XRCamera3D
    +get_left_controller() XRController3D
    +get_right_controller() XRController3D
    +get_left_hand() OpenXRHand
    +get_right_hand() OpenXRHand
    +is_on_ground() bool
    +get_ground_control() Vector2
  }

  XRAvatarDriver <|-- XRAvatarDriverXRBasic 
  class XRAvatarDriverXRBasic {
  }

  XRAvatarDriver <|-- XRAvatarDriverXRTools 
  class XRAvatarDriverXRTools {
  }

  class XRAvatarBase {
    +rig : Node3D
    +face_meshes : Array[MeshInstance3D]
    +auto_start_ik : Array[SkeletonIK3D]
    +set_driver(XRAvatarDriver driver)
    +set_visibility_for(int peer, bool visible)
  }

  XRAvatarBase <|-- XRAvatarHumanoidBase 
  class XRAvatarHumanoidBase {
    +height_pelvis : float
    +height_head : float
  }

  XRAvatarHumanoidBase <|-- XRAvatarHumanoidLocalHands 
  class XRAvatarHumanoidLocalHands {
    +hand_meshes : Array[MeshInstance3D]
  }

  XRAvatarHumanoidBase <|-- XRAvatarHumanoidTrackedHands 
  class XRAvatarHumanoidTrackedHands {
    +skeleton_rig : SkeletonRig
  }
```


## Avatar Driver Scripts

### XRAvatarDriver

This is the base Node/script for all avatar drivers, and is intended to be a child of the XROrigin3D node.
It has the following public elements:
| Element | Description |
| :--- | :------------ |
| `avatar` | Public property used to specify which avatar is being driven.<br> Changing this property switches control to a different avatar. |
| `get_origin()` | Method to get the XROgigin3D node of the controlling rig. |
| `get_camera()` | Method to get the XRCamera3D node of the controlling rig. |
| `get_left_controller()` | Method to get the left XRController3D of the controlling rig. |
| `get_right_controller()` | Method to get the right XRController3D of the controlling rig. |
| `get_left_hand()` | Method to get the left OpenXRHand of the controlling rig. |
| `get_right_hand()` | Method to get the right OpenXRHand of the controlling rig. |
| `is_on_ground()` | Method to test if the controlling rig is on the ground. |
| `get_ground_control()` | Method to get the controlling rigs ground control (walk/run) velocity. |

The ground control velocity is mainly used to animate legs, and so should report when the player is physically walking around, or walking via controller input; but should not report unintended movement such as sliding on ice.


### XRAvatarDriverXRBasic

This Node/script is intended to be added to basic XR Rigs consisting of:
- XROrigin3D
- XRCamera3D
- XRController3D (left & right)
- Optional OpenXRHand (left & right)

This driver simply uses the global player movement to infer ground control as there is no XR toolkit to consult about intended vs unintended motion.


### XRAvatarDriverXRTools

This Node/script is intended to be added to Godot-XR-Tools rigs with an XRToolsPlayerBody. The driver uses the XRToolsPlayerBody to provide the ground control information.


## Avatar Scripts

## XRAvatarBase

This is the base Node3D/script for controlling all avatars and is intended to have the following child nodes:
- Head Marker3D (tracks the controlling XR Rig head transform)
- LeftHand Marker3D (tracks the left XRController3D "aim pose")
- RightHand Marker3D (tracks the right XRController3D "aim pose")