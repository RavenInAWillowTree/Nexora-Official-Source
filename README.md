# Nexora

**Nexora is a Beat Saber Quest mod that allows custom maps to use synchronized 360° video environments.**

Nexora creates cinematic experiences by displaying pre-rendered 360° videos around the player using video domes. Instead of rendering complex environments in real time, Nexora allows creators to render the world beforehand and play it back during gameplay.

---

## Overview

Nexora was created to expand the possibilities of Beat Saber custom content by allowing creators to add large-scale cinematic environments, animated worlds, and music-synchronized visuals.

The mod is designed around performance-friendly rendering using pre-rendered video while still allowing advanced visual experiences.

---

## Features

- 360° video environments
- Music synchronization
- Map event support
- Video dome rendering
- Multiple dome layers
- Camera effects
- Custom cinematic worlds
- Support for mono and stereo 360° videos
- Performance-focused rendering

---

## How Nexora Works

Nexora loads a 360° video file included inside a Beat Saber map.

The video is displayed on a dome surrounding the player, creating the illusion of being inside a fully animated environment.

The map data controls:

- Which video file is loaded
- Timing and synchronization
- Visual events
- Optional effects

---

## Technical Information

### Supported Video Formats

Nexora supports:

- MP4
- H.264
- HEVC
- Equirectangular 360° video
- 2:1 aspect ratio
- Mono video
- Over-Under (OU)
- Side-by-Side (SBS)

### Recommended Video Settings

| Setting | Recommended |
|---|---|
| **Resolution** | 3840×1920 or higher |
| **Frame rate** | 30–60 FPS |
| **Container** | MP4 |
| **Codec** | H.264 or HEVC |

---

## Map Structure

A Nexora map contains the normal Beat Saber files plus Nexora media files.

```text
Song Folder
│
├── Info.dat
├── ExpertPlusStandardNexora.dat
├── song.ogg / song.egg
├── cover.png
│
└── Nexora
    └── Media
        └── world-360.mp4
```

---

## DAT File Integration

Nexora requires the map `.dat` file to define the video that should be loaded.

The `.dat` file contains information such as:

- Video file reference
- Playback information
- Synchronization events
- Visual controls

If the video file is included but is not referenced inside the `.dat` file, Nexora cannot load the environment and may display a black background.

---

## MBF Compatibility

For a Nexora map to be uploaded through **ModsBeforeFriday (MBF)**, the MP4 video file must also be placed in the root folder of the map.

Example:

```text
Song Folder
│
├── Info.dat
├── ExpertPlusStandardNexora.dat
├── song.ogg / song.egg
├── cover.png
├── world-360.mp4
│
└── Nexora
    └── Media
        └── world-360.mp4
```

The root `world-360.mp4` file is required for MBF compatibility.

Without the root video file, MBF may fail validation or reject the upload.

---

## Installation Guide

### Requirements

Before using Nexora, users need:

- A compatible Beat Saber Quest installation
- A supported mod loader
- Nexora installed
- A Nexora-compatible map

### Installing a Nexora Map

1. Download a Nexora-compatible map.
2. Install the map using a Beat Saber modding tool.
3. Make sure the required video files are included.
4. Launch Beat Saber.
5. Play the map.

If installed correctly, the 360° environment will appear during gameplay.

---

## Creator Guide

Creators can make Nexora content using the following workflow:

1. Create a 360° environment in a 3D engine.
2. Render the environment as a 360° video.
3. Export the video as `world-360.mp4`.
4. Add the video to the map package.
5. Add Nexora information to the map `.dat` file.
6. Add synchronization events.
7. Test the map in Beat Saber.

---

## Performance

Nexora reduces the need for real-time environment rendering by using pre-rendered video.

### Advantages

- Complex lighting can be baked into the video.
- Large environments can be displayed efficiently.
- Advanced animations can be created without real-time calculations.
- Complex scenes do not need to be rendered completely in real time.

### Main Performance Costs

Nexora still requires resources for:

- Video decoding
- Texture uploading
- Additional visual effects
- Video synchronization
- Multiple active video layers

Actual performance depends on the video resolution, codec, frame rate, number of layers, map complexity, and Quest hardware.

---

## Configuration

Nexora includes configurable options such as:

- Enable or disable Nexora
- File logging
- Camera effects
- Maximum video layers
- Synchronization tolerance
- Dome resolution

Configuration options may change between Nexora versions.

---

## Troubleshooting

### Black Screen

If the environment appears black, possible causes include:

- Missing video file
- Incorrect file path
- Video not defined in the DAT file
- Unsupported video format
- Incorrect Nexora map configuration

### Video Does Not Load

Check:

- The video file name
- The folder location
- The video encoding
- The map DAT configuration
- That Nexora is installed and enabled

### Video Is Not Synchronized

Check:

- Map timing
- Song timing
- Video duration
- Synchronization events
- Nexora synchronization settings

### MBF Upload Problems

Make sure:

- `world-360.mp4` exists in the map root folder
- Nexora data exists in the DAT file
- File names match exactly
- Required Beat Saber map files are present

---

## Development

Nexora was created by **Liam Sitbon** as a standalone Beat Saber visual mod.

The project focuses on creating cinematic environments using synchronized 360° video technology.

Nexora is separate from Vivify and does not directly render Vivify environments.

---

## Nexora and Vivify

Nexora and Vivify are separate projects designed for different approaches to Beat Saber visuals.

**Vivify** can provide advanced real-time visual content through Unity asset bundles and custom map features.

**Nexora** focuses on pre-rendered 360° environments that are played back and synchronized with the map.

Nexora does not require a Vivify environment to function.

---

## Credits

### Creator

**Liam Sitbon** — Creator, developer, and maintainer of Nexora.

---

## License

Nexora is licensed under the **MIT License**.

The MIT License allows users to:

- Use the software for any purpose
- Modify the source code
- Distribute copies of the software
- Include the software in other projects

Redistributed copies must include the original copyright notice and license text.

See the repository's [`LICENSE`](./LICENSE) file for the complete license text.

Copyright © Liam Sitbon

---

## Trivia

- The name **Nexora** comes from the idea of **"Next Aura."**
- Nexora was designed for cinematic Beat Saber experiences.
- Nexora uses pre-rendered environments instead of relying entirely on real-time 3D rendering.
- Nexora was created for custom map creators who want advanced cinematic visuals.
- 360° video allows lighting, animation, particles, and other visual elements to be rendered before gameplay rather than calculated entirely in real time.

---

## Repository

Source code and development files are available in the official Nexora repository:

**[Nexora Official Source](https://github.com/Liamsitbon/Nexora-Official-Source/)**

---

## Disclaimer

Nexora is an unofficial Beat Saber mod and is not affiliated with or endorsed by Beat Games or Meta.
