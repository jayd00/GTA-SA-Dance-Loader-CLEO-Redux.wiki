# 📂 Folder Structure - Visual Guide
Complete visual reference for organizing your dance animations

---

## 🗂️ Overview

```
GTA San Andreas/
└── CLEO/
    └── Dance_Loader[fs][mem]/
        ├── 📄 Core Files (DO NOT EDIT)
        ├── 📝 Config Files (EDITABLE)
        └── 📁 Animation Folders (USER CONTENT)
```

---

## 📁 Complete Structure

```
CLEO/Dance_Loader[fs][mem]/
│
├── 📄 CORE FILES (DO NOT EDIT)
│   ├── index.js                    ← Main script
│   ├── classes.js                  ← Animation classes
│   ├── configLoader.js             ← Configuration loader
│   ├── ImGuiCore.js                ← Theme system core
│   └── sa_ide.js                   ← Helper functions
│
├── 📝 CONFIGURATION (EDITABLE)
│   ├── animations.json             ⭐ Main config file
│   └── ImGuiThemes.js              ⭐ UI themes
│
└── 📁 ANIMATIONS (USER FOLDERS)
    │
    ├── Maniac/                     ← Animation 1
    │   ├── camera.json             ← Camera data (required)
    │   ├── audio.mp3               ← Music file (required)
    │   └── notes.txt               ← Optional user notes
    │
    ├── ShakeIt/                    ← Animation 2
    │   ├── camera.json
    │   ├── audio.mp3
    │   ├── settings.txt            ← Optional settings
    │   └── backup/                 ← Optional backup folder
    │       ├── camera_old.json
    │       └── audio_original.mp3
    │
    ├── Mago/                       ← Animation 3
    │   ├── camera.json
    │   ├── audio.mp3
    │   └── credits.txt             ← Optional credits
    │
    └── MyNewDance/                 ← Your animation (example)
        ├── camera.json             ← Your camera data
        ├── audio.mp3               ← Your music
        ├── README.txt              ← Your documentation
        └── versions/               ← Optional version control
            ├── camera_v1.json
            ├── camera_v2.json
            └── camera_v3.json
```

---

## 🎯 Minimal Setup (Required Files Only)

### What You MUST Have:

```
Dance_Loader[fs][mem]/
│
├── animations.json         ⭐ REQUIRED
│
└── YourAnimation/          ⭐ REQUIRED
    ├── camera.json         ⭐ REQUIRED
    └── audio.mp3           ⭐ REQUIRED
```

**That's it!** Just 4 files to add your animation:
1. Create folder
2. Add camera.json
3. Add audio.mp3
4. Update animations.json

---

## 📝 Standard Layout (Recommended)

### Using Standard Names:

```
Dance_Loader[fs][mem]/
│
├── animations.json
│
├── Animation1/
│   ├── camera.json
│   └── audio.mp3
│
├── Animation2/
│   ├── camera.json
│   └── audio.mp3
│
└── Animation3/
    ├── camera.json
    └── audio.mp3
```

**Pros:**
- Simple and consistent
- Easy to remember
- No confusion about filenames

---

## 🎨 Custom Layout (Alternative)

### Using Custom Names:

```
Dance_Loader[fs][mem]/
│
├── animations.json
│
├── Maniac/
│   ├── CamManiac.json          ← Custom camera name
│   └── Maniac.mp3              ← Custom audio name
│
├── ShakeIt/
│   ├── CamShakeIt.json
│   └── ShakeIt.mp3
│
└── Dynamite/
    ├── CamDynamite.json
    └── Dynamite.mp3
```

**Pros:**
- Files are self-identifying
- Easy to find specific files
- Better for sharing individual files

---

## 🗃️ Advanced Organization

### With Documentation and Backups:

```
Dance_Loader[fs][mem]/
│
├── animations.json
│
└── MyDance/
    │
    ├── 📄 MAIN FILES
    │   ├── camera.json
    │   └── audio.mp3
    │
    ├── 📝 DOCUMENTATION
    │   ├── README.txt
    │   ├── notes.txt
    │   ├── credits.txt
    │   └── changelog.txt
    │
    ├── 💾 BACKUPS
    │   └── backup/
    │       ├── camera_2024-01-15.json
    │       ├── camera_2024-01-20.json
    │       └── audio_original.mp3
    │
    ├── 📦 SOURCE FILES
    │   └── source/
    │       ├── audio_full.mp3
    │       ├── camera_raw.json
    │       └── project_files.zip
    │
    └── 🎨 MEDIA
        └── media/
            ├── thumbnail.jpg
            ├── preview.mp4
            └── screenshot.png
```

---

## 🎯 Real-World Examples

### Example 1: K-Pop Collection

```
Dance_Loader[fs][mem]/
│
├── animations.json
│
├── BTS/
│   │
│   ├── Dynamite/
│   │   ├── camera.json
│   │   ├── audio.mp3
│   │   └── README.txt
│   │
│   ├── Butter/
│   │   ├── camera.json
│   │   ├── audio.mp3
│   │   └── README.txt
│   │
│   └── PermissionToDance/
│       ├── camera.json
│       ├── audio.mp3
│       └── README.txt
│
└── BLACKPINK/
    │
    ├── HowYouLikeThat/
    │   ├── camera.json
    │   ├── audio.mp3
    │   └── README.txt
    │
    └── KillThisLove/
        ├── camera.json
        ├── audio.mp3
        └── README.txt
```

**Note:** In `animations.json`, use full path:
```json
"folder": "BTS/Dynamite"
```

### Example 2: Numbered Collection

```
Dance_Loader[fs][mem]/
│
├── animations.json
│
├── 01_Maniac/
│   ├── camera.json
│   └── audio.mp3
│
├── 02_ShakeIt/
│   ├── camera.json
│   └── audio.mp3
│
├── 03_Mago/
│   ├── camera.json
│   └── audio.mp3
│
└── 04_Dynamite/
    ├── camera.json
    └── audio.mp3
```

**Pros:** Easy to see order at a glance

### Example 3: By Genre

```
Dance_Loader[fs][mem]/
│
├── animations.json
│
├── KPop/
│   ├── Dynamite/
│   ├── Butter/
│   └── HowYouLikeThat/
│
├── JPop/
│   ├── DancingHero/
│   └── LemonTree/
│
└── Western/
    ├── ShapeOfYou/
    └── CantStopTheFeeling/
```

---

## 📋 Comparison Chart

```
┌──────────────────────────────────────────────────────────────┐
│                    LAYOUT COMPARISON                         │
├──────────────────────────────────────────────────────────────┤
│ Layout          │ Pros              │ Cons                   │
├──────────────────────────────────────────────────────────────┤
│ Standard Names  │ - Simple          │ - Less descriptive     │
│ (camera.json)   │ - Consistent      │ - Files not self-ID    │
│                 │ - Easy to setup   │                        │
├──────────────────────────────────────────────────────────────┤
│ Custom Names    │ - Self-identify   │ - More typing          │
│ (CamName.json)  │ - Easy to find    │ - Potential confusion  │
│                 │ - Better sharing  │                        │
├──────────────────────────────────────────────────────────────┤
│ Grouped         │ - Organized       │ - Longer paths         │
│ (Artist/Dance)  │ - Easy to manage  │ - More complex         │
│                 │ - Scalable        │                        │
├──────────────────────────────────────────────────────────────┤
│ Numbered        │ - Clear order     │ - Renumbering needed   │
│ (01_Name)       │ - Easy sorting    │ - Less flexible        │
│                 │ - Visual clarity  │                        │
└──────────────────────────────────────────────────────────────┘
```

---

## ⚙️ Configuration Files Reference

### animations.json Structure:

```json
{
  "basePath": "CLEO/Dance_Loader[fs][mem]/",
  "animations": [
    {
      "id": 1,
      "name": "Maniac",
      "folder": "Maniac",              ← Points to folder
      "cameraFile": "camera.json",     ← File in folder
      "audioFile": "audio.mp3"         ← File in folder
    }
  ]
}
```

### Path Resolution:

```
basePath  = "CLEO/Dance_Loader[fs][mem]/"
folder    = "Maniac"
cameraFile = "camera.json"

Final path = basePath + folder + "/" + cameraFile
          = "CLEO/Dance_Loader[fs][mem]/Maniac/camera.json"
```

---

## 🔍 File Detection Flow

```
User adds animation → animations.json updated
                              ↓
              ConfigLoader reads config
                              ↓
         Looks for folder: "Maniac"
                              ↓
    Checks for: Maniac/camera.json ✓
    Checks for: Maniac/audio.mp3 ✓
                              ↓
              Loads camera data
                              ↓
         Animation ready to play!
```

---

## 🚨 Common Structure Errors

### ❌ Error 1: Files in wrong location

```
WRONG:
Dance_Loader[fs][mem]/
├── camera.json          ← NOT in folder!
└── Maniac/
    └── audio.mp3

CORRECT:
Dance_Loader[fs][mem]/
└── Maniac/
    ├── camera.json      ← Inside folder
    └── audio.mp3
```

### ❌ Error 2: Folder name mismatch

```
WRONG:
Folder:  Maniac/
JSON:    "folder": "maniac"    ← Case doesn't match!

CORRECT:
Folder:  Maniac/
JSON:    "folder": "Maniac"    ← Exact match
```

### ❌ Error 3: Missing files

```
WRONG:
Maniac/
└── camera.json          ← Missing audio.mp3!

CORRECT:
Maniac/
├── camera.json          ← Both files present
└── audio.mp3
```

---

## 📦 Distribution Package Structure

### For Sharing Your Animation:

```
MyDance_v1.0.zip
│
├── 📁 MyDance/                  ← Complete animation folder
│   ├── camera.json
│   └── audio.mp3
│
├── 📄 INSTALL.txt               ← Installation guide
├── 📄 JSON_ENTRY.txt            ← Copy-paste config
├── 📄 README.txt                ← Animation info
└── 📄 CHANGELOG.txt             ← Version history
```

---

## 💡 Best Practices

### ✅ DO:

```
✓ Keep folder names simple (MyDance, not My Amazing Dance!)
✓ Use standard filenames (camera.json, audio.mp3)
✓ Add README files for documentation
✓ Keep backups in subfolders
✓ Test animations before sharing
```

### ❌ DON'T:

```
✗ Use spaces in folder names
✗ Use special characters (: | * ? < >)
✗ Mix animations in same folder
✗ Edit core script files
✗ Delete other animations' folders
```

---

## 🎯 Quick Start Checklist

```
New Animation Setup:
□ Created folder: Dance_Loader[fs][mem]/MyDance/
□ Added file: MyDance/camera.json
□ Added file: MyDance/audio.mp3
□ Updated: animations.json
□ Folder name matches JSON "folder" field
□ Filenames match JSON "cameraFile" and "audioFile"
□ Assigned unique ID number
□ Saved all files
□ Ready to test!
```

---

**Created by J16D**  
*Keep your dances organized!* 💃🕺
