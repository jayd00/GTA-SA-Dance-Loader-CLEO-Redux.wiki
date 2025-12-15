<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Adding New Dances - Complete Guide</h1>
<h2>📁 Required Files</h2>
<p>To add a new dance, you need <strong>3 types of files</strong>:</p>
<ol>
<li><strong>Animation file</strong> (<code>.ifp</code>) - Contains the character animation</li>
<li><strong>Camera file</strong> (<code>.json</code>) - Contains camera movement data</li>
<li><strong>Audio file</strong> (<code>.mp3</code>) - The music for the dance</li>
</ol>
<h2>📂 Folder Structure</h2>
<p>All dances must be placed inside the <code>.dances/</code> folder:</p>
<pre><code>CLEO/Dance_Loader[fs][mem]/
├── .dances/                    # Main dances directory
│   ├── MyDance/                # Your dance folder
│   │   ├── camera.json         # Camera data
│   │   └── audio.mp3           # Music file
│   ├── AnotherDance/
│   │   ├── cam_data.json
│   │   └── song.mp3
│   └── [More dances...]
├── animations.json             # Dance database
└── [other files...]

modloader/Dance_Loader/         # Animation files location
├── mydance.ifp                 # IFP animation file
├── anotherdance.ifp
└── [More IFP files...]
</code></pre>
<h2>🎯 Step-by-Step Installation</h2>
<h3>Step 1: Prepare Your Files</h3>
<p>Make sure you have:</p>
<ul>
<li>✅ Animation file (<code>.ifp</code>) - Example: <code>mydance.ifp</code></li>
<li>✅ Camera JSON file (<code>.json</code>) - Example: <code>camera.json</code></li>
<li>✅ Audio file (<code>.mp3</code>) - Example: <code>audio.mp3</code></li>
</ul>
<h3>Step 2: Create Dance Folder</h3>
<ol>
<li>Navigate to: <code>CLEO/Dance_Loader[fs][mem]/.dances/</code></li>
<li>Create a new folder with your dance name (no spaces recommended)
<ul>
<li>✅ Good: <code>MyDance</code>, <code>Dynamite</code>, <code>GangnamStyle</code></li>
<li>❌ Bad: <code>My Dance</code>, <code>Song #1</code>, <code>Dance (2024)</code></li>
</ul>
</li>
</ol>
<h3>Step 3: Place Files in Folder</h3>
<p>Copy your camera JSON and audio MP3 into your dance folder:</p>
<pre><code>.dances/MyDance/
├── camera.json      # Camera data
└── audio.mp3        # Music
</code></pre>
<p><strong>File naming tips:</strong></p>
<ul>
<li>Use descriptive names: <code>CamMyDance.json</code>, <code>MyDance_audio.mp3</code></li>
<li>Avoid special characters: <code>&lt; &gt; : " | ? *</code></li>
<li>Keep names under 50 characters</li>
</ul>
<h3>Step 4: Install IFP Animation</h3>
<p>Place the <code>.ifp</code> file in your modloader:</p>
<pre><code>modloader/Dance_Loader/
└── mydance.ifp
</code></pre>
<p><strong>Important:</strong> The IFP filename will be referenced in <code>animations.json</code></p>
<h3>Step 5: Register Dance in animations.json</h3>
<ol>
<li>Open <code>animations.json</code> in a text editor</li>
<li>Add a new entry in the <code>animations</code> array:</li>
</ol>
<pre><code class="language-json">{
  "id": 5,
  "name": "MyDance",
  "displayName": "My Dance - Artist Name",
  "folder": "MyDance",
  "animPackage": "mydance",
  "animName": "dance_anim",
  "cameraFile": "camera.json",
  "audioFile": "audio.mp3"
}
</code></pre>
<h3>Step 6: Field Explanations</h3>

Field | Description | Example
-- | -- | --
id | Unique number (must be different from others) | 5
name | Internal name (same as folder) | "MyDance"
displayName | Name shown in menu | "My Dance - Artist Name"
folder | Folder name in .dances/ | "MyDance"
animPackage | IFP filename (without .ifp) | "mydance"
animName | Animation name inside IFP | "dance_anim"
cameraFile | Camera JSON filename | "camera.json"
audioFile | Music MP3 filename | "audio.mp3"

<h3>Step 7: Configure Settings (Optional)</h3>
<p>You have to add settings for your dance in <code>userConfig.ini</code>:</p>
<ol>
<li>Open <code>userConfig.ini</code> in a text editor</li>
<li>Scroll to the bottom of the file</li>
<li>Add your dance configuration:</li>
</ol>
<pre><code class="language-ini">[MyDance]
DelayMs=450
CameraX=0.0
CameraY=0.0
CameraZ=0.0
FovOffset=0.0
</code></pre>
<p>Users can always adjust settings in-game later.</p>
<h3>Step 8: Complete Example</h3>
<p>Here's how your <code>animations.json</code> should look after adding:</p>
<pre><code class="language-json">{
  "basePath": "CLEO/Dance_Loader[fs][mem]/.dances/",
  "animations": [
    {
      "id": 1,
      "name": "Maniac",
      "displayName": "Maniac - VIVIZ",
      "folder": "Maniac",
      "animPackage": "maniac",
      "animName": "Maniac",
      "cameraFile": "CamManiac.json",
      "audioFile": "Maniac.mp3"
    },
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
  ]
}
</code></pre>
<p><strong>Note:</strong> Don't forget the comma after the previous entry!</p>
<p>And in <code>userConfig.ini</code>:</p>
<pre><code class="language-ini">; ... (other dances)

[MyDance]
DelayMs=450
CameraX=0.0
CameraY=0.0
CameraZ=0.0
FovOffset=0.0
</code></pre>
<h2>⚙️ Configuration Settings</h2>
<h3>Default Settings</h3>
<p>New dances use these defaults:</p>
<ul>
<li><strong>Delay:</strong> 450ms (time before animation starts)</li>
<li><strong>Camera Offset:</strong> X=0, Y=0, Z=0 (no camera adjustment)</li>
<li><strong>FOV Offset:</strong> 0 (normal field of view)</li>
</ul>
<h3>Method 1: Adjusting Settings In-Game (Recommended)</h3>
<p>After adding your dance:</p>
<ol>
<li>Launch GTA San Andreas</li>
<li>Press <strong>F4</strong> to open menu</li>
<li>Select your dance</li>
<li>Click the <strong>→</strong> arrow button (next to "Select Animation:")</li>
<li>Adjust settings:
<ul>
<li><strong>Animation start delay</strong> (0-5000ms)</li>
<li><strong>Camera offset X</strong> (left/right: -20 to +20)</li>
<li><strong>Camera offset Y</strong> (forward/back: -20 to +20)</li>
<li><strong>Camera offset Z</strong> (up/down: -20 to +20)</li>
<li><strong>FOV Offset</strong> (zoom: -50 to +50)</li>
</ul>
</li>
<li>Click <strong>Apply</strong> to save</li>
</ol>
<p>Settings are automatically saved to <code>userConfig.ini</code>.</p>
<h3>Method 2: Manual Configuration via INI File</h3>
<p>You can also add settings directly to <code>userConfig.ini</code>:</p>
<ol>
<li>Open <code>CLEO/Dance_Loader[fs][mem]/userConfig.ini</code> in a text editor</li>
<li>Add a new section for your dance at the end of the file:</li>
</ol>
<pre><code class="language-ini">[MyDance]
DelayMs=450
CameraX=0.0
CameraY=0.0
CameraZ=0.0
FovOffset=0.0
</code></pre>
<ol start="3">
<li>
<p>Adjust the values as needed:</p>
<ul>
<li><code>DelayMs</code> - Start delay in milliseconds (0-5000)</li>
<li><code>CameraX</code> - Camera X offset: negative=left, positive=right (-20 to +20)</li>
<li><code>CameraY</code> - Camera Y offset: negative=back, positive=forward (-20 to +20)</li>
<li><code>CameraZ</code> - Camera Z offset: negative=down, positive=up (-20 to +20)</li>
<li><code>FovOffset</code> - Field of view offset: negative=zoom in, positive=zoom out (-50 to +50)</li>
</ul>
</li>
<li>
<p>Save the file</p>
</li>
<li>
<p>Restart GTA San Andreas</p>
</li>
</ol>
<p><strong>Example with custom settings:</strong></p>
<pre><code class="language-ini">[MyDance]
DelayMs=480
CameraX=-0.05
CameraY=0.0
CameraZ=0.1
FovOffset=25
</code></pre>
<p><strong>Important Notes:</strong></p>
<ul>
<li>Section name <code>[MyDance]</code> must match the <code>name</code> field in <code>animations.json</code></li>
<li>Use decimals for camera offsets (e.g., 0.0, -0.05, 0.1)</li>
<li>Changes take effect after game restart</li>
</ul>
<h2>🎨 Camera JSON Format</h2>
<p>Your camera JSON should contain an array of frames:</p>
<pre><code class="language-json">[
  {
    "t": 0.0,
    "x": 0.0,
    "y": 2.5,
    "z": 0.6,
    "tx": 0.0,
    "ty": 0.5,
    "tz": 0.5,
    "roll": 0.0,
    "fov": 70.0
  },
  {
    "t": 1.5,
    "x": 0.5,
    "y": 2.5,
    "z": 0.6,
    "tx": 0.0,
    "ty": 0.5,
    "tz": 0.5,
    "roll": 0.0,
    "fov": 70.0
  }
]
</code></pre>
<p><strong>Field meanings:</strong></p>
<ul>
<li><code>t</code> - Time in seconds</li>
<li><code>x, y, z</code> - Camera position</li>
<li><code>tx, ty, tz</code> - Camera target (where it looks)</li>
<li><code>roll</code> - Camera rotation</li>
<li><code>fov</code> - Field of view (zoom level)</li>
</ul>
<h2>🔍 Finding Animation Names</h2>
<p>If you don't know the animation name inside your IFP:</p>
<ol>
<li>Use <strong>IFP Editor</strong> or <strong>Kam's IFP Editor</strong></li>
<li>Open your <code>.ifp</code> file</li>
<li>Look for animation list</li>
<li>Note the exact name (case-sensitive!)</li>
<li>Use that name in <code>animName</code> field</li>
</ol>
<h2>✅ Testing Your Dance</h2>
<ol>
<li><strong>Save all files</strong></li>
<li><strong>Restart GTA San Andreas</strong></li>
<li>Press <strong>F4</strong></li>
<li>Your dance should appear in the list!</li>
<li>Select it and press <strong>PLAY</strong></li>
</ol>
<h3>If dance doesn't appear:</h3>
<ul>
<li>Check <code>cleo_redux.log</code> for errors</li>
<li>Verify folder names match <code>animations.json</code></li>
<li>Ensure all files are in correct locations</li>
<li>Check JSON syntax (no missing commas/brackets)</li>
</ul>
<h2>🚀 Best Practices</h2>
<h3>Organization Tips</h3>
<ol>
<li>
<p><strong>Use clear names:</strong></p>
<pre><code>✅ .dances/Dynamite/
❌ .dances/dance1/
</code></pre>
</li>
<li>
<p><strong>Keep related files together:</strong></p>
<pre><code>.dances/MyDance/
├── CamMyDance.json      # Descriptive name
├── MyDance.mp3          # Matching name
└── README.txt           # Optional: dance info
</code></pre>
</li>
<li>
<p><strong>Document your dances:</strong>
Create a <code>README.txt</code> in each folder:</p>
<pre><code>Dance: My Dance
Artist: Artist Name
Duration: 3:45
IFP File: mydance.ifp
Notes: Adjust camera Z +0.5 for better view
</code></pre>
</li>
</ol>
<h3>File Size Recommendations</h3>
<ul>
<li><strong>IFP files:</strong> Keep under 5MB</li>
<li><strong>MP3 files:</strong> 128-320 kbps, keep under 10MB</li>
<li><strong>JSON files:</strong> Usually under 500KB</li>
</ul>
<h3>Naming Conventions</h3>
<p>Use a consistent pattern:</p>
<pre><code>Dance Name: Gangnam Style
Folder: GangnamStyle
IFP: gangnam.ifp
Camera: CamGangnam.json
Audio: GangnamStyle.mp3
AnimName: gangnam_dance
</code></pre>
<h2>🔧 Advanced: Multiple Camera Files</h2>
<p>Some dances may have alternate camera angles:</p>
<pre><code>.dances/MyDance/
├── CamMyDance_Main.json
├── CamMyDance_Close.json
├── CamMyDance_Wide.json
└── MyDance.mp3
</code></pre>
<p>Create separate entries in <code>animations.json</code>:</p>
<pre><code class="language-json">{
  "id": 5,
  "name": "MyDance_Main",
  "displayName": "My Dance - Main View",
  "folder": "MyDance",
  "animPackage": "mydance",
  "animName": "dance_anim",
  "cameraFile": "CamMyDance_Main.json",
  "audioFile": "MyDance.mp3"
},
{
  "id": 6,
  "name": "MyDance_Close",
  "displayName": "My Dance - Close View",
  "folder": "MyDance",
  "animPackage": "mydance",
  "animName": "dance_anim",
  "cameraFile": "CamMyDance_Close.json",
  "audioFile": "MyDance.mp3"
}
</code></pre>
<h2>🐛 Troubleshooting</h2>
<h3>Dance appears but won't play</h3>
<ul>
<li><strong>Check IFP file:</strong> Make sure it's in <code>modloader/Dance_Loader/</code></li>
<li><strong>Verify animPackage:</strong> Must match IFP filename exactly</li>
<li><strong>Check animName:</strong> Animation name must exist inside IFP</li>
</ul>
<h3>Camera issues</h3>
<ul>
<li><strong>Too close/far:</strong> Adjust FOV offset in settings</li>
<li><strong>Wrong angle:</strong> Modify camera offsets X/Y/Z</li>
<li><strong>Jerky movement:</strong> Check JSON frame timing (t values)</li>
</ul>
<h3>Audio problems</h3>
<ul>
<li><strong>No sound:</strong> Verify MP3 is not corrupted</li>
<li><strong>Out of sync:</strong> Adjust animation start delay</li>
<li><strong>Wrong volume:</strong> Use audio editing software to normalize</li>
</ul>
<h3>Menu issues</h3>
<ul>
<li><strong>Dance not listed:</strong> Check <code>animations.json</code> syntax</li>
<li><strong>Name shows wrong:</strong> Update <code>displayName</code> field</li>
<li><strong>Duplicate entries:</strong> Ensure unique <code>id</code> numbers</li>
</ul>
<h2>💡 Tips &amp; Tricks</h2>
<ol>
<li><strong>Test incrementally:</strong> Add one dance at a time</li>
<li><strong>Backup often:</strong> Keep copies of working <code>animations.json</code></li>
<li><strong>Use version control:</strong> Track changes to JSON file</li>
<li><strong>Share your settings:</strong> Export <code>userConfig.ini</code> with your dance</li>
<li><strong>Document everything:</strong> Keep notes on offsets and timing</li>
</ol>
<hr>
<p>Happy dancing! 💃🕺</p></body></html><!--EndFragment-->
</body>
</html>