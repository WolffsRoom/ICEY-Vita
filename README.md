<div align="center">
    <a href="assets/vita-screen.png"><img src="assets/vita-screen.png" alt="ICEY on PlayStation Vita" width="900"></a>

[**Wolff's Store**](https://wolffsroom.github.io/WolffsRoomSite/) · [**Releases**](https://github.com/WolffsRoom/ICEY-Vita/releases) · [**Report an issue**](https://github.com/WolffsRoom/ICEY-Vita/issues) · [**Original game on Steam**](https://store.steampowered.com/app/553640/ICEY/)

# ICEY Vita
*Don't listen to the narrator. Now, on PlayStation Vita.* <br>
*An unofficial native Unity port by **Wolff's Room**.*

<a href="https://github.com/WolffsRoom/ICEY-Vita/releases"><img src="https://img.shields.io/github/downloads/WolffsRoom/ICEY-Vita/total?style=for-the-badge&color=blue&logo=github" alt="Downloads"></a>
<a href="https://github.com/WolffsRoom/ICEY-Vita/releases/latest"><img src="https://img.shields.io/github/v/release/WolffsRoom/ICEY-Vita?style=for-the-badge&color=brightgreen&logo=github" alt="Latest public release"></a>
<br>
<img src="https://img.shields.io/badge/BUILD-FULL08-ffc107?style=for-the-badge" alt="Internal build full08">
<img src="https://img.shields.io/badge/STATE-IN%20TESTING-ffc107?style=for-the-badge" alt="In testing">
<img src="https://img.shields.io/badge/TARGET-60%20FPS-brightgreen?style=for-the-badge" alt="Target 60 FPS">
<br>
<img src="https://img.shields.io/badge/SOURCE-ANDROID%201.1.1-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Source: Android 1.1.1">
<img src="https://img.shields.io/badge/PLATFORM-PS%20VITA-003791?style=for-the-badge&logo=playstation&logoColor=white" alt="Platform: PS Vita">
<img src="https://img.shields.io/badge/ENGINE-UNITY%202018.2-222222?style=for-the-badge&logo=unity&logoColor=white" alt="Unity 2018.2">
<br>
</div>

---
<h2 align="center">ICEY for PS Vita (Unofficial Fan Port)</h2>

<p align="center">
  <a href="assets/logo.png"><img src="assets/logo.png" width="420" alt="ICEY logo"></a>
</p>

## Contents

[About](#about-the-project) · [Status](#current-status) · [Screenshots](#screenshots) · [Controls](#controls) · [PlayStation glyphs](#playstation-glyphs) · [Graphics options](#graphics-options) · [Performance](#performance) · [Changes](#port-specific-changes) · [Installation](#installation) · [Tools and workflow](#tools-and-development-workflow) · [Structure](#folder-structure) · [Credits](#credits) · [AI notice](#ai-notice)

## About the project

**ICEY Vita** is an independent effort to bring FantaBlade Network's meta-narrative hack-and-slash to the PlayStation Vita.

The game is rebuilt as a **native PSP2 / IL2CPP application** with **Unity 2018.2.19f1**, the same engine generation as the original mobile release. Nothing is streamed or emulated. The Unity project was recovered from the Android release, then its shaders, scenes, scripts and resources were adapted to the Vita's GPU, memory budget and controls.

The goal is a **1:1 port**: the same stages, combat, narrator, music and visual style as the original, running at **60 FPS** on the handheld.

## Current status

| Edition | Version | Title ID | Status |
|---|---|---|---|
| **Full Game** | **full08** (internal) | `ICEY00001` | All 164 scenes compile with 0 errors. Validated on Vita3K. Real-hardware testing in progress. |

> [!IMPORTANT]
> Public builds are published only on [GitHub Releases](https://github.com/WolffsRoom/ICEY-Vita/releases). This repository does not contain game data. You need your own legal copy of ICEY.

### Known issues

- Real PS Vita validation of the `full08` build (memory and performance fixes) is still in progress.
- Some heavy screen filters are disabled or simplified on Vita to avoid GPU corruption (see [Port-specific changes](#port-specific-changes)).
- Screen distortion effects (heat haze, black hole) use a lightweight shimmer instead of a full framebuffer refraction.
- The Vita has no L2/R2 triggers. Actions bound only to those triggers on other platforms are being remapped.

## Screenshots

<table align="center">
<tr>
<td align="center"><a href="docs/screenshots/name-entry.png"><img src="docs/screenshots/name-entry.png" alt="Name entry" width="300"></a><br><sub>Name entry (native Vita keyboard)</sub></td>
<td align="center"><a href="docs/screenshots/main-menu.png"><img src="docs/screenshots/main-menu.png" alt="Main menu" width="300"></a><br><sub>Main menu (button navigation)</sub></td>
<td align="center"><a href="docs/screenshots/tutorial-move-jump.png"><img src="docs/screenshots/tutorial-move-jump.png" alt="Tutorial with PlayStation glyphs" width="300"></a><br><sub>Tutorial with PlayStation glyphs</sub></td>
</tr>
<tr>
<td align="center"><a href="docs/screenshots/tutorial-attacks.png"><img src="docs/screenshots/tutorial-attacks.png" alt="Attack tutorial" width="300"></a><br><sub>Attack tutorial</sub></td>
<td align="center"><a href="docs/screenshots/forest.png"><img src="docs/screenshots/forest.png" alt="Forest stage" width="300"></a><br><sub>Forest</sub></td>
<td align="center"><a href="docs/screenshots/city.png"><img src="docs/screenshots/city.png" alt="City stage" width="300"></a><br><sub>City</sub></td>
</tr>
</table>

<sub>Development captures at 960 × 544 from the `full08` build on Vita3K. Details may differ on real hardware and in later builds.</sub>

## Controls

<div align="center">

| Input | Gameplay |
|---|---|
| <img src="assets/glyphs/left.png" alt="D-pad Left" height="24"> <img src="assets/glyphs/right.png" alt="D-pad Right" height="24"> / <img src="assets/glyphs/left_joystick.png" alt="Left analog stick" height="24"> | Move |
| <img src="assets/glyphs/cross.png" alt="Cross" height="24"> | Jump. <img src="assets/glyphs/down.png" alt="Down" height="24"> + <img src="assets/glyphs/cross.png" alt="Cross" height="24"> drops through platforms |
| <img src="assets/glyphs/square.png" alt="Square" height="24"> | Normal attack. Hold to charge |
| <img src="assets/glyphs/up.png" alt="Up" height="24"> + <img src="assets/glyphs/square.png" alt="Square" height="24"> | Rising attack (launcher) |
| <img src="assets/glyphs/down.png" alt="Down" height="24"> + <img src="assets/glyphs/square.png" alt="Square" height="24"> | Ground slam (in the air) |
| <img src="assets/glyphs/triangle.png" alt="Triangle" height="24"> | Heavy attack. Skips story scenes where allowed |
| <img src="assets/glyphs/circle.png" alt="Circle" height="24"> | Execute (finisher) / interact |
| <img src="assets/glyphs/r1.png" alt="R" height="24"> (+ direction) | Dash in the chosen direction |
| <img src="assets/glyphs/l1.png" alt="L" height="24"> | Blade Storm |
| **START** | Pause / options |

</div>

### Menus

<div align="center">

| Input | Action |
|---|---|
| <img src="assets/glyphs/up.png" alt="D-pad Up" height="24"> <img src="assets/glyphs/down.png" alt="D-pad Down" height="24"> <img src="assets/glyphs/left.png" alt="D-pad Left" height="24"> <img src="assets/glyphs/right.png" alt="D-pad Right" height="24"> / <img src="assets/glyphs/left_joystick.png" alt="Left analog stick" height="24"> | Move between buttons. Left / right adjusts sliders |
| <img src="assets/glyphs/cross.png" alt="Cross" height="24"> | Confirm. Opens the native keyboard on text fields |
| <img src="assets/glyphs/circle.png" alt="Circle" height="24"> | Back / close submenu |
| <img src="assets/glyphs/square.png" alt="Square" height="24"> | Opens the native keyboard on the name screen |
| **START** | Confirms the player name |

</div>

> [!NOTE]
> The original start menu had no controller navigation. This port adds it to every menu, with the selected button highlighted. Touch input still works everywhere.

## PlayStation glyphs

ICEY already ships an official PlayStation button atlas (`UI_Atlas_ds4`) from its console release, but the mobile build never shows it. The port enables those icons in every tutorial prompt and replaces the touch-button icons with the matching PlayStation buttons:

| Original mobile prompt | Vita prompt |
|---|---|
| Virtual joystick | D-pad / left stick |
| Touch buttons 1–6 | <img src="assets/glyphs/square.png" alt="Square" height="20"> <img src="assets/glyphs/triangle.png" alt="Triangle" height="20"> <img src="assets/glyphs/cross.png" alt="Cross" height="20"> <img src="assets/glyphs/circle.png" alt="Circle" height="20"> <img src="assets/glyphs/l1.png" alt="L" height="20"> <img src="assets/glyphs/r1.png" alt="R" height="20"> |

The glyphs in this README are extracted directly from ICEY's own PlayStation atlas (`UI_Atlas_ds4`), matching the in-game tutorial prompts. START is shown as text because the atlas does not contain a dedicated START icon.

## Graphics options

The original **Quality** setting only changed the PC/mobile render resolution. On Vita it now selects real presets. The choice is saved locally.

| Preset | Resolution | Post-processing | Use |
|---|---|---|---|
| **Low** | 720 × 408 (hardware upscaled) | Off | Maximum headroom |
| **Normal** (default) | 960 × 544 native | Off | Balanced, recommended |
| **High** | 960 × 544 native | Scene tone mapping + menu blur | Closest to the original look |

The **FPS** option switches between **30** and **60 FPS** using the Vita's native VBlank sync, so frame pacing stays even at both rates.

## Performance

The first real-hardware test crashed. The crash dump showed why: the game had used **all 112 MB of the Vita's video memory**, which also caused the lag and the green, corrupted frames. The `full08` build fixes this.

| Scene | Memory before | Memory now | FPS (Vita3K) |
|---|---:|---:|---:|
| Boot (`splash`) | 40.9 MB · 5.4 s | **29.4 MB · 2.5 s** | 60.0 |
| Main menu | 135.0 MB | **68.4 MB** | 60.0 |
| Tutorial 1 | 160.3 MB | **68.4 MB** | 60.0 |
| Tutorial 2 | 161.9 MB | **68.5 MB** | 59.9 |
| Forest | 198.9 MB | **68.9 MB** | 60.0 |
| City | ~195 MB | **68.2 MB** | 59.9 |

<sub>Unity-allocated memory. Measured on Vita3K with the Vulkan renderer. Real-hardware numbers will be added after testing.</sub>

Memory now stays flat at about **68 MB** between rooms, instead of growing with each scene. All optimizations are done inside Unity and IL2CPP, without external plugins or overclocking tools.

## Port-specific changes

| Area | Vita adaptation |
|---|---|
| Shaders | All 418 shaders converted to PSP2 Cg with 0 compile errors. The 5 framebuffer-copy (`GrabPass`) distortion shaders replaced with lightweight versions |
| Textures | Stage art and main characters capped at 1024 px, small enemies and effects at 512 px, UI and fonts kept at 2048 px. Sprite coordinates rescaled so nothing stretches |
| Memory | Enemies and bosses load when needed instead of all 34 at boot. Unused assets are released on every room change |
| Rendering | Native 960 × 544, off-screen Spine skeletons skip mesh updates, invisible full-screen overlays no longer drawn, no soft-particle depth pass, occlusion culling off |
| Screen filters | Filters that corrupted the Vita GPU (YUV, VHS, CRT, Mars, compression) disabled. Heavy filters only on **High** |
| Frame pacing | Native 60 / 30 Hz VBlank sync, reduced 2D physics iterations, multithreaded rendering |
| Controls | Controller navigation in every menu, native Vita keyboard for the player name, PlayStation glyphs in tutorials |
| Data | 179 battle-wave and battle-zone files restored (they failed to load after recovery), achievement data and Spine atlases repaired |
| Stability | Fixed boot crash on the start screen, video playback crash between chapters and a full-screen mask that darkened the game to 25% brightness |
| Diagnostics | Persistent boot/scene log with memory, FPS and errors, plus an automated test script for Vita3K |

## Installation

1. Download the latest `.vpk` from [Releases](https://github.com/WolffsRoom/ICEY-Vita/releases) (when available).
2. Copy it to your Vita and install with **VitaShell**.
3. Launch **ICEY** from the LiveArea.

Requirements:

- PS Vita or PS TV with HENkaku / Ensō.
- About **550 MB** free on `ux0:`.

> [!TIP]
> On Vita3K, use the **Vulkan** renderer with **V-Sync off** in the emulator. The game already syncs to 60 FPS itself, and the emulator's V-Sync on top of it halves the frame rate.

## Tools and development workflow

This is a compatibility port, not a clean-room recreation. It rebuilds a Unity project from the original Android release and adapts it to the Vita's hardware.

| Tool / technology | Role |
|---|---|
| **AssetRipper** | Recovery of the Unity project from the Android APK and OBB |
| **Unity 2018.2.19f1** | Project editor and native PSP2 player build |
| **C# / IL2CPP** | Game scripts compiled to native ARM code |
| **PSP2 SDK 3.570** | Native compilation, linking and packaging in the local development environment |
| **Python and PowerShell** | Shader conversion, sprite rescaling, data repair, build orchestration and VPK packaging |
| **Spine, NGUI, DOTween, Behavior Designer** | Original middleware adapted to the Vita |
| **Vita3K and physical PS Vita** | Testing, automated captures and crash-dump analysis |

~~~text
Original Android game (Unity 2018.2)
          |
          v
APK + OBB asset recovery
          |
          v
Unity project reconstruction
          |
          +-- Shader conversion (PSP2 Cg)
          +-- Level data, Spine and script repairs
          +-- Vita input, graphics and memory
          |
          v
PSP2 / IL2CPP native build
          |
          v
VPK packaging + LiveArea
          |
          v
Vita3K / physical PS Vita testing
~~~

Each build is checked on Vita3K by an automated script that loads key scenes, captures screenshots and logs FPS, memory and errors before testing on hardware.

## Folder structure

### Public repository

~~~text
ICEY-Vita/
├── README.md
├── assets/
│   ├── vita-screen.png
│   ├── logo.png
│   └── glyphs/
│       └── *.png (ICEY PlayStation control glyphs)
└── docs/
    └── screenshots/
        ├── name-entry.png
        ├── main-menu.png
        ├── tutorial-move-jump.png
        ├── tutorial-attacks.png
        ├── forest.png
        └── city.png
~~~

### Local development workspace

The following folders belong to the private development workspace, not the public repository.

~~~text
ICEY-Vita/
├── UnityProject/
│   └── ExportedProject/       # Recovered Unity 2018.2 project
│       ├── Assets/
│       └── ProjectSettings/
├── livearea/                  # LiveArea and sce_sys assets
├── tools/                     # Shader conversion, sprite scaling, data repair, build and VPK scripts
├── build/                     # VPK outputs
├── logs/                      # Build logs, Vita3K captures and crash dumps
├── vita3k-icey-60fps.yml      # Vita3K test profile
└── Play-ICEY-Vita3K.bat       # Vita3K launcher
~~~

### Reporting issues

When reporting a problem, include the build version, steps to reproduce, a screenshot or short video if possible, and the log file:

    ux0:/user/00/savedata/ICEY00001/persistentdata/icey_boot.log

Crash dumps from `ux0:/data/` are also very useful. Use [GitHub Issues](https://github.com/WolffsRoom/ICEY-Vita/issues). Remove any personal information from logs before sharing them.

## Credits

### Original game

- **FantaBlade Network** - original development of ICEY.
- **X.D. Network** - original publisher.
- **The original ICEY team** - writing, narration, character design, artwork, music, sound and the original gameplay experience.

Please support the creators by purchasing the [official game on Steam](https://store.steampowered.com/app/553640/ICEY/).

### PS Vita adaptation

- **Wolff's Room** - unofficial port, technical adaptation, compatibility work, Vita-specific controls and options, LiveArea design and testing.
- **PS Vita homebrew community** - knowledge, documentation, tools, testing and continued support for the platform.
- **Unity and the original middleware/tool developers** - the engine, libraries and development technologies that made this project possible.

## AI Notice

AI-assisted development tools were used during the creation of this unofficial port.

AI assistance contributed to code analysis, compatibility research, scripting, troubleshooting, crash-dump analysis, optimization proposals and documentation. Development decisions, project integration, hardware testing and publication remain my responsibility. AI-generated suggestions and code are subject to verification, and remaining issues are documented openly.

## Disclaimer

ICEY and its original artwork, characters, music, dialogue and other game content belong to their respective rights holders.

This repository is a lightweight public project page, not a distribution of the proprietary Unity project, commercial game data or licensed SDK files. The project is independent and unofficial. It is not affiliated with or endorsed by FantaBlade Network, X.D. Network, Sony Interactive Entertainment or Unity.

<div align="center">

---

</div>

<div align="center" style="background-color: #000000; border: 2px solid #ffffff; border-radius: 12px; padding: 20px; color: #ffffff;">

  <a href="https://wolffsroom.github.io/WolffsRoomSite/">
    <img src="https://github.com/user-attachments/assets/57c4ecdc-c759-41d9-9105-6c10487aad6b" alt="Wolff's Room" width="140">
  </a>

  <p>
    <b>Wolff's Room</b>
  </p>

</div>
