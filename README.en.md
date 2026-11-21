<p align="center"><img src="docs/banner.jpg" alt="Legend of Mortal" width="100%"></p>

<p align="center"><a href="README.md">中文</a> · <b>English</b> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a></p>

<h1 align="center">Legend of Mortal · Native Android Port</h1>

<p align="center">
Recompiles the Steam PC version of <i>Legend of Mortal (活侠传)</i> into a native arm64 Android app.<br>
No emulator, no Windows translation layer — game assets are downloaded directly from your own Steam account.
</p>

<p align="center">
<a href="../../releases/latest"><img alt="Download APK" src="https://img.shields.io/badge/%E2%AC%87_Download_APK-v1.0.0_(387_MB)-2ea44f"></a>
<img alt="Unity 2020.3.49" src="https://img.shields.io/badge/Unity-2020.3.49f1-555">
<img alt="IL2CPP arm64" src="https://img.shields.io/badge/IL2CPP-arm64--v8a-7a4">
<img alt="GLES3" src="https://img.shields.io/badge/Graphics-GLES3-46a">
<img alt="Steam 1859910" src="https://img.shields.io/badge/Steam-1859910-1b2838">
<img alt="Game 1.0.6001" src="https://img.shields.io/badge/Game-1.0.6001-a43">
</p>

---

## Why Build This?

*Legend of Mortal* only ships for Windows. Playing it on an Android handheld previously meant running the PC build inside Winlator or GameHub — playable, but with high battery drain, heat, occasional stutter, and slow save loading.

Because the game is built on Unity and its PC logic ships as managed Mono assemblies, there is another route: take the game's own assemblies, compile them into a native `arm64` library with the matching Unity 2020.3.49f1 IL2CPP toolchain, and convert the assets, shaders, and audio into Android-native formats. This repository contains all the tools and patches needed for that pipeline.

Tested primarily on the **AYN Thor** (Snapdragon 8 Gen 2, dual-screen clamshell), while also running normally on standard single-screen Android phones and tablets.

## How It Looks on AYN Thor

<table>
<tr>
<td width="50%"><img src="docs/thor-story.webp" alt="Story on upper screen, guide on lower screen"></td>
<td width="50%"><img src="docs/thor-battle.webp" alt="Duel on upper screen, ending compendium on lower screen"></td>
</tr>
<tr>
<td align="center"><sub>Story on the upper screen, companion route guide on the lower screen</sub></td>
<td align="center"><sub>Browsing the ending compendium on the lower screen during a duel</sub></td>
</tr>
</table>

<p align="center"><img src="docs/thor-guide.webp" alt="Guide swapped to upper screen" width="50%"><br>
<sub>The interactive guide can be swapped to the upper screen at any time while keeping the overview on the lower screen</sub></p>

## What Works

**Core Game**

- Full game flow: story, training, duels, mass battles, and CG videos — reading and writing save files in the exact same format as the PC version
- Configurable frame-rate cap, defaulting to **60 FPS** (Android Unity defaults to a 30 FPS lock)
- Adjustable render resolution scale (100% / 85% / 70%) to trade a bit of sharpness for battery life on handhelds
- Physical gamepads work out of the box; touchscreen controls offer both a **Shortcut Bar** and a full **Virtual Gamepad**, hiding automatically when a physical controller is connected

**Steam Integration**

- Passwordless QR code sign-in using the **Steam Mobile App**
- On first launch, downloads the Windows game depot (~2.2 GB) directly from Steam and converts it on-device into an Android OBB data pack; future game patches download only modified chunks
- **Two-way Steam Cloud saves**: play halfway on your PC, pick up your handheld, and continue right where you left off
- Shows **"Playing Legend of Mortal"** to Steam friends and tracks playtime normally
- Unlocks Steam achievements with a slide-up toast card at the bottom of the screen

**LOMAssistant (咖啡伴侣) & Dual-Screen Mode**

- Bundles [LOMAssistant (咖啡伴侣)](https://github.com/kevinnie2003/LOMAssistant) 3.4.0: story flowchart, route tracker, ending lookup, save anywhere, custom event picker, and AI companion
- On the dual-screen AYN Thor, the entire assistant window moves to the **lower screen**, leaving the upper screen 100% clean for gameplay; map building tooltips, choice consequences, and branch requirements also pop up on the lower screen
- Choose between **Off** (pure vanilla game), **Standard** (in-game overlay window for single-screen devices), or **Dual-Screen** from the launcher settings

**Built-In Walkthrough & Compendium**

- Reorganizes three major Steam Community guides by topic: timeline, heroine routes, endings / sudden deaths / achievements compendium, martial arts manuals, training actions, and game mechanics
- Illustrated with in-game character portraits, book icons, and chronicle artwork, automatically cross-checked against your current save file's completion progress
- Guide text is not bundled inside the APK — it is fetched on first open and cached on-device for offline reading

## Screenshots

<table>
<tr>
<td width="50%"><img src="docs/launcher-download.jpg" alt="First launch"></td>
<td width="50%"><img src="docs/launcher-ready.jpg" alt="Data ready"></td>
</tr>
<tr>
<td align="center"><sub>First launch: sign in to Steam and download game data</sub></td>
<td align="center"><sub>Once data is ready, routine launches go straight into the game</sub></td>
</tr>
<tr>
<td><img src="docs/steam-qr.jpg" alt="Steam QR login"></td>
<td><img src="docs/settings.jpg" alt="Settings"></td>
</tr>
<tr>
<td align="center"><sub>Steam Mobile App QR sign-in</sub></td>
<td align="center"><sub>Settings grouped by capability; dual-screen options appear only when a second display is detected</sub></td>
</tr>
<tr>
<td><img src="docs/touch-pad.jpg" alt="Virtual gamepad"></td>
<td><img src="docs/saves.jpg" alt="Load save"></td>
</tr>
<tr>
<td align="center"><sub>Virtual gamepad overlay</sub></td>
<td align="center"><sub>Load screen — save files are 100% interchangeable with PC</sub></td>
</tr>
</table>

## How It Works

```mermaid
flowchart LR
    subgraph PC["On PC (Build Time)"]
        A["Game Assemblies<br/>Mono .dll"] --> W["lomweave<br/>AOT-weaves LOMAssistant patches"]
        W --> I["Unity IL2CPP<br/>+ NDK"]
        I --> SO["libil2cpp.so"]
        S["DX11 Shaders"] --> H["HLSLcc<br/>DXBC → GLES3"]
        SO --> APK["APK"]
        H --> APK
    end
    subgraph Phone["On Device (First Launch)"]
        D["Steam Depot 1859911<br/>Windows Game Data"] --> P["PortTool<br/>Rule-Based Conversion"]
        APK --> P
        P --> OBB["Android Data Pack (OBB)"]
    end
```

Key engineering pieces:

- **Code (Mono → IL2CPP)**: The PC release has no IL2CPP artifacts, but its Mono assemblies are complete. We compile them directly with Unity 2020.3.49f1's `il2cpp.exe` and Android NDK r19c without opening the Unity Editor or signing into a Unity account.
- **Static Weaving for LOMAssistant**: The original mod relies on BepInEx and Harmony runtime method patching, which cannot run under AOT IL2CPP. Before compilation, `lomweave` statically weaves all 287 Harmony patches directly into the game assemblies and provides drop-in BepInEx / Harmony shim assemblies.
- **Shaders (DXBC → GLSL ES 3.0)**: 100 of the game's 106 shaders only ship with DX11 bytecode. We decompile DXBC to GLSL ES 3.0 via HLSLcc and reconstruct the reflection metadata stripped by Unity — succeeding on 649 out of 650 shader variants.
- **Audio (Wwise Reconstruction)**: Instead of requiring proprietary Android Wwise SDK credentials, `lomandroid` reconstructs Wwise's event hierarchy on top of Unity's audio engine: seamless entry/exit cue music looping, bus mixing gains, and RTPC curves matching PC.
- **On-Device Asset Conversion (`PortTool`)**: The Windows textures use DXT5, which Snapdragon Adreno GPUs decode natively in hardware without re-encoding. `PortTool` classifies every file into *copy as-is / patch header / patch bundle header / apply binary delta / use APK override* and builds the OBB on the device, keeping binary diffs inside the APK under 1 MB.
- **Steam in Java (`JavaSteam`)**: Sign-in, depot download, Cloud saves, achievements, and online presence run entirely in the Android Java layer via JavaSteam (using WebSocket CM transport for reliable routing under Clash / TUN). The game's original Steamworks calls are stubbed out and forward achievement unlocks to the Java layer.

## Repository Layout

```text
art/        Launcher artwork (from Steam library cache) and app icons
cloud/      Java layer: launcher UI, Steam sign-in / depot download / Cloud saves / achievements, touch controls, settings
docs/       Images used in README
shots/      Verification screenshots captured during development
tools/
  lomtool/      Asset, shader, and audio processing pipeline (C#, AssetsTools.NET)
  lomweave/     Statically weaves LOMAssistant patches into game assemblies and builds shims
  lomandroid/   In-game Android adaptation layer (frame rate, Wwise audio reconstruction, touch input)
  porttool/     Conversion rules from PC depot data to Android OBB
  hlslcc-cli/   Batch CLI frontend for HLSLcc (DXBC → GLES3)
  build-*.sh    Build and packaging scripts
HANDOFF.md  Engineering log: step-by-step progress, verification notes, and pitfalls
MOD-PORT.md Technical details of the LOMAssistant static AOT port
```

## Building from Source

Prerequisites on Windows:

- A legal Steam copy of *Legend of Mortal* (used to extract managed assemblies and reference metadata)
- Unity 2020.3.49f1 Android IL2CPP support component (only `il2cpp.exe` and runtime libraries are used)
- Android NDK r19c, Android SDK Build-Tools, and JDK 17+ (for building `cloud/` via Gradle)
- .NET 8 SDK (for building `lomtool` and `lomweave`)
- Git Bash

Build steps:

```bash
# 1. Stage IL2CPP inputs and convert assets & shaders (slow on first run)
bash tools/rebuild.sh

# 2. Weave LOMAssistant, compile IL2CPP, and package the signed release APK
NO_OBB=1 bash tools/lomweave/build-mod.sh
```

This produces a ~387 MB APK ([also available prebuilt in Releases](../../releases/latest)). After installing it on your device, the first launch guides you through Steam sign-in and data download. Set `ANDROID_SERIAL` for target device selection and `ANDROID_SDK_ROOT` for your Android SDK path; see [HANDOFF.md](HANDOFF.md) for full details.

## Current Status

Fully playable: starting a new game, story progression, duels, and save read/write all work properly. Saves on the AYN Thor sync cleanly with Steam Cloud and PC, friends see `"Playing Legend of Mortal"`, and achievements unlock as expected.

Still being tested or known limitations:

- Fresh end-to-end 2.2 GB depot download on physical hardware over various networks is still being tested across more accounts
- Frame-rate profiling across heavy late-game mass battle scenes is ongoing
- In Virtual Gamepad mode on single-screen devices, on-screen buttons partially overlap the LOMAssistant window (button opacity can be lowered in Settings)
- Built for `arm64-v8a` only (no 32-bit ARM or x86 builds)

## Disclaimer

- **This repository and the release APK contain no copyrighted game assets.** Game data is downloaded directly from your own Steam account; the app cannot be used without owning *Legend of Mortal* on Steam.
- *LOMAssistant (咖啡伴侣)* belongs to its original author ([kevinnie2003](https://github.com/kevinnie2003/LOMAssistant)); this project only adapts it to run under Android IL2CPP.
- Walkthrough content comes from three Steam Community guides (by RICK, 翩翩风吹雪, and Speary); the app fetches the original guides on-device and formats them locally without redistributing the text.
- *Legend of Mortal (活侠传)* and its artwork belong to their respective developers and publishers (Obb Studio / Paras Games).
- Personal research project, not affiliated with the official developers or publishers.
