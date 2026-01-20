# How to Use Dance Loader

This guide explains how to use Dance Loader in-game, including all interface features and controls.

## Opening the Menu

Press **F4** at any time during gameplay to open the Dance Loader menu.

![Main Menu](https://raw.githubusercontent.com/jayd00/GTA-SA-Dance-Loader-CLEO-Redux/main/docs/images/main.png)

## Main Interface

The Dance Loader interface consists of two main sections: the Menu window and the Settings window.

### Menu Window Components

#### 1. Animation Categories

At the top of the animation list, you'll find category tabs:

- **K-Pop** - Korean pop dance animations
- **Shorts** - Short format animations and meme dances

Click on any tab to switch between categories. Each category displays its own set of animations.

![Category Tabs](https://raw.githubusercontent.com/jayd00/GTA-SA-Dance-Loader-CLEO-Redux/main/docs/images/interface8.png)

#### 2. Animation List

The list displays all available animations in the selected category. Each entry shows:

- **Number** - Sequential ID within the category
- **Name** - Display name and artist (e.g., "Maniac - VIVIZ")

Click on any animation to select it. The selected animation will be highlighted in green (or your selected theme color).

#### 3. Control Buttons

Three main control buttons are available:

- **PLAY** (Green) - Start the selected animation
- **PAUSE** (Yellow) - Pause/Resume the current animation
- **STOP** (Red) - Stop and reset the animation

#### 4. Status Display

Below the control buttons, you'll see:

- **Selected:** Name of the currently selected animation
- **Status:** Current state (Idle, Playing, Paused)
- **Current:** Current playback status
- **FPS:** Current frames per second

#### 5. Settings Button

At the bottom of the menu, click the **Settings** button to open the General Settings window.

## Playing Animations

### Basic Playback

1. Select an animation from the list by clicking on it
2. Click the **PLAY** button
3. The player character will perform the animation with synchronized music
4. Camera will automatically move according to the animation's camera file

### Pause and Resume

1. While an animation is playing, click **PAUSE**
2. The animation, music, and camera will freeze
3. Click **PAUSE** again to resume from the same point

### Stop Animation

1. Click **STOP** at any time to end the animation
2. Player will return to normal control
3. Music and camera will reset

## Progress Bar

When enabled, a progress bar appears at the bottom of the screen during playback.

![Progress Bar](https://raw.githubusercontent.com/jayd00/GTA-SA-Dance-Loader-CLEO-Redux/main/docs/images/interface6.png)

The progress bar displays:

- **Visual bar** showing playback progress
- **Elapsed time / Total time** in MM:SS format
- Color-coded foreground showing current position

## General Settings

Click the **Settings** button in the main menu to access general configuration.

![General Settings](https://raw.githubusercontent.com/jayd00/GTA-SA-Dance-Loader-CLEO-Redux/main/docs/images/interface5.png)

### Themes Section

Dance Loader includes **over 30 built-in themes** to customize the interface appearance.

![Theme Selection glamourPink](https://raw.githubusercontent.com/jayd00/GTA-SA-Dance-Loader-CLEO-Redux/main/docs/images/theme3.png)

![Theme Selection redDark](https://raw.githubusercontent.com/jayd00/GTA-SA-Dance-Loader-CLEO-Redux/main/docs/images/theme6.png)

![Theme Selection Witcher](https://raw.githubusercontent.com/jayd00/GTA-SA-Dance-Loader-CLEO-Redux/main/docs/images/theme9.png)

#### Available Themes:

- arctic, blackMyth, blueDark, blueHorizon
- cherry, crimson, crimsonNight, csgoSimple
- cyberpunk, darkModern, deepBlue, deepDark
- emerald, finalFantasy, gta, lime
- limeDark, macOS, mario, midnight
- militaryGreen, monochrome, oceanic, orangeDark
- purple, purpleMist, redAccent, rosePink
- skyBlue, solarized, stealth, sunset
- tealWave, toxicGreen, vaporwave, violetDream

**Current theme:** Displays the active theme name

**To change theme:**

1. Open the Themes section
2. Click on any theme button
3. The interface will immediately update with new colors
4. Your selection is automatically saved to `userConfig.ini`

### Progress Bar Section

Configure the progress bar appearance and behavior.

![Progress Bar](https://raw.githubusercontent.com/jayd00/GTA-SA-Dance-Loader-CLEO-Redux/main/docs/images/interface6.png)

**Enable Progress Bar** - Toggle visibility of the progress bar during playback

**Display track progress time** - Show/hide the elapsed time text

**Position & Size:**

- **Position X** - Horizontal position on screen (0-640)
- **Position Y** - Vertical position on screen (0-448)
- **Width** - Bar width in pixels
- **Height** - Bar thickness in pixels

**Foreground Color:** (RGBA sliders)

- **R** - Red channel (0-255)
- **G** - Green channel (0-255)
- **B** - Blue channel (0-255)
- **A** - Alpha/transparency (0-255)

**Background Color:** (RGBA sliders)

- Controls the unfilled portion of the progress bar
- Same RGBA controls as foreground

**Border Color:** (RGBA sliders)

- Controls the outline color around the bar
- Same RGBA controls as foreground

**Text Color:** (RGBA sliders)

- Controls the color of elapsed time display
- Same RGBA controls as foreground

All changes are saved by pressing the SAVE button in the `userConfig.ini` file.

### Pause Text Section

Configure the "PAUSED" text that appears when animation is paused.

![Pause Text](https://raw.githubusercontent.com/jayd00/GTA-SA-Dance-Loader-CLEO-Redux/main/docs/images/interface7.png)

**Enabled** - Toggle pause text visibility  
**Position X** - Horizontal text position (0-640)  
**Position Y** - Vertical text position (0-448)  
**Scale X** - Horizontal text scaling  
**Scale Y** - Vertical text scaling  
**Color** (RGBA) - Text color controls  

## Animation-Specific Settings

Click on any animation in the list while the animation is NOT playing to view its specific settings.

![Settings Anims](https://raw.githubusercontent.com/jayd00/GTA-SA-Dance-Loader-CLEO-Redux/main/docs/images/interface1.png)

### Per-Animation Properties

Each animation has its own configuration stored in its respective `.ini` file:

**Animation Delay** - Delay in milliseconds before animation starts after pressing PLAY

**Camera Settings:**

- **Camera File Selection** - Choose from available camera angles (dropdown list)
- **Camera Offset X/Y/Z** - Fine-tune camera position
- **Camera FOV** - Field of view adjustment

All per-animation settings are saved to the animation's `.ini` file (e.g., `Maniac.ini`, `ShakeIt.ini`).

## Keyboard Controls

- **F4** - Toggle menu visibility

## Tips and Tricks

**Multiple Cameras:** Experiment with different cameras to find your favorite.
**Custom Positioning:** Adjust progress bar and pause text positions to avoid overlapping with game HUD elements.
**Performance:** If experiencing lag, try closing the menu while animations play (press F4).
**Theme Matching:** Choose themes that match your game's visual mods for a cohesive experience.
**Quick Selection:** Animations are organized by categories for faster navigation.

## Next Steps

- Learn how to add your own dances in [Distribute Your Dances](Distribute-Dances)
- Create custom themes in [Custom Themes](Custom-Themes)
