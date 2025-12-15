Welcome to the GTA-SA-Dance-Loader-CLEO-Redux wiki!

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Dance Loader - Installation Guide</h1>
<h2>📋 Requirements</h2>
<p>Before installing Dance Loader, make sure you have:</p>
<ul>
<li><strong>GTA San Andreas</strong> (v1.0 recommended)</li>
<li><strong>CLEO Redux</strong> installed (<a href="https://re.cleo.li/">Download here</a>)</li>
<li><strong>ImGuiRedux</strong> plugin (<a href="https://github.com/user-grinch/ImGuiRedux/releases">Download here</a>)</li>
<li><strong>SilentPatch</strong> for GTA SA (<a href="https://gtaforums.com/topic/669045-silentpatch/">Download here</a>)</li>
</ul>
<h2>🚀 Installation Steps</h2>
<h3>1. Install Prerequisites</h3>
<h4>A. CLEO Redux</h4>
<ol>
<li>Download CLEO Redux from <a href="https://re.cleo.li/">official site</a></li>
<li>Extract all files to your GTA San Andreas game directory</li>
<li>Make sure <code>cleo_redux.asi</code> is in the game folder</li>
</ol>
<h4>B. ImGuiRedux</h4>
<ol>
<li>Download ImGuiRedux Win32 version</li>
<li>Extract <code>ImGuiReduxWin32.cleo</code> to <code>CLEO/CLEO_PLUGINS/</code> folder</li>
<li>If the folder doesn't exist, create it</li>
</ol>
<h4>C. SilentPatch</h4>
<ol>
<li>Download SilentPatch for GTA SA</li>
<li>Extract to game directory</li>
<li>This fixes rendering issues with ImGui</li>
</ol>
<h3>2. Install Dance Loader</h3>
<ol>
<li><strong>Download Dance Loader</strong> package</li>
<li>Extract the entire <code>Dance_Loader[fs][mem]</code> folder to your <code>CLEO/</code> directory</li>
</ol>
<p>Your folder structure should look like this:</p>
<pre><code>GTA San Andreas/
├── CLEO/
│   ├── CLEO_PLUGINS/
│   │   └── ImGuiReduxWin32.cleo
│   ├── Dance_Loader[fs][mem]/
│   │   ├── .dances/              # Dances folder
│   │   │   ├── Maniac/
│   │   │   ├── ShakeIt/
│   │   │   ├── Mago/
│   │   │   └── FiftyFifty/
│   │   ├── .config/              # Script configuration
│   │   ├── animations.json       # Animations database
│   │   ├── userConfig.ini        # User settings
│   │   ├── index.js              # Main script
│   │   ├── camCore.js
│   │   ├── configLoader.js
│   │   ├── iniManager.js
│   │   ├── ImGuiCore.js
│   │   ├── ImGuiThemes.js
│   │   ├── ProgressBar.js
│   │   ├── sa_ide.js
│   │   └── title.jpg
├── cleo_redux.asi
└── [other game files]
</code></pre>
<h3>3. Install Animation Files (.IFP)</h3>
<p>Dance animations require IFP files to be placed in your GTA modloader:</p>
<ol>
<li>Create or locate your modloader folder: <code>modloader/Dance_Loader/</code></li>
<li>Place all <code>.ifp</code> animation files there:
<pre><code>modloader/└── Dance_Loader/    ├── maniac.ifp    ├── shkit.ifp    ├── gfriend.ifp    └── fifi.ifp
</code></pre></li>
</ol>
<p><strong>Important:</strong> Each dance needs its corresponding <code>.ifp</code> file. The names must match the <code>animPackage</code> field in <code>animations.json</code>.</p>
<h2>🎮 First Launch</h2>
<ol>
<li>Start GTA San Andreas</li>
<li>Load a save game or start a new game</li>
<li>Press <strong>F4</strong> to open the Dance Loader menu</li>
<li>Select a dance from the list</li>
<li>Press <strong>PLAY</strong> to start</li>
</ol>
<h2>⚙️ Default Controls</h2>

Key | Action
-- | --
F4 | Toggle menu
PLAY | Start selected dance
PAUSE | Pause current dance
STOP | Stop and exit dance
RESUME | Continue paused dance


<h2>🛠️ Configuration</h2>
<h3>First Time Setup</h3>
<p>On first launch, Dance Loader will create <code>userConfig.ini</code> with default settings. You can:</p>
<ol>
<li>Open the menu (<strong>F4</strong>)</li>
<li>Click <strong>Settings</strong> button</li>
<li>Customize:
<ul>
<li>Progress bar position and colors</li>
<li>Pause text display</li>
<li>Selected item color</li>
<li>UI theme</li>
</ul>
</li>
</ol>
<h3>Themes</h3>
<p>Dance Loader includes 30+ built-in themes:</p>
<ul>
<li>Dark themes (darkModern, deepdark, blueDark, etc.)</li>
<li>Light themes (ricewhite, macOS)</li>
<li>Game-inspired themes (witcher, mario, zelda, gta, etc.)</li>
</ul>
<p>Access themes via: <strong>Menu → Settings → Themes</strong></p>
<h2>🔧 Troubleshooting</h2>
<h3>Menu doesn't appear</h3>
<ul>
<li>Verify CLEO Redux is installed correctly</li>
<li>Check <code>cleo_redux.log</code> for errors</li>
<li>Ensure ImGuiRedux.cleo is in CLEO_PLUGINS folder</li>
</ul>
<h3>Animations don't play</h3>
<ul>
<li>Verify <code>.ifp</code> files are in modloader folder</li>
<li>Check animation package names in <code>animations.json</code></li>
<li>Make sure CLEO Redux permissions allow file system access</li>
</ul>
<h3>Camera/Audio issues</h3>
<ul>
<li>Verify camera <code>.json</code> files are in each dance folder</li>
<li>Check audio <code>.mp3</code> files exist and are not corrupted</li>
<li>Review folder structure matches documentation</li>
</ul>
<h3>Performance issues</h3>
<ul>
<li>Disable progress bar: <strong>Settings → Progress Bar → Uncheck "Enable"</strong></li>
<li>Close other mods/scripts</li>
<li>Lower game graphics settings</li>
</ul>
<h2>📝 File Permissions</h2>
<p>Dance Loader requires the following CLEO Redux permissions:</p>
<ul>
<li><strong>File System (fs)</strong>: To read dance files, configs, and assets</li>
<li><strong>Memory (mem)</strong>: For proper script execution</li>
</ul>
<p>These are indicated by <code>[fs][mem]</code> in the folder name.</p>
<h2>🔄 Updating</h2>
<p>To update Dance Loader:</p>
<ol>
<li><strong>Backup</strong> your <code>userConfig.ini</code> and <code>.dances/</code> folder</li>
<li>Delete old <code>Dance_Loader[fs][mem]</code> folder</li>
<li>Extract new version</li>
<li>Restore your <code>userConfig.ini</code> and dances</li>
<li>Check <code>animations.json</code> for new features</li>
</ol>
<h2>💡 Tips</h2>
<ul>
<li><strong>Adjust camera</strong>: Use settings window to fine-tune camera offsets for each dance</li>
<li><strong>FOV control</strong>: Change Field of View offset if camera feels too close/far</li>
<li><strong>Start delay</strong>: Sync animation with music by adjusting delay in settings</li>
<li><strong>Share configs</strong>: Your settings are saved in <code>userConfig.ini</code> - you can share this!</li>
</ul>
<h2>📞 Support</h2>
<p>If you encounter issues:</p>
<ol>
<li>Check <code>CLEO/cleo_redux.log</code> for errors</li>
<li>Verify all files are in correct locations</li>
<li>Ensure game version compatibility</li>
<li>Review this documentation thoroughly</li>
</ol>
<h2>🎉 Enjoy!</h2>
<p>You're all set! Press <strong>F4</strong> in-game and start dancing!</p>
<hr>
<p><strong>Version:</strong> 3.0<br>
<strong>Created by:</strong> J16D<br>
<strong>License:</strong> Free for personal use</p></body></html><!--EndFragment-->
</body>
</html># Dance Loader - Installation Guide

## 📋 Requirements

Before installing Dance Loader, make sure you have:

- **GTA San Andreas** (v1.0 recommended)
- **CLEO Redux** installed ([[Download here](https://re.cleo.li/)](https://re.cleo.li/))
- **ImGuiRedux** plugin ([[Download here](https://github.com/user-grinch/ImGuiRedux/releases)](https://github.com/user-grinch/ImGuiRedux/releases))
- **SilentPatch** for GTA SA ([[Download here](https://gtaforums.com/topic/669045-silentpatch/)](https://gtaforums.com/topic/669045-silentpatch/))

## 🚀 Installation Steps

### 1. Install Prerequisites

#### A. CLEO Redux
1. Download CLEO Redux from [[official site](https://re.cleo.li/)](https://re.cleo.li/)
2. Extract all files to your GTA San Andreas game directory
3. Make sure `cleo_redux.asi` is in the game folder

#### B. ImGuiRedux
1. Download ImGuiRedux Win32 version
2. Extract `ImGuiReduxWin32.cleo` to `CLEO/CLEO_PLUGINS/` folder
3. If the folder doesn't exist, create it

#### C. SilentPatch
1. Download SilentPatch for GTA SA
2. Extract to game directory
3. This fixes rendering issues with ImGui

### 2. Install Dance Loader

1. **Download Dance Loader** package
2. Extract the entire `Dance_Loader[fs][mem]` folder to your `CLEO/` directory

Your folder structure should look like this:
```
GTA San Andreas/
├── CLEO/
│   ├── CLEO_PLUGINS/
│   │   └── ImGuiReduxWin32.cleo
│   ├── Dance_Loader[fs][mem]/
│   │   ├── .dances/              # Dances folder
│   │   │   ├── Maniac/
│   │   │   ├── ShakeIt/
│   │   │   ├── Mago/
│   │   │   └── FiftyFifty/
│   │   ├── .config/              # Script configuration
│   │   ├── animations.json       # Animations database
│   │   ├── userConfig.ini        # User settings
│   │   ├── index.js              # Main script
│   │   ├── camCore.js
│   │   ├── configLoader.js
│   │   ├── iniManager.js
│   │   ├── ImGuiCore.js
│   │   ├── ImGuiThemes.js
│   │   ├── ProgressBar.js
│   │   ├── sa_ide.js
│   │   └── title.jpg

├── cleo_redux.asi
└── [other game files]
```

### 3. Install Animation Files (.IFP)

Dance animations require IFP files to be placed in your GTA modloader:

1. Create or locate your modloader folder: `modloader/Dance_Loader/`
2. Place all `.ifp` animation files there:
   ```
   modloader/
   └── Dance_Loader/
       ├── maniac.ifp
       ├── shkit.ifp
       ├── gfriend.ifp
       └── fifi.ifp
   ```

**Important:** Each dance needs its corresponding `.ifp` file. The names must match the `animPackage` field in `animations.json`.

## 🎮 First Launch

1. Start GTA San Andreas
2. Load a save game or start a new game
3. Press **F4** to open the Dance Loader menu
4. Select a dance from the list
5. Press **PLAY** to start

## ⚙️ Default Controls

| Key | Action |
|-----|--------|
| **F4** | Toggle menu |
| **PLAY** | Start selected dance |
| **PAUSE** | Pause current dance |
| **STOP** | Stop and exit dance |
| **RESUME** | Continue paused dance |

## 🛠️ Configuration


### Themes

Dance Loader includes 30+ built-in themes:
- Dark themes (darkModern, deepdark, blueDark, etc.)
- Light themes (ricewhite, macOS)
- Game-inspired themes (witcher, mario, zelda, gta, etc.)

Access themes via: **Menu → Settings → Themes**

## 🔧 Troubleshooting

### Menu doesn't appear
- Verify CLEO Redux is installed correctly
- Check `cleo_redux.log` for errors
- Ensure ImGuiRedux.cleo is in CLEO_PLUGINS folder

### Animations don't play
- Verify `.ifp` files are in modloader folder
- Check animation package names in `animations.json`
- Make sure CLEO Redux permissions allow file system access

### Camera/Audio issues
- Verify camera `.json` files are in each dance folder
- Check audio `.mp3` files exist and are not corrupted
- Review folder structure matches documentation

### Performance issues
- Disable progress bar: **Settings → Progress Bar → Uncheck "Enable"**
- Close other mods/scripts
- Lower game graphics settings

## 📝 File Permissions

Dance Loader requires the following CLEO Redux permissions:
- **File System (fs)**: To read dance files, configs, and assets
- **Memory (mem)**: For proper script execution

These are indicated by `[fs][mem]` in the folder name.

## 🔄 Updating

To update Dance Loader:

1. **Backup** your `userConfig.ini` and `.dances/` folder
2. Delete old `Dance_Loader[fs][mem]` folder
3. Extract new version
4. Restore your `userConfig.ini` and dances
5. Check `animations.json` for new features

## 💡 Tips

- **Adjust camera**: Use settings window to fine-tune camera offsets for each dance
- **FOV control**: Change Field of View offset if camera feels too close/far
- **Start delay**: Sync animation with music by adjusting delay in settings
- **Share configs**: Your settings are saved in `userConfig.ini` - you can share this!

## 📞 Support

If you encounter issues:

1. Check `CLEO/cleo_redux.log` for errors
2. Verify all files are in correct locations
3. Ensure game version compatibility
4. Review this documentation thoroughly

## 🎉 Enjoy!

You're all set! Press **F4** in-game and start dancing!

---


**Created by:** J16D

