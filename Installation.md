# Installation Guide

This guide will walk you through the installation process for Dance Loader.

## Prerequisites

Before installing Dance Loader, ensure you have the following:

1. **GTA San Andreas v1.0** (US version)
2. **CLEO Redux 1.4.2** or higher - [Download here](https://re.cleo.li/)
3. **ImGuiRedux** - [Download here](https://github.com/user-grinch/ImGuiRedux)
4. **CLEO+ v1.2.0** [Download here](https://www.mixmods.com.br/2023/10/cleoplus/)
5. **ModLoader v0.3.7** [Download here](https://www.mixmods.com.br/2018/01/modloader)

## Installation Steps

### Step 1: Install CLEO Redux

If you haven't already installed CLEO Redux, follow these steps:

1. Download CLEO Redux 1.4.2 from the official website
2. Extract the contents to your GTA San Andreas root directory
3. Make sure `cleo_redux.asi` is in your game folder
4. Verify installation by launching the game - you should see CLEO Redux messages

### Step 2: Install ImGuiRedux

1. Download ImGuiRedux from the GitHub repository
2. Extract `ImGuiReduxWin32.cleo` to `CLEO\CLEO_PLUGINS\` folder

### Step 3: Install Dance Loader

Extract the Dance Loader package to your GTA San Andreas directory. The file structure should look like this:

```
GTA San Andreas/
├── CLEO/
│   ├── DanceLoader[fs][mem]/
│   │   ├── index.js
│   │   ├── ImGuiCore.js
│   │   ├── ImGuiThemes.js
│   │   ├── camCore.js
│   │   ├── configLoader.js
│   │   ├── iniManager.js
│   │   ├── ProgressBar.js
│   │   ├── sa_ide.js
│   │   ├── anims.json
│   │   ├── userConfig.ini
│   │   └── .dances/
│   │       ├── Maniac/
│   │       │   ├── Maniac.mp3
│   │       │   ├── CamManiac.json
│   │       │   ├── CamManiac_1.json
│   │       │   └── Maniac.ini
│   │       ├── ShakeIt/
│   │       │   ├── ShakeIt.mp3
│   │       │   ├── CamShakeIt.json
│   │       │   ├── CamShakeIt_1.json
│   │       │   └── ShakeIt.ini
│   │       ├── [... other dance folders ...]
│   │       └── [... total 10 dance folders ...]
│   └── CLEO_PLUGINS/
│       └── ImGuiReduxWin32.cleo
└── modloader/
    └── Dance Loader by J16D/
        ├── maniac.ifp
        ├── shkit.ifp
        ├── gfriend.ifp
        ├── fifi.ifp
        ├── qcard.ifp
        ├── wigw.ifp
        ├── crabr.ifp
        ├── bibb.ifp
        ├── kitsch.ifp
        └── a105.ifp
```

### Step 4: Verify Installation

1. Launch GTA San Andreas
2. Load any save game or start a new game
3. Press `F4` to open the Dance Loader menu
4. If the menu appears with the dance list, installation was successful

## Troubleshooting

### Menu doesn't appear when pressing F4

- Verify CLEO Redux is installed correctly (check for messages when launching the game)
- Make sure ImGuiReduxWin32.cleo is in the `CLEO\CLEO_PLUGINS\` folder
- Check that `index.js` is in `CLEO\DanceLoader[fs][mem]\`

### Animations don't play

- Verify all `.ifp` files are in `modloader\Dance Loader by J16D\`
- Check that the folder name matches
- Ensure your game version is GTA SA v1.0 (US)

### Music doesn't play

- Verify all `.mp3` files are in their respective folders under `.dances\`
- Check that file names in `anims.json` match the actual file names
- Make sure audio files are in MP3 format

### Camera doesn't move

- Check that camera JSON files exist in each dance folder
- Verify file names match those listed in `anims.json`
- Ensure JSON files are properly formatted (UTF-8 encoding)

## File Permissions

Make sure the CLEO folder has write permissions, as Dance Loader needs to:

- Read and write to `userConfig.ini`
- Read and write to individual animation `.ini` files
- Load themes and configurations

## Next Steps

Once installed, proceed to the [How to Use](How-to-Use) guide to learn how to use Dance Loader in-game.
