# Custom Themes

This guide explains how to create and add your own custom themes to Dance Loader.

## Understanding the Theme System

Dance Loader uses a theme system built on ImGuiRedux's color styling. Each theme consists of color definitions for various UI elements like buttons, backgrounds, text, headers, and more.

## Theme File Location

Custom themes are added by editing:

```
CLEO\DanceLoader[fs][mem]\ImGuiThemes.js
```

## Theme Structure

Themes are created using the `ImGuiTheme` class and registered with the `ThemeManager`. Each theme defines colors for multiple ImGui elements.

### Basic Theme Template
```javascript
function createMyCustomTheme() {
    const theme = new ImGuiTheme("myCustomTheme");
    
    // Define UI element colors
    theme
        .addElement(0, "Text", 255, 255, 255)
        .addElement(1, "TextDisabled", 128, 128, 128)
        .addElement(2, "WindowBg", 20, 20, 30, 240)
        .addElement(3, "ChildBg", 0, 0, 0, 0)
        .addElement(4, "PopupBg", 25, 25, 35, 240)
        .addElement(5, "Border", 110, 110, 128, 128)
        .addElement(6, "BorderShadow", 0, 0, 0, 0)
        .addElement(7, "FrameBg", 40, 40, 55, 138)
        .addElement(8, "FrameBgHovered", 60, 60, 80, 102)
        .addElement(9, "FrameBgActive", 80, 80, 100, 171)
        .addElement(10, "TitleBg", 15, 15, 25, 255)
        .addElement(11, "TitleBgActive", 30, 30, 50, 255)
        .addElement(12, "TitleBgCollapsed", 10, 10, 20, 130)
        .addElement(13, "MenuBarBg", 35, 35, 45, 255)
        .addElement(14, "ScrollbarBg", 5, 5, 10, 135)
        .addElement(15, "ScrollbarGrab", 79, 79, 79, 255)
        .addElement(16, "ScrollbarGrabHovered", 105, 105, 105, 255)
        .addElement(17, "ScrollbarGrabActive", 130, 130, 130, 255)
        .addElement(18, "CheckMark", 100, 200, 100, 255)
        .addElement(19, "SliderGrab", 61, 133, 224, 255)
        .addElement(20, "SliderGrabActive", 80, 150, 255, 255)
        .addElement(21, "Button", 66, 150, 250, 102)
        .addElement(22, "ButtonHovered", 66, 150, 250, 171)
        .addElement(23, "ButtonActive", 15, 135, 250, 255)
        .addElement(24, "Header", 66, 150, 250, 79)
        .addElement(25, "HeaderHovered", 66, 150, 250, 204)
        .addElement(26, "HeaderActive", 66, 150, 250, 255)
        .addElement(27, "Separator", 110, 110, 128, 128)
        .addElement(28, "SeparatorHovered", 26, 102, 191, 199)
        .addElement(29, "SeparatorActive", 26, 102, 191, 255)
        .addElement(30, "ResizeGrip", 66, 150, 250, 51)
        .addElement(31, "ResizeGripHovered", 66, 150, 250, 171)
        .addElement(32, "ResizeGripActive", 66, 150, 250, 242)
        .addElement(33, "Tab", 46, 89, 148, 220)
        .addElement(34, "TabHovered", 66, 150, 250, 204)
        .addElement(35, "TabActive", 51, 105, 173, 255)
        .addElement(36, "TabUnfocused", 18, 26, 38, 247)
        .addElement(37, "TabUnfocusedActive", 35, 61, 99, 255)
        .addElement(38, "PlotLines", 156, 156, 156, 255)
        .addElement(39, "PlotLinesHovered", 255, 110, 89, 255)
        .addElement(40, "PlotHistogram", 230, 179, 0, 255)
        .addElement(41, "PlotHistogramHovered", 255, 153, 0, 255)
        .addElement(42, "TextSelectedBg", 66, 150, 250, 89)
        .addElement(43, "DragDropTarget", 255, 255, 0, 230)
        .addElement(44, "NavHighlight", 66, 150, 250, 255)
        .addElement(45, "NavWindowingHighlight", 255, 255, 255, 179)
        .addElement(46, "NavWindowingDimBg", 204, 204, 204, 51)
        .addElement(47, "ModalWindowDimBg", 204, 204, 204, 89)
        .addElement(48, "TableHeaderBg", 40, 40, 50, 255)
        .addElement(49, "TableBorderStrong", 60, 60, 70, 255)
        .addElement(50, "TableBorderLight", 50, 50, 60, 255)
        .addElement(51, "TableRowBg", 0, 0, 0, 0)
        .addElement(52, "TableRowBgAlt", 255, 255, 255, 15)
        .addElement(53, "DockingPreview", 60, 100, 150, 204)
        .addElement(54, "DockingEmptyBg", 30, 30, 35, 204);
    
    return theme;
}
```

## ImGui Color Elements

Each `addElement()` call defines a color for a specific UI component using element ID numbers:

### Essential Elements:

- **0 - Text** - Main text color
- **1 - TextDisabled** - Disabled/grayed out text
- **2 - WindowBg** - Window background
- **3 - ChildBg** - Child window background
- **4 - PopupBg** - Popup window background
- **5 - Border** - Window/element borders
- **7 - FrameBg** - Input field backgrounds (normal state)
- **8 - FrameBgHovered** - Input fields when mouse hovers
- **9 - FrameBgActive** - Input fields when clicked/active

### Window Elements:

- **10 - TitleBg** - Title bar (inactive window)
- **11 - TitleBgActive** - Title bar (active window)
- **12 - TitleBgCollapsed** - Title bar (collapsed window)
- **13 - MenuBarBg** - Menu bar background

### Interactive Elements:

- **21 - Button** - Button normal state
- **22 - ButtonHovered** - Button when mouse hovers
- **23 - ButtonActive** - Button when clicked
- **18 - CheckMark** - Checkboxes and radio buttons
- **19 - SliderGrab** - Slider handle
- **20 - SliderGrabActive** - Slider handle when dragged

### Tabs:

- **33 - Tab** - Tab normal state
- **34 - TabHovered** - Tab when mouse hovers
- **35 - TabActive** - Active/selected tab
- **36 - TabUnfocused** - Tab in unfocused window
- **37 - TabUnfocusedActive** - Active tab in unfocused window

### Headers and Selections:

- **24 - Header** - Collapsing header background
- **25 - HeaderHovered** - Header when mouse hovers
- **26 - HeaderActive** - Header when clicked
- **42 - TextSelectedBg** - Selected text background

### Other Elements:

- **14-17 - Scrollbar** elements - Scrollbar components
- **27-29 - Separator** elements - Separator lines
- **30-32 - ResizeGrip** elements - Window resize handle
- **43 - DragDropTarget** - Drag and drop target
- **44-46 - Navigation** elements - Gamepad/keyboard navigation

## Color Format

Colors use RGBA format:
```javascript
.addElement(elementID, "ElementName", R, G, B, A)
```

- **elementID** - Element number (0-54)
- **ElementName** - Descriptive name (for reference)
- **R** (Red) - 0 to 255
- **G** (Green) - 0 to 255
- **B** (Blue) - 0 to 255
- **A** (Alpha/Transparency) - 0 to 255 (optional, default is 255)

### Example Color Values:
```javascript
// Pure colors
.addElement(0, "Text", 255, 255, 255)      // White
.addElement(21, "Button", 255, 0, 0)       // Red
.addElement(24, "Header", 0, 255, 0)       // Green
.addElement(5, "Border", 0, 0, 255)        // Blue

// With transparency
.addElement(2, "WindowBg", 20, 20, 30, 240)    // Almost opaque
.addElement(7, "FrameBg", 40, 40, 55, 138)     // Semi-transparent
```

## Creating a Complete Custom Theme

### Step 1: Choose Your Color Scheme

Decide on a color palette for your theme. Consider:

- **Base colors** - Background and window colors
- **Accent colors** - Buttons, headers, active elements
- **Text colors** - Regular and disabled text
- **Hover states** - Usually slightly brighter than base

### Step 2: Define Your Theme Function

Add your theme function to `ImGuiThemes.js`:
```javascript
function createNeonCyberpunkTheme() {
    const theme = new ImGuiTheme("neonCyberpunk");
    
    // Dark backgrounds
    theme.addElement(2, "Window Background", 10, 10, 20, 245);
    theme.addElement(11, "Title Background Active", 20, 20, 40, 255);
    
    // Neon cyan accents
    theme.addElement(21, "Button", 0, 200, 255, 100);
    theme.addElement(22, "Button Hovered", 0, 230, 255, 170);
    theme.addElement(23, "Button Active", 0, 255, 255, 255);
    
    // Neon pink highlights
    theme.addElement(24, "Header", 255, 0, 150, 80);
    theme.addElement(25, "Header Hovered", 255, 50, 180, 200);
    theme.addElement(26, "Header Active", 255, 100, 200, 255);
    
    // Bright cyan text
    theme.addElement(0, "Text", 0, 255, 255);
    
    // Continue with all other elements...
    
    return theme;
}
```

### Step 3: Register Your Theme

Add your theme to the THEME_REGISTRY object in `ImGuiThemes.js`:
```javascript
// Find the THEME_REGISTRY object in ImGuiThemes.js
const THEME_REGISTRY = {
    // Core Dark Themes
    'darkModern': createDarkModernTheme,
    'blueDark': createBlueDarkTheme,
    'deepDark': createDeepDarkTheme,
    
    // Light Themes
    'arctic': createArcticTheme,
    'cherry': createCherryTheme,
    
    // Add your custom theme here
    'neonCyberpunk': createNeonCyberpunkTheme,
    
    // ... other themes ...
};
```

The key points to remember are that you need to add your theme function name to this registry object using the theme's identifier as the key, and the function itself (without parentheses) as the value. This registry is used by the theme manager to dynamically load themes when they are selected by the user.

### Step 4: Test Your Theme

1. Save `ImGuiThemes.js`
2. Launch GTA San Andreas
3. Open Dance Loader (F4)
4. Go to Settings → Themes
5. Click your new theme button
6. Verify all colors appear correctly

## Example: Creating a "Sunset" Theme

Complete example of a warm, orange-themed interface:
```javascript
function createSunsetTheme() {
    const theme = new ImGuiTheme("sunset");
    
    // Warm backgrounds
    theme.addElement(2, "Window Background", 40, 25, 20, 240);
    theme.addElement(3, "Child Background", 0, 0, 0, 0);
    theme.addElement(4, "Popup Background", 45, 30, 25, 240);
    
    // Orange/amber borders
    theme.addElement(5, "Border", 200, 100, 50, 150);
    theme.addElement(6, "Border Shadow", 0, 0, 0, 0);
    
    // Input fields
    theme.addElement(7, "Frame Background", 60, 40, 30, 138);
    theme.addElement(8, "Frame Background Hovered", 80, 50, 35, 170);
    theme.addElement(9, "Frame Background Active", 100, 60, 40, 200);
    
    // Title bars
    theme.addElement(10, "Title Background", 50, 30, 20, 255);
    theme.addElement(11, "Title Background Active", 150, 75, 30, 255);
    theme.addElement(12, "Title Background Collapsed", 40, 25, 15, 130);
    
    // Buttons - vibrant sunset colors
    theme.addElement(21, "Button", 255, 140, 50, 100);
    theme.addElement(22, "Button Hovered", 255, 160, 70, 170);
    theme.addElement(23, "Button Active", 255, 120, 30, 255);
    
    // Headers
    theme.addElement(24, "Header", 200, 100, 40, 80);
    theme.addElement(25, "Header Hovered", 220, 120, 50, 200);
    theme.addElement(26, "Header Active", 240, 140, 60, 255);
    
    // Tabs
    theme.addElement(33, "Tab", 150, 75, 30, 220);
    theme.addElement(34, "Tab Hovered", 200, 100, 40, 200);
    theme.addElement(35, "Tab Active", 240, 120, 50, 255);
    
    // Text - warm white
    theme.addElement(0, "Text", 255, 245, 230);
    theme.addElement(1, "Text Disabled", 150, 130, 120);
    
    // Scrollbar
    theme.addElement(14, "Scrollbar Background", 30, 20, 15, 135);
    theme.addElement(15, "Scrollbar Grab", 120, 70, 40, 255);
    theme.addElement(16, "Scrollbar Grab Hovered", 150, 90, 50, 255);
    theme.addElement(17, "Scrollbar Grab Active", 180, 110, 60, 255);
    
    // Checkmarks and sliders
    theme.addElement(18, "Check Mark", 255, 180, 80, 255);
    theme.addElement(19, "Slider Grab", 200, 120, 60, 255);
    theme.addElement(20, "Slider Grab Active", 240, 150, 80, 255);
    
    // Separators
    theme.addElement(27, "Separator", 150, 90, 50, 128);
    theme.addElement(28, "Separator Hovered", 200, 120, 60, 200);
    theme.addElement(29, "Separator Active", 240, 150, 80, 255);
    
    // Resize grip
    theme.addElement(30, "Resize Grip", 180, 100, 50, 50);
    theme.addElement(31, "Resize Grip Hovered", 220, 130, 70, 170);
    theme.addElement(32, "Resize Grip Active", 255, 160, 90, 240);
    
    // Menu bar
    theme.addElement(13, "Menu Bar Background", 55, 35, 25, 255);
    
    // Selection and highlighting
    theme.addElement(42, "Text Selected Background", 200, 120, 60, 90);
    theme.addElement(43, "Drag Drop Target", 255, 200, 100, 230);
    theme.addElement(44, "Nav Highlight", 255, 160, 80, 255);
    
    // Unfocused tabs
    theme.addElement(36, "Tab Unfocused", 60, 40, 25, 240);
    theme.addElement(37, "Tab Unfocused Active", 100, 60, 35, 255);
    
    // Plot elements
    theme.addElement(38, "Plot Lines", 200, 140, 80, 255);
    theme.addElement(39, "Plot Lines Hovered", 255, 180, 100, 255);
    theme.addElement(40, "Plot Histogram", 240, 150, 60, 255);
    theme.addElement(41, "Plot Histogram Hovered", 255, 180, 80, 255);
    
    // Window dimming
    theme.addElement(45, "Nav Windowing Highlight", 255, 245, 230, 180);
    theme.addElement(46, "Nav Windowing Dim Background", 40, 25, 20, 50);
    theme.addElement(47, "Modal Window Dim Background", 40, 25, 20, 90);
    
    // Table elements
    theme.addElement(48, "Table Header Background", 70, 45, 30, 255);
    theme.addElement(49, "Table Border Strong", 180, 100, 50, 255);
    theme.addElement(50, "Table Border Light", 150, 90, 45, 255);
    theme.addElement(51, "Table Row Background", 0, 0, 0, 0);
    theme.addElement(52, "Table Row Background Alt", 255, 200, 150, 15);
    
    // Docking elements
    theme.addElement(53, "Docking Preview", 200, 120, 60, 204);
    theme.addElement(54, "Docking Empty Background", 50, 35, 25, 204);
    
    return theme;
}

const THEME_REGISTRY = {
    // Add your custom theme here
    'sunset': createSunsetTheme
};
```

## Sharing Your Themes

If you create a great theme, consider sharing it:

1. Post on GTA modding forums
2. Share the theme function code
3. Include screenshots of your theme
4. Credit Dance Loader by J16D

## Reference: All ImGui Elements

Complete list of all elements you should define:

0. Text
1. TextDisabled
2. WindowBg
3. ChildBg
4. PopupBg
5. Border
6. BorderShadow
7. FrameBg
8. FrameBgHovered
9. FrameBgActive
10. TitleBg
11. TitleBgActive
12. TitleBgCollapsed
13. MenuBarBg
14. ScrollbarBg
15. ScrollbarGrab
16. ScrollbarGrabHovered
17. ScrollbarGrabActive
18. CheckMark
19. SliderGrab
20. SliderGrabActive
21. Button
22. ButtonHovered
23. ButtonActive
24. Header
25. HeaderHovered
26. HeaderActive
27. Separator
28. SeparatorHovered
29. SeparatorActive
30. ResizeGrip
31. ResizeGripHovered
32. ResizeGripActive
33. Tab
34. TabHovered
35. TabActive
36. TabUnfocused
37. TabUnfocusedActive
38. PlotLines
39. PlotLinesHovered
40. PlotHistogram
41. PlotHistogramHovered
42. TextSelectedBg
43. DragDropTarget
44. NavHighlight
45. NavWindowingHighlight
46. NavWindowingDimBg
47. ModalWindowDimBg
48. TableHeaderBg
49. TableBorderStrong
50. TableBorderLight
51. TableRowBg
52. TableRowBgAlt
53. DockingPreview
54. DockingEmptyBg

## Additional Resources

- Study existing themes in `ImGuiThemes.js` for reference
- Experiment with online color palette generators
- Test themes in different lighting conditions in-game
- Consider accessibility (colorblind-friendly palettes)

For more information on Dance Loader development:

- YouTube: [youtube.com/j16d](https://www.youtube.com/j16d)
- Patreon: [patreon.com/J16D](https://www.patreon.com/c/J16D)
