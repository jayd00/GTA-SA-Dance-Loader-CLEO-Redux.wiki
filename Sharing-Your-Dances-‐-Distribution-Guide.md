## 📦 What to Share

When sharing your custom dance, you need to package **4 essential components**:

### 1. Dance Folder
The complete folder from `.dances/`:
```
MyDance/
├── camera.json          # Camera movement data
└── audio.mp3           # Music file
```

### 2. Animation File
The IFP file:
```
mydance.ifp             # Character animation
```

### 3. JSON Configuration Entry
Your dance entry from `animations.json`:
```json
{
  "id": 5,
  "name": "MyDance",
  "displayName": "My Dance - Artist Name",
  "folder": "MyDance",
  "animPackage": "mydance",
  "animName": "dance_anim",
  "cameraFile": "camera.json",
  "audioFile": "audio.mp3"
}
```

### 4. Installation Instructions
A README file explaining how to install your dance.

## 📁 Package Structure

Create a distribution package with this structure:

```
MyDance_Package/
├── .dances/
│   └── MyDance/
│       ├── camera.json
│       └── audio.mp3
├── modloader/
│   └── Dance_Loader/
│       └── mydance.ifp
├── animations_entry.json      # Your JSON entry
├── README.txt                 # Installation guide
└── SETTINGS.txt              # Recommended settings (optional)
```

## 📝 Step-by-Step Packaging

### Step 1: Copy Dance Files

1. **Copy your dance folder:**
   - Source: `CLEO/Dance_Loader[fs][mem]/.dances/MyDance/`
   - Destination: `MyDance_Package/.dances/MyDance/`

2. **Copy IFP animation:**
   - Source: `modloader/Dance_Loader/mydance.ifp`
   - Destination: `MyDance_Package/modloader/Dance_Loader/mydance.ifp`

### Step 2: Extract JSON Entry

From your `animations.json`, copy your dance entry to a new file:

**animations_entry.json:**
```json
{
  "id": 5,
  "name": "MyDance",
  "displayName": "My Dance - Artist Name",
  "folder": "MyDance",
  "animPackage": "mydance",
  "animName": "dance_anim",
  "cameraFile": "camera.json",
  "audioFile": "audio.mp3"
}
```

**Important notes for recipients:**
- They need to change `"id"` to a unique number not already in use
- The ID must not conflict with existing dances

### Step 3: Create README

Create a `README.txt` file with installation instructions:

```text
===============================================
  MY DANCE - Installation Instructions
===============================================

DANCE INFO:
-----------
Name: My Dance
Artist: Artist Name
Duration: 3:45
Type: K-Pop / Pop / Jazz / etc.

REQUIREMENTS:
-------------
- GTA San Andreas
- CLEO Redux installed
- ImGuiRedux plugin
- Dance Loader by J16D

INSTALLATION:
-------------
1. Copy the "MyDance" folder to:
   CLEO/Dance_Loader[fs][mem]/.dances/

2. Copy "mydance.ifp" to:
   modloader/Dance_Loader/

3. Open "animations.json" in a text editor

4. Add this entry to the "animations" array:
   (Copy from animations_entry.json)
   
   IMPORTANT: Change the "id" value to a unique number!
   
5. Save animations.json

6. Add settings to userConfig.ini:
   Open userConfig.ini and add at the end:
   
   [MyDance]
   DelayMs=450
   CameraX=0.0
   CameraY=0.0
   CameraZ=0.1
   FovOffset=-2.0
   
   Note: Section name [MyDance] must match the "name"
   field in animations.json!

7. Restart GTA San Andreas

8. Press F4 in-game and select "My Dance"!

RECOMMENDED SETTINGS:
---------------------
(See SETTINGS.txt for optimal configuration)

TROUBLESHOOTING:
----------------
- If dance doesn't appear: Check JSON syntax
- If animation won't play: Verify IFP file location
- If camera is off: Try recommended settings below

CREDITS:
--------
Dance Creator: YourName
Animation: Animator Name
Camera Work: Camera Artist Name
Dance Loader by J16D

CONTACT:
--------
Website: yourwebsite.com
Discord: YourDiscord#1234
YouTube: YourChannel

===============================================
```

### Step 4: Add Settings File (Optional)

If your dance needs specific settings, create `SETTINGS.txt`:

```text
===============================================
  MY DANCE - Recommended Settings
===============================================

These settings provide the best experience.
Apply them in-game via the Settings window.

ANIMATION SETTINGS:
-------------------
Start Delay: 480 ms

Camera Offset:
  X: -0.05  (slightly left)
  Y: 0.0    (no change)
  Z: 0.1    (slightly up)

FOV Offset: 25  (zoom out a bit)

HOW TO APPLY IN-GAME:
---------------------
1. Open Dance Loader menu (F4)
2. Select "My Dance"
3. Click the arrow (→) button
4. Enter the values above
5. Click "Apply"

MANUAL INSTALLATION (userConfig.ini):
--------------------------------------
If you prefer to add settings manually:

1. Open: CLEO/Dance_Loader[fs][mem]/userConfig.ini
2. Add this section at the end of the file:

[MyDance]
DelayMs=480
CameraX=-0.05
CameraY=0.0
CameraZ=0.1
FovOffset=25

3. Save the file
4. Restart GTA San Andreas

NOTE: Section name [MyDance] must match the "name" 
field in animations.json exactly!

===============================================
```

### Step 5: Add Preview/Info File (Optional)

Create an `INFO.txt` with details:

```text
===============================================
  MY DANCE - Information
===============================================

ABOUT THIS DANCE:
-----------------
This is a [description of the dance style, difficulty,
notable moves, or special features].

CREDITS & SOURCES:
------------------
Original Performance: [Artist/Group Name]
Song: [Song Title]
Release Date: [Date]
Dance Loader by J16D

ANIMATION DETAILS:
------------------
Total Frames: 1200
Duration: 3:45
Frame Rate: 30 FPS
Animation Tools: [Software used]

CAMERA WORK:
------------
Total Camera Keyframes: 150
Camera Style: Dynamic/Static/Cinematic

FILE DETAILS:
-------------
IFP Size: 4.5 MB
JSON Frames: 180

KNOWN ISSUES:
-------------
- Camera may clip through walls in tight spaces
- Best played in open areas
- May need FOV adjustment on ultrawide monitors

CHANGELOG:
----------
v1.0 (2024-12-14) - Initial release
v1.1 (2024-12-15) - Fixed camera clipping
v1.2 (2024-12-16) - Adjusted timing sync

===============================================
```

## File Naming Convention

Use clear, descriptive names:
```
✅ MyDance_v1.0_by_YourName.zip
✅ GangnamStyle_Dance_v2.1.7z
✅ Dynamite_BTS_Dance_Pack.zip

❌ dance.zip
❌ new_dance_final_FINAL_v2.zip
❌ download_this.zip
```

### Upload Checklist

Before uploading:
- ✅ Test installation on clean game
- ✅ Verify all files are included
- ✅ Check file integrity (no corruption)
- ✅ Write clear description
- ✅ Include preview images/video
- ✅ List requirements clearly
- ✅ Provide changelog
- ✅ Add contact information

## 📄 License & Credits

### Credit Template

```text
===============================================
  CREDITS
===============================================

DANCE CREATION:
---------------
Created by: YourName
Date: December 2024
Version: 1.0

ORIGINAL CONTENT:
-----------------
Choreography: [Choreographer Name]
Performance: [Artist/Group]
Song: "[Song Title]" by [Artist]

TECHNICAL:
----------
Animation: [Animator Name or "Self"]
Motion Capture: [Yes/No]
Camera Work: [Camera Artist or "Self"]
Audio Editing: [Editor or "None"]

TOOLS USED:
-----------
- IFP Tool
- Camera Editor
- [Any other tools]

SPECIAL THANKS:
---------------
- Beta Testers: [Names]
- Contributors: [Names]
- Community: Dance Loader Discord

===============================================
```

## 🔄 Update Distribution

### When Releasing Updates

Create update packages:
```
MyDance_v1.0_to_v1.1_Update/
├── README_UPDATE.txt
├── CHANGELOG.txt
├── .dances/
│   └── MyDance/
│       └── camera.json    # Only updated files
└── animations_entry.json  # If changed
```

**Update README:**
```text
===============================================
  MY DANCE - Update v1.0 → v1.1
===============================================

CHANGELOG:
----------
v1.1 (2024-12-15):
- Fixed camera clipping issues
- Adjusted audio sync (+20ms delay)
- Optimized camera movement

INSTALLATION:
-------------
1. Backup your current dance folder
2. Replace camera.json with new version
3. If animations_entry.json is included, update JSON
4. Restart game

FULL INSTALL:
-------------
If you don't have v1.0, download the full package instead.

===============================================
```
## 📊 Optimization tips:
- Compress MP3 to 192-256 kbps (320 only if needed)
- Optimize JSON (remove unnecessary decimals)
- Use efficient IFP export settings
- Compress package with maximum settings

## 🎉 Final Checklist

Before releasing:
- [x] All files tested and working
- [x] Documentation complete and clear
- [x] Preview media created
- [x] Package properly compressed
- [x] Credits included
- [x] License specified
- [x] Contact info provided
- [x] Version number set
- [x] Changelog written
- [x] Backup created

**You're ready to share your dance with the world! Good luck! 🌟**