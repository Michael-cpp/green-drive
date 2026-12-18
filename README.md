# Green Drive

A circuit-level TS808-style overdrive plugin (VST3 and standalone), built with JUCE.

## How it works

The plugin models the circuit stage by stage, using its real component values:

- Input coupling and buffer
- Non-inverting clipping amplifier with antiparallel 1N4148 diodes in the feedback loop, solved sample by sample
- Post-clipping low-pass filter and active tone control
- Level control and output stage

The nonlinear stage runs at 4x oversampling. Op-amps are treated as ideal apart from an estimated output swing limit.

The pedal interface is rendered procedurally, with no image files.

## Controls

| Control | Purpose |
|---|---|
| Drive | Clipping amplifier gain |
| Tone | Active tone control |
| Level | Output level |
| Input Cal | Sets how hot the DAW signal looks to the circuit; 0 dB means 0 dBFS = 1 V peak |
| Footswitch | Bypass |

## Installing

Download the zip for your system from the [Releases page](https://github.com/Michael-cpp/green-drive/releases) and unzip it.

| System | VST3 plugin | Standalone app |
|---|---|---|
| Windows | Copy `Green Drive.vst3` to `C:\Program Files\Common Files\VST3` | `Standalone/Green Drive.exe` |
| macOS | Copy `Green Drive.vst3` to `~/Library/Audio/Plug-Ins/VST3` | `Standalone/Green Drive.app` |
| Linux | Copy `Green Drive.vst3` to `~/.vst3` | `Standalone/Green Drive` |

Then rescan plugins in your DAW.

The builds are not code-signed yet:

- **macOS** blocks unsigned downloads. After copying, run this in Terminal once:
  ```
  xattr -cr ~/Library/Audio/Plug-Ins/VST3/"Green Drive.vst3"
  ```
  For the standalone app, run the same command on `Green Drive.app`.
- **Windows** may show a SmartScreen warning for the standalone app. Choose "More info", then "Run anyway".

Each zip's SHA-256 checksum is listed in `SHA256SUMS.txt` on the release.

## Building

Requires CMake 3.22 or newer, Git and a C++17 compiler. JUCE is downloaded automatically during configuration.
On Linux, install the JUCE dependencies listed in [`.github/workflows/build.yml`](.github/workflows/build.yml).

On Windows (Visual Studio):

```
cmake -S . -B build
```

On macOS and Linux (requires [Ninja](https://ninja-build.org)):

```
cmake -S . -B build -G "Ninja Multi-Config"
```

Then build:

```
cmake --build build --config Release --target GreenDrive_VST3 GreenDrive_Standalone
```

The plugin is written to `build/GreenDrive_artefacts/Release/VST3`.

To run the DSP checks (the exit code is the number of failures):

```
cmake --build build --config Release --target ModelTest
build/Release/ModelTest
```

Every push and pull request is built and checked on Windows, macOS and Linux by GitHub Actions. See [RELEASING.md](RELEASING.md) for how releases are made.

## License

Copyright (C) 2026 Michael-cpp

Green Drive is free software: you can redistribute it and/or modify it under the terms of the
[GNU Affero General Public License](LICENSE), version 3 or (at your option) any later version.
It is distributed in the hope that it will be useful, but without any warranty; see the license
for details.

Green Drive is built with [JUCE](https://juce.com), which it uses under the same license.
