# MMD Camera Export Tool

## Overview

The **MMD Camera Export Tool** is a Blender addon designed to export raw MMD (MikuMikuDance) camera animations from Blender 4.5.3 LTS.

## Repository

The plugin is available at:

**https://github.com/jayd00/MMD_camera_fbx_tool**

## What is it?

This tool allows you to export MMD camera animations in two formats:

- **FBX Format**: Exports detailed camera animation with full interpolation
- **JSON Format**: Exports only keyframe data from the timeline

## Compatibility

- **Blender Version**: 4.5.3 LTS or higher
- **Camera Type**: Raw MMD cameras (parent-child rig structure)

## Installation

1. Download the addon from the repository
2. Install via Blender: `Edit` → `Preferences` → `Add-ons` → `Install...`
3. Enable "Animation: MMD Camera Export Tool"
4. Access from the 3D Viewport sidebar (press `N`)

## Usage

### FBX Export (Detailed Animation)
1. Select your MMD camera object
2. Open MMD Camera Export panel
3. Click **Export FBX**
4. Configure options (or use defaults)
5. Save file

### JSON Export (Keyframes Only)
1. Select your MMD camera object
2. Open MMD Camera Export panel
3. Click **Export** under JSON section
4. Save file

## Features

- Simple sidebar UI panel
- Automatic animation range detection
- Customizable FBX export options (resample, bake step, simplify)
- Lightweight JSON output with camera and target positions
- FOV and roll data included in JSON

## Author

Created by **J16D**

## Links

- Repository: https://github.com/jayd00/MMD_camera_fbx_tool
- Issues & Support: https://github.com/jayd00/MMD_camera_fbx_tool/issues

---

*For detailed documentation, installation instructions, and tutorials, visit the repository.*
