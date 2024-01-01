# Overview

XR Nodes and Rigs are exposing player inputs into a scene, and are not suitable for synchronization across a network. As such keeping the avatars separate from the rigs has the following benefits:
- Multiplayer games don't have to worry about duplicating XR Nodes
- The player can easily switch avatars without recreating the XR nodes


# Data Flow

```mermaid
flowchart LR
    subgraph local [Local]
        A["XR Rig"]
        B["Avatar<br>(authority)"]
    end
    subgraph remote [Remote]
        direction TB
        C["Avatar<br>(copy)"]
        D["Avatar<br>(copy)"]
    end

    A -- Input --> B
    B -- Sync --> C
    B -- Sync --> D
```

## XR Rig

Player input comes in through the nodes of the XR Rig:
- [XRCamera3D](https://docs.godotengine.org/en/stable/classes/class_xrcamera3d.html) for the head position
- [XRController3D](https://docs.godotengine.org/en/stable/classes/class_xrcontroller3d.html#class-xrcontroller3d) for the hand positions
- [OpenXRHand](https://docs.godotengine.org/en/stable/classes/class_openxrhand.html) for the finger bone positions
- [PlayerBody](https://godotvr.github.io/godot-xr-tools/docs/player_body) for the ground movement velocity

## Input Data

The player input is fed to the avatar based on what information is available from the rig, and what information the avatar can accept.

All avatars accept the following input data:
- Global Transform (position/rotation of the avatar)
- Head Target (position/rotation of the players head)
- Left Hand Target (position/rotation of the players left hand)
- Right Hand Target (position/rotation of the players right hand)
- Ground Control (ground movement velocity requested by the player)

Some avatars may accept other information such as:
- Access to the XRController nodes to read grip/trigger/touch inputs
- Access to the OpenXRHand nodes to read skeleton information

## Avatar (authority)

The avatar receives the input data from the XR Rig and updates the avatars nodes and skeleton in response. In most cases 
this may happen automatically in response to active SkeletonIK3D drivers updating the skeleton from the target nodes.

## Sync Data

All avatars come with a [MultiplayerSynchronizer](https://docs.godotengine.org/en/stable/classes/class_multiplayersynchronizer.html) 
which by default shares the standard input data with avatar copies over the network:
- Global Transform (position/rotation of the avatar)
- Head Target (position/rotation of the players head)
- Left Hand Target (position/rotation of the players left hand)
- Right Hand Target (position/rotation of the players right hand)
- Ground Control (ground movement velocity requested by the player)

Extended avatars are free to add more synchronization entries, or to generate their own RPC messages - for example to synchronize the entire
avatar skeleton over the network if necessary.

## Avatar (copy)

The avatar copy will receive its standard input data from the
[MultiplayerSynchronizer](https://docs.godotengine.org/en/stable/classes/class_multiplayersynchronizer.html)
rather than from the XR Rig; however in most cases the avatar will not care and instead can just update the 
avatar nodes and skeleton as if it were the authority.

Advanced avatars may use skeleton-synchronization where the authority can read OpenXRHand data to generate
skeleton information. In that case the copies want to bypass all standard skeleton updates done from 
target nodes, and instead just update from the skeleton synchronization data.
