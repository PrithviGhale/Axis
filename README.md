<div align="center">
  <img src="docs/assets/readme/logo.png" alt="AXIS logo" width="112">

  <h1>AXIS</h1>
  <p><strong>Your PC. Your rules.</strong></p>
  <p>A lightweight, native Windows app for system controls, productivity, music, and a desktop that feels like yours.</p>
  <p><code>Windows x64</code> &nbsp; <code>Native Rust</code> &nbsp; <code>MIT</code></p>
  <p><a href="#features">Features</a> · <a href="#screenshots">Screenshots</a> · <a href="#performance">Performance</a> · <a href="#installation">Installation</a> · <a href="#building-from-source">Build</a></p>

  <img src="docs/assets/readme/listening-room.jpg" alt="AXIS fullscreen Listening Room showing album art, playback controls, synchronized lyrics, and an audio visualizer" width="880">
  <p><sub>Fullscreen Listening Room · Development capture with demo content</sub></p>
</div>

## Why AXIS?

AXIS brings the controls you reach for every day into a compact Dynamic Island and a customizable taskbar. Use a focused desktop with only the Island, or add a taskbar, flyouts, and desktop widgets. The native Rust app is designed to keep idle work low and can suspend optional desktop surfaces in Gaming mode. AXIS is free to use.

## Features

### Desktop and productivity

**Dynamic Island** puts your clock, forecast, reminders, and focus timer in reach. Open clipboard history, search, or the file shelf from the same workspace. The **AXIS Taskbar** gives pinned and running apps a configurable rail with window previews and visibility rules.

<table>
<tr>
<td width="50%"><img src="docs/assets/readme/home.png" alt="AXIS Island Home with the clock, calendar, weather and focus timer"><br><strong>Dynamic Island · Home</strong></td>
<td width="50%"><img src="docs/assets/readme/control-center.png" alt="Compact AXIS Control Center with operating modes, volume, microphone, focus and search"><br><strong>Control Center</strong></td>
</tr>
</table>

<img src="docs/assets/readme/taskbar.png" alt="AXIS taskbar with pinned apps, battery, connectivity and playback indicators" width="820">

### Music and audio

**Music** brings Windows playback sessions, artwork, transport controls, and synchronized lyrics together. Click a timed lyric to seek to that line. **Listening Room** expands the player into a fullscreen view with artwork, lyrics, and animated light. **Calls** puts microphone and output-device controls alongside speaker and microphone tests.

<table>
<tr>
<td width="50%"><img src="docs/assets/readme/music.png" alt="AXIS Music with playback controls and synchronized lyrics"><br><strong>Music and lyrics</strong></td>
<td width="50%"><img src="docs/assets/readme/calls.png" alt="AXIS Calls with microphone status and audio device controls"><br><strong>Calls and audio</strong></td>
</tr>
</table>

### System and connectivity

**Control Center** brings volume, brightness on supported displays, and everyday controls into one surface. **System** shows available CPU, memory, and hardware readings. **Power** brings battery health and Windows power preferences together. **Connectivity** manages supported Wi-Fi and Bluetooth actions, while **Weather** shows local conditions and forecasts.

<table>
<tr>
<td width="50%"><img src="docs/assets/readme/system.png" alt="AXIS System showing processor, memory and available thermal readings"><br><strong>System monitoring</strong></td>
<td width="50%"><img src="docs/assets/readme/weather.png" alt="AXIS Weather showing current conditions and a seven-day forecast"><br><strong>Weather</strong></td>
</tr>
</table>

### Preview and planned work

- **In development** — Karaoke highlights individual words when enhanced LRC timing is available. Songs with line-only timing display that state. Recent workspace, settings, clipboard-image, and Taskbar changes are also in development.
- **Experimental** — Windows taskbar coordination is opt-in. Hardware controls and radio actions depend on Windows permissions, devices, and drivers. Physical validation remains open for parts of the preview.
- **Planned or gated** — A full Windows taskbar replacement, Start menu and Windows-key integration are roadmap items. Ultimate remains gated.

## Screenshots

The images come from existing AXIS captures on an isolated desktop, with generated backgrounds and demo data. They include an unreleased development build.

<table>
<tr>
<td width="50%"><img src="docs/assets/readme/settings.png" alt="AXIS Appearance settings with profiles, themes, materials and glass controls"><br><strong>Appearance settings</strong></td>
<td width="50%"><img src="docs/assets/readme/connectivity.png" alt="AXIS Connectivity showing a synthetic Wi-Fi network list and Wi-Fi, Bluetooth and speed test tabs"><br><strong>Wi-Fi and Bluetooth</strong></td>
</tr>
</table>

<img src="docs/assets/readme/karaoke.jpg" alt="Fullscreen Listening Room with Karaoke selected and the line-timing-only state shown" width="820">

<sub>Karaoke development preview with line-timed demo lyrics.</sub>

## Performance

The resident app uses native Windows surfaces, compositor-driven animation, and separate **Native**, **Enhanced**, and **Experience** profiles. Gaming mode can suspend optional desktop surfaces.

The **0.34.0 personal-testing candidate** was measured on a private Windows desktop on the development host, an ASUS ROG Zephyrus M16 GU604VI with a Core i9-13900H and 20 logical processors. Each idle run sampled for 120 seconds at 4 Hz after readiness. CPU is reported as a share of the whole machine.

| Metric | Native | Experience | Engineering target |
| --- | ---: | ---: | --- |
| Peak working set | 17.36 MiB | 27.12 MiB | Below 10 MiB Native and 20 MiB Experience |
| Peak private memory | 2.77 MiB | 6.68 MiB | — |
| Idle CPU | 0.0000% recorded | 0.0006% | Below 0.05% |
| Readiness marker | 98 ms | 160 ms | Core readiness below 150 ms |

The Windows x64 executable is **5,186,048 bytes (4.95 MiB)**. Both working-set targets remain open. Live gaming overhead is still unmeasured. The recorded CS2 run is an AXIS-closed baseline for a future matched comparison.

## Installation

**Availability** — AXIS is under active development. The packaged build is an unsigned personal-testing candidate. Beta approval and public downloads are pending. This repository currently hosts the project overview and screenshots.

**System requirements** — Windows 10 version 1809 or later, or Windows 11, on an x64 PC. Qualification is focused on Windows 11. Backdrop effects, hardware telemetry, media, and radios depend on available Windows features, devices, and drivers. The release build uses a static C runtime.

- **Portable** — Exit any running copy of AXIS. Extract the Windows x64 ZIP to its own folder and run `axis.exe`.
- **MSI** — Open the Windows x64 MSI to install for your Windows account, then launch **AXIS** from Start. To remove it, exit AXIS and uninstall it through Windows **Installed apps**. To remove a portable copy, exit AXIS and delete its extracted folder.
- **Recovery** — Exit through the tray or run `.\axis.exe --quit`. Launch `.\axis.exe --safe-mode` for recovery. If an AXIS-managed taskbar trial was interrupted, use `.\axis.exe --recover-taskbar`. Back up `%LOCALAPPDATA%\AXIS\settings.json` before switching versions.

<!-- Add approved portable and MSI release links here when downloads are published. -->

## Customization

Choose a desktop profile, then adjust the Island, taskbar layout and visibility, colors, materials, glass clarity, and motion from **Settings**. App and power rules let the desktop adapt when you switch applications or move between plugged-in and battery use.

## Privacy and security

AXIS sends no product analytics. Preferences and notes live on your PC. Clipboard history can be turned off or cleared in **Settings → About → Privacy** and is encrypted for your Windows account using DPAPI. Weather and online lyrics use external services when those features request data. The in-app speed test asks for consent before using M-Lab.

## Technology stack

**Rust** and **Win32** power the resident app. **Windows.UI.Composition**, **Direct2D**, and **DirectWrite** render its native surfaces. Windows media sessions and **Core Audio** drive playback and audio controls. **WiX** builds the per-user MSI.

## Development roadmap

Near-term work includes pointer and mixed-DPI checks, live gaming and hardware qualification, lower memory use, and continued work on the Island and Taskbar.

## Building from source

Use Windows x64 with current stable Rust, Git, Visual Studio C++ Build Tools with MSVC, and a Windows SDK that includes the resource compiler. Run from a Visual Studio Developer PowerShell if your build tools are outside PATH.

```powershell
cargo fmt --all -- --check
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo test --locked --workspace
.\scripts\Build-Release.ps1
.\scripts\Test-IsolatedDesktop.ps1 -Cycles 25
```

The release executable is written to `target/release/axis.exe`. Run `.\scripts\Package.ps1 -Wix wix` with WiX 5 for the MSI, or pass `-PortableOnly` for a ZIP and checksum file.

## Contributing

Contributions that affect UI, hardware controls, or idle behavior should include Windows test results and before-and-after evidence.

## License

AXIS uses the MIT License.

## Credits

AXIS contributors maintain the application and its original branding. Weather data comes from Open-Meteo, with location lookup through BigDataCloud. Online lyrics lookup uses LRCLIB, and the optional speed test uses M-Lab NDT7.
