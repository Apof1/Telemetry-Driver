<p align="right"><a href="README.md"><img src="docs/dil/tr-off.svg" height="30" alt="Türkçe"></a> <a href="README.en.md"><img src="docs/dil/en-on.svg" height="30" alt="English"></a></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/kapak-en-dark.svg">
  <img src="docs/kapak-en-light.svg" alt="Telemetry Driver" width="100%">
</picture>

The driver you need when a Pixhawk telemetry radio is plugged into a Windows computer and no COM port shows up. It is version 11.3.0 of the Silicon Labs CP210x USB to serial driver; I keep it here so I don't have to look for it again.

```mermaid
flowchart LR
    P[Pixhawk] --- T1[Telemetry radio] -. radio .- T2[Telemetry radio] -- USB --> S[This driver] --> C[COM port] --> M[Mission Planner / QGroundControl]
```

## Install

1. Download the repo (**Code > Download ZIP**) and extract it.
2. Right-click `silabser.inf` and choose **Install**.
3. Plug in the telemetry radio. A new COM port appears under **Ports** in Device Manager.
4. Pick that port in your ground station software.

Works on Windows 10 (1803 and later) and Windows 11. Supported chips: CP2102, CP2102N, CP2103, CP2104, CP2105, CP2108, CP2109.

## Files

| File | What |
|---|---|
| `silabser.inf`, `silabser.cat` | Driver description and signature |
| `x64`, `x86`, `arm`, `arm64` | Driver binaries per processor |
| `UpdateParam.bat`, `UpdateParameters.reg` | Optional registry settings from Silicon Labs |
| [`RELEASE_NOTES.txt`](RELEASE_NOTES.txt) | Silicon Labs' release notes |

The driver belongs to Silicon Labs and its licence is in [LICENSE](LICENSE). Nothing in the driver was changed here.
