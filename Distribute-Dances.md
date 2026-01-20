# Distribute Your Own Dances

This guide explains how to create and distribute custom dance animations for Dance Loader.

## Required Files for Each Dance

To create a distributable dance animation package, you need the following files:

### 1. Animation File (`.ifp`)

- **Format:** IFP (Animation Package)
- **Location:** `modloader\Dance Loader by J16D\`
- **Naming:** Use a short, unique identifier (e.g., `mydance.ifp`)
- **Content:** Contains the character animation keyframes

### 2. Audio File (`.mp3`)

- **Format:** MP3
- **Location:** `CLEO\DanceLoader[fs][mem]\.dances\[YourDanceFolder]\`
- **Naming:** Descriptive name (e.g., `MyDance.mp3`)
- **Content:** The music track for the dance

### 3. Camera File(s) (`.json`)

- **Format:** JSON
- **Location:** `CLEO\DanceLoader[fs][mem]\.dances\[YourDanceFolder]\`
- **Naming:** Prefix with "Cam" or "cam" (e.g., `CamMyDance.json`, `CamMyDance_1.json`)
- **Content:** Camera movement keyframes with timing data
- **Multiple Cameras:** You can include 1-10 camera files per animation

**Camera JSON Structure:**
```json
[
  { "t": 0.000, "x": -0.006, "y": 2.498, "z": 0.383, "tx": -0.006, "ty": -0.004, "tz": 0.383, "roll": 0.000, "fov": 50.793 },
  { "t": 0.100, "x": -0.006, "y": 2.512, "z": 0.383, "tx": -0.006, "ty": -0.004, "tz": 0.383, "roll": 0.000, "fov": 50.793 },
  { "t": 0.200, "x": -0.006, "y": 2.525, "z": 0.380, "tx": -0.006, "ty": -0.004, "tz": 0.380, "roll": 0.000, "fov": 50.793 },
  { "t": 0.500, "x": -0.006, "y": 2.566, "z": 0.371, "tx": -0.006, "ty": -0.004, "tz": 0.371, "roll": 0.000, "fov": 50.793 }
]
```

**Keyframe Properties:**

- `t` - Time in seconds from animation start
- `x`, `y`, `z` - Camera position relative to player
- `tx`, `ty`, `tz` - Camera look-at target position relative to player
- `roll` - Camera roll rotation in degrees
- `fov` - Field of view

### 4. Configuration File (`.ini`)

- **Format:** INI
- **Location:** `CLEO\DanceLoader[fs][mem]\.dances\[YourDanceFolder]\`
- **Naming:** Match your dance name (e.g., `MyDance.ini`)

**Configuration Template:**
```ini
; Animation Configuration for MyDance
[MyDance]
DelayMs=0
FrameSkipThreshold=0
CameraX=0
CameraY=0
CameraZ=0
FovOffset=0
SelectedCamera=CamMyDance.json
UseFixedCamera=0
FixedCamX=0
FixedCamY=5
FixedCamZ=0.3
FixedCamFOV=45
BezierPreset=CINEMATIC
Category=K-Pop
```

**Configuration Properties:**

- `DelayMs` - Delay in milliseconds before animation starts
- `FrameSkipThreshold` - Frame skip threshold for performance adjustment
- `CameraX`, `CameraY`, `CameraZ` - Camera position offset adjustments
- `FovOffset` - Field of view offset adjustment
- `SelectedCamera` - Default camera JSON filename
- `UseFixedCamera` - Use fixed camera mode (0 = disabled, 1 = enabled)
- `FixedCamX`, `FixedCamY`, `FixedCamZ` - Fixed camera position coordinates
- `FixedCamFOV` - Fixed camera field of view
- `BezierPreset` - Camera interpolation preset (e.g., CINEMATIC, LINEAR, SMOOTH)
- `Category` - Animation category (K-Pop, Shorts, etc.)

## Adding Your Dance to anims.json

Edit `CLEO\DanceLoader[fs][mem]\anims.json` and add your animation entry:

```json
{
  "id": 11,
  "name": "MyDance",
  "displayName": "My Dance - Artist Name",
  "folder": "MyDance",
  "animPackage": "mydance",
  "animName": "dance_anim",
  "audioFile": "MyDance.mp3",
  "cameraFiles": ["CamMyDance.json", "CamMyDance_1.json"],
  "configFile": "MyDance.ini"
}
```

**Field Descriptions:**

- `id` - Unique numeric identifier (must be different from all existing IDs)
- `name` - Internal name (must match folder name exactly)
- `displayName` - Name displayed in the menu (can include artist info)
- `folder` - Folder name under `.dances\` directory
- `animPackage` - Name of the IFP package file (without .ifp extension)
- `animName` - Animation name within the IFP package
- `audioFile` - MP3 filename
- `cameraFiles` - Array of all camera JSON files (list all available cameras)
- `configFile` - Configuration INI filename

## Step-by-Step Creation Process

### Step 1: Create Animation IFP

1. Use your preferred IFP editor (e.g., 3dsMax)
2. Create or import your animation keyframes
3. Save as `[shortname].ifp` (e.g., `mydance.ifp`)
4. Place in `modloader\Dance Loader by J16D\`

### Step 2: Prepare Audio

1. Convert or obtain your music in MP3 format
2. Name it descriptively (e.g., `MyDance.mp3`)
3. Test audio sync timing with your animation

### Step 3: Create Camera Animation

1. Create a new JSON file (I will provide some tools to export the camera from Blender and 3ds Max.)
2. If necessary, match your animation's key with camera
5. Export Camera file in JSON.

### Step 4: Create Configuration File

1. Copy the configuration template above
2. Save as `YourDanceName.ini`
3. Set default values for delays, offsets, etc
4. Adjust based on your animation's specific needs

### Step 5: Organize Files

Create your dance folder structure:

```
.dances/
└── MyDance/
    ├── MyDance.mp3
    ├── CamMyDance.json
    ├── CamMyDance_1.json
    └── MyDance.ini
```

### Step 6: Register in anims.json

1. Open `anims.json`
2. Add your entry to the `animations` array
3. Ensure the `id` is unique
4. Verify all file names match exactly (case-sensitive)
5. Save the file

### Step 7: Test Your Dance

1. Launch GTA San Andreas
2. Open Dance Loader menu (F4)
3. Select your animation from the list
4. Click PLAY and verify:
   - Animation plays correctly
   - Music is synchronized
   - Camera moves as expected
   - No errors occur

## Distribution Package

When distributing your dance to others, include:

### Required Files:

```
YourDance_Package/
├── README.txt (installation instructions)
├── modloader/
│   └── Dance Loader by J16D/
│       └── mydance.ifp
└── CLEO/
    └── DanceLoader[fs][mem]/
        └── .dances/
            └── MyDance/
                ├── MyDance.mp3
                ├── CamMyDance.json
                ├── CamMyDance_1.json (optional)
                └── MyDance.ini
```

### JSON Entry Text File:

Include a text file with the JSON entry users need to add to `anims.json`:

**MyDance_AnimsEntry.txt:**

```json
{
  "id": 11,
  "name": "MyDance",
  "displayName": "My Dance - Artist Name",
  "folder": "MyDance",
  "animPackage": "mydance",
  "animName": "dance_anim",
  "audioFile": "MyDance.mp3",
  "cameraFiles": ["CamMyDance.json", "CamMyDance_1.json"],
  "configFile": "MyDance.ini"
}
```

### Installation Instructions:

**README.txt template:**

```
INSTALLATION INSTRUCTIONS FOR [Your Dance Name]
==============================================

1. Make sure you have Dance Loader by J16D installed

2. Copy the contents of this package to your GTA San Andreas directory:
   - mydance.ifp goes to: modloader\Dance Loader by J16D\
   - MyDance folder goes to: CLEO\DanceLoader[fs][mem]\.dances\

3. Open: CLEO\DanceLoader[fs][mem]\anims.json

4. Add the following entry to the "animations" array:
   [Paste the JSON entry from MyDance_AnimsEntry.txt]

5. Save anims.json

6. Launch the game and press F4 to see your new dance!

CREDITS:
- Animation: [Your Name]
- Music: [Artist Name]
- Camera: [Your Name]

For Dance Loader by J16D:
YouTube: https://www.youtube.com/j16d
Patreon: https://www.patreon.com/c/J16D
```

## Community Sharing

Share your creations with the community:

1. Upload to GTA modding sites (GTAInside, GTAForums, etc.)
2. Share on social media with #DanceLoaderGTA
3. Credit J16D and link to the original Dance Loader
4. Consider sharing your camera work techniques

## Support

If you encounter issues creating or distributing dances:

- Check the [How to Use](How-to-Use) guide for feature details
- Review existing dance folders for reference
- Visit J16D's [YouTube channel](https://www.youtube.com/j16d) for tutorials
- Support the project on [Patreon](https://www.patreon.com/c/J16D)
