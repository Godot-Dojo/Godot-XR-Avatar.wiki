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
  - hand meshes
  - drive spine()
  }

  class AvatarHumanoidXRHandBase {
  - OpenXRHand instances
  - sync skeleton()
  }

  AvatarBase <|-- AvatarHumanoidBase
  AvatarHumanoidBase <|-- AvatarHumanoidXRHandBase 
  AvatarBase <|-- DragonHead
  AvatarBase <|-- WheeledRobot
  AvatarHumanoidBase <|-- BasicMale
  AvatarHumanoidBase <|-- BasicFemale
  AvatarHumanoidBase <|-- Sophia
  AvatarHumanoidXRHandBase <|-- RiggedAvatarOpenXR
  AvatarHumanoidXRHandBase <|-- RiggedAvatarHumanoid
```