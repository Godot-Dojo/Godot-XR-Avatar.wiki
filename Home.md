Welcome to the Godot-XR-Avatar wiki!

This Wiki contains technical and user information on the Godot XR Avatar addon.

Once the project gets more stable this information will probably be migrated to a
Github Pages site/.

# Introduction

The Godot-XR-Avatar project is intended to provide avatar support for Godot XR applications.

While Godot-XR-Avatar will integrate well with [Godot-XR-Tools](https://github.com/GodotVR/godot-xr-tools),
it is still usable from a basic Godot XR Rig.

# Installation

The Godot-XR-Avatar addon is intended to be published on the [Godot Asset Library](https://godotengine.org/asset-library/asset),
but can also be downloaded from the Github site via the [Releases](https://github.com/Godot-Dojo/Godot-XR-MP/releases) or from
experimental builds in the CI [Actions](https://github.com/Godot-Dojo/Godot-XR-MP/actions/workflows/build-on-push.yml).

The addon must be installed to the `addons/godot-xr-avatar` subfolder of the project. Note that the repository contains this
folder and you should copy that folder over to your project. If you're downloading this add on from the asset library make
sure to only add this subfolder to your project!

# XR Tools Integration
The following shows a basic Godot-XR-Tools setup with Avatar support:

![image](https://github.com/Godot-Dojo/Godot-XR-MP/assets/1863707/6265d2fd-3484-4ea6-9ac1-1d2e3f41f041)

The scene contains:
1. A basic XR Rig - XROrigin3D / XRCamera3D / XRController3Ds
2. "PlayerBody" from Godot-XR-Tools to provide physics body and movement
3. "PlayerBodyAvatar" from Godot-XR-Avatar to drive an avatar from a PlayerBody and XR Rig
4. "WheeledRobotAvatar" demo avatar from Godot-XR-Avatar
5. "StartXR" from Godot-XR-Tools to start the XR system
