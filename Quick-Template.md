# 📝 Quick Template - Add New Animation (Folder Structure)

Copy and paste this template to add your animation quickly!

---

## ✂️ JSON Template

**Copy this into your `animations.json` file:**

```json
{
  "id": 999,
  "name": "MyDance",
  "displayName": "My Dance - Artist Name",
  "folder": "MyDance",
  "startDelayMs": 450,
  "animPackage": "animation_package_name",
  "animName": "animation_name",
  "cameraFile": "camera.json",
  "audioFile": "audio.mp3",
  "cameraOffset": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },
  "fovOffset": 0.0
}
```

---

## 📋 Folder Setup Checklist

Before adding configuration, prepare your folder:

- [ ] **Create folder** in `CLEO/Dance_Loader[fs][mem]/`
- [ ] **Name matches** the `"folder"` field in JSON
- [ ] **Add camera.json** (or custom camera file)
- [ ] **Add audio.mp3** (or custom audio file)
- [ ] **Test files exist** and are not corrupted

---

## 🗂️ Folder Structure

### Option 1: Standard Names (Recommended)

```
CLEO/Dance_Loader[fs][mem]/
└── MyDance/              ← Your animation folder
    ├── camera.json       ← Camera data (required)
    └── audio.mp3         ← Music file (required)
```

**JSON config:**
```json
{
  "folder": "MyDance",
  "cameraFile": "camera.json",
  "audioFile": "audio.mp3"
}
```

### Option 2: Custom Names

```
CLEO/Dance_Loader[fs][mem]/
└── MyDance/              ← Your animation folder
    ├── CamMyDance.json   ← Custom camera name
    └── MyDance.mp3       ← Custom audio name
```

**JSON config:**
```json
{
  "folder": "MyDance",
  "cameraFile": "CamMyDance.json",
  "audioFile": "MyDance.mp3"
}
```

---

## 🎯 Step-by-Step Example

Let's add "Butter" by BTS:

### Step 1: Create Folder

```
CLEO/Dance_Loader[fs][mem]/Butter/
```

### Step 2: Add Files

```
CLEO/Dance_Loader[fs][mem]/Butter/
├── camera.json       ← Your camera data
└── audio.mp3         ← Butter.mp3
```

### Step 3: Get Next ID

Look at last animation in `animations.json`:

```json
{
  "id": 3,          ← Last animation has ID 3
  "name": "Mago",
  ...
}
```

Your new ID should be **4**

### Step 4: Add to animations.json

```json
{
  "animations": [
    {
      "id": 1,
      "name": "Maniac",
      ...
    },
    {
      "id": 2,
      "name": "ShakeIt",
      ...
    },
    {
      "id": 3,
      "name": "Mago",
      ...
    },
    {
      "id": 4,                        ← New entry starts here
      "name": "Butter",
      "displayName": "Butter - BTS",
      "folder": "Butter",             ← Matches folder name
      "startDelayMs": 480,
      "animPackage": "bts_dances",
      "animName": "butter_dance",
      "cameraFile": "camera.json",    ← File in Butter/ folder
      "audioFile": "audio.mp3",       ← File in Butter/ folder
      "cameraOffset": {
        "x": 0.0,
        "y": -0.5,
        "z": 0.2
      },
      "fovOffset": 5.0
    }
  ]
}
```

### Step 5: Save and Test

1. Save `animations.json`
2. Restart GTA SA
3. Press F4
4. Look for "Butter - BTS" in menu

---

## ⚠️ Common Mistakes

### ❌ Mistake 1: Folder name mismatch

```
Folder:  CLEO/Dance_Loader[fs][mem]/MyDance/
JSON:    "folder": "mydance"    ← WRONG! (case doesn't match)
```

**Fix:**
```
Folder:  CLEO/Dance_Loader[fs][mem]/MyDance/
JSON:    "folder": "MyDance"    ← Correct! (exact match)
```

### ❌ Mistake 2: Files not in folder

```
CLEO/Dance_Loader[fs][mem]/
├── camera.json          ← WRONG! (not in folder)
└── MyDance/
    └── audio.mp3
```

**Fix:**
```
CLEO/Dance_Loader[fs][mem]/
└── MyDance/
    ├── camera.json      ← Correct!
    └── audio.mp3
```

### ❌ Mistake 3: Wrong filename in JSON

```
Folder contains: camera.json
JSON says:       "cameraFile": "cam.json"    ← WRONG!
```

**Fix:**
```
Folder contains: camera.json
JSON says:       "cameraFile": "camera.json"  ← Correct!
```

### ❌ Mistake 4: Missing comma

```json
{
  "id": 3,
  "name": "Mago",
  ...
}  ← Missing comma here!
{
  "id": 4,
  "name": "Butter",
  ...
}
```

**Fix:**
```json
{
  "id": 3,
  "name": "Mago",
  ...
},  ← Comma added!
{
  "id": 4,
  "name": "Butter",
  ...
}
```

---

## 🧪 Testing Your Animation

### Pre-flight Checklist:

```
□ Folder created: CLEO/Dance_Loader[fs][mem]/MyDance/
□ camera.json exists in folder
□ audio.mp3 exists in folder
□ JSON entry added to animations.json
□ "folder" field matches actual folder name
□ "cameraFile" matches actual camera filename
□ "audioFile" matches actual audio filename
□ Unique ID assigned
□ No JSON syntax errors
□ File saved
```

### Test Process:

1. **Save** `animations.json`
2. **Close** GTA SA completely
3. **Restart** GTA SA
4. **Load** saved game or start new game
5. **Press F4** to open menu
6. **Look** for your animation in list
7. **Select** and press PLAY

### If it doesn't work:

1. Check `cleo_redux.log` for errors
2. Verify folder and file names match exactly
3. Validate JSON at [jsonlint.com](https://jsonlint.com/)
4. Double-check file paths

---

## 📊 Quick Reference Card

```
┌─────────────────────────────────────────────────────┐
│ FOLDER STRUCTURE                                    │
├─────────────────────────────────────────────────────┤
│ Dance_Loader[fs][mem]/                              │
│ └── YourAnimation/         ← Create this folder     │
│     ├── camera.json        ← Add camera data        │
│     └── audio.mp3          ← Add music              │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│ JSON CONFIGURATION                                  │
├─────────────────────────────────────────────────────┤
│ Field          Type     Example                     │
├─────────────────────────────────────────────────────┤
│ id             number   4                           │
│ name           string   "MyDance"                   │
│ displayName    string   "My Dance - Artist"        │
│ folder         string   "MyDance" (exact match)    │
│ startDelayMs   number   450                        │
│ animPackage    string   "mydance"                  │
│ animName       string   "dance_anim"               │
│ cameraFile     string   "camera.json"              │
│ audioFile      string   "audio.mp3"                │
│ cameraOffset.x float    0.0                        │
│ cameraOffset.y float    0.0                        │
│ cameraOffset.z float    0.0                        │
│ fovOffset      float    0.0                        │
└─────────────────────────────────────────────────────┘
```

---

## 💾 Backup Template

Save this before making changes:

### Folder Backup:

```
MyDance/
├── camera.json
├── audio.mp3
└── backup/
    ├── camera_v1.json      ← Old version
    ├── camera_v2.json
    └── audio_original.mp3
```

### JSON Entry Backup:

Create `MyDance/json_entry.txt`:

```json
{
  "id": 4,
  "name": "MyDance",
  "displayName": "My Dance - Artist",
  "folder": "MyDance",
  "startDelayMs": 450,
  "animPackage": "mydance",
  "animName": "dance_anim",
  "cameraFile": "camera.json",
  "audioFile": "audio.mp3",
  "cameraOffset": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },
  "fovOffset": 0.0
}
```

---

## 🎨 Organizing Multiple Animations

### By Artist:

```
Dance_Loader[fs][mem]/
├── BTS_Dynamite/
├── BTS_Butter/
├── BTS_PermissionToDance/
├── BLACKPINK_HowYouLikeThat/
└── BLACKPINK_KillThisLove/
```

### By Genre:

```
Dance_Loader[fs][mem]/
├── KPop_Dynamite/
├── KPop_Butter/
├── JPop_DancingHero/
└── Pop_ShapeOfYou/
```

### By Number:

```
Dance_Loader[fs][mem]/
├── Dance_01_Maniac/
├── Dance_02_ShakeIt/
├── Dance_03_Mago/
└── Dance_04_Dynamite/
```

---

## 📦 Sharing Package Template

When sharing your animation with others:

### Package Structure:

```
MyDance_Package.zip
├── MyDance/              ← Complete folder
│   ├── camera.json
│   └── audio.mp3
├── INSTALL.txt           ← Instructions
└── JSON_ENTRY.txt        ← Copy-paste entry
```

### INSTALL.txt:

```
INSTALLATION INSTRUCTIONS
=========================

1. Extract "MyDance" folder
2. Copy it to: CLEO/Dance_Loader[fs][mem]/
3. Open: CLEO/Dance_Loader[fs][mem]/animations.json
4. Copy content from JSON_ENTRY.txt
5. Paste in animations array (after last animation)
6. Change ID to next available number
7. Save and restart GTA SA

REQUIREMENTS
============
- CLEO Redux
- IFP animation package: mydance.ifp
- Dance Loader script

SETTINGS
========
- Start delay: 450ms (adjust if needed)
- Camera offset: 0, 0, 0
- FOV offset: 0

CREDITS
=======
Animation: [Your Name]
Song: My Dance by Artist
Choreography: Choreographer Name
```

### JSON_ENTRY.txt:

```json
COPY THIS TO animations.json:
==============================

{
  "id": 999,
  "name": "MyDance",
  "displayName": "My Dance - Artist",
  "folder": "MyDance",
  "startDelayMs": 450,
  "animPackage": "mydance",
  "animName": "dance_anim",
  "cameraFile": "camera.json",
  "audioFile": "audio.mp3",
  "cameraOffset": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0
  },
  "fovOffset": 0.0
}

IMPORTANT: Change "id": 999 to next available ID!
```

---

## 🎓 Pro Tips

### Tip 1: Use README in each folder

```
MyDance/
├── camera.json
├── audio.mp3
└── README.txt           ← Add this!
```

**README.txt content:**
```
Animation: My Dance
Artist: Artist Name
Sync Delay: 450ms
Camera Offset: 0, -0.5, 0.2
FOV: +5

Notes:
- Works best with 450ms delay
- Camera slightly back for better view
- Tested with BTS dance pack
```

### Tip 2: Version your files

```
MyDance/
├── camera.json          ← Current version
├── audio.mp3
└── versions/
    ├── camera_v1.json   ← Old versions
    ├── camera_v2.json
    └── camera_v3.json
```

### Tip 3: Keep source files

```
MyDance/
├── camera.json          ← Game files
├── audio.mp3
└── source/
    ├── Dynamite_Full.mp3   ← Original audio
    ├── camera_raw.json     ← Unprocessed data
    └── notes.txt           ← Development notes
```

---

**Happy Dancing! 🎉**

*by J16D*
