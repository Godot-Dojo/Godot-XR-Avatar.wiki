# Avatar Type Inheritance

The following diagram shows the different types of avatars and how they are inherited:

```mermaid
classDiagram
  class AvatarBase {
  - XR Rig
  - auto-start IKs
  - face meshes
  - sync positions()
  }

  class AvatarHumanoidBase {
  - player height
  - pelvis height
  - drive spine()
  }

  class AvatarHumanoidLocalHands {
  - hand meshes
  }

  class AvatarHumanoidXRHandBase {
  - OpenXRHand instances
  - sync skeleton()
  }

  AvatarBase <|-- AvatarHumanoidBase
  AvatarHumanoidBase <|-- AvatarHumanoidLocalHands 
  AvatarHumanoidBase <|-- AvatarHumanoidXRHandBase 
  AvatarBase <|-- DragonHead
  AvatarBase <|-- WheeledRobot
  AvatarHumanoidLocalHands <|-- BasicMale
  AvatarHumanoidLocalHands <|-- BasicFemale
  AvatarHumanoidLocalHands <|-- Sophia
  AvatarHumanoidXRHandBase <|-- RiggedAvatarOpenXR
  AvatarHumanoidXRHandBase <|-- RiggedAvatarHumanoid
```