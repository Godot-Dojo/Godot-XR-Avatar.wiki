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
    +get_ground_velocity() Vector2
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
