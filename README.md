# EventGhostPlus for MediaPortal 1.39

## Original project

- Original repository: https://github.com/DaBIGOne/EventGhostPlus
- Original author(s): dabigone
- Licence: No explicit licence file; all rights remain with the original author.
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

Unofficial port of EventGhostPlus 1.1.3 by Da BIG One to MediaPortal 1.39
(x86/x64). The process plugin sends MediaPortal events to EventGhost and accepts
events from EventGhost over its network interface.

## Status

| Item | Value |
|---|---|
| Version | 1.1.3.999 (port) |
| Package | `EventGhostPlus-1.1.3.999.mpe1`, 67,879 bytes, 1 file |
| Platform | AnyCPU, .NET Framework 4.7.2, MediaPortal 1.39 |
| Component | `%Plugins%\process\EventGhostPlus.dll` |
| Package probe | Preflight PASS; MPE1 install/uninstall probe RESULT: OK |
| Client test | x64 client loads version 1.1.3.999 and starts the process plugin without errors |

## Changes

- Retargeted to .NET Framework 4.7.2 and MediaPortal 1.39 assemblies;
  `CompatibleVersion("1.39.0.0", "1.1.6.27644")`.
- References updated to the current MediaPortal, MovingPictures,
  MP-TVSeries and Cornerstone assemblies.
- Replaced the legacy registry/MediaPortalDirs.xml path reader with
  `MediaPortal.Configuration.Config.GetFolder` paths.
- Empty receive password no longer calls DPAPI with an empty string; an
  unconfigured EventGhost path is skipped instead of failing on every event.

## Build

Requirements: Visual Studio Build Tools/MSBuild with .NET Framework 4.7.2
targeting pack and a MediaPortal 1.39 installation.

```
MSBuild EventGhostPlus.csproj /t:Rebuild /p:Configuration=Release /p:Platform=AnyCPU
copy bin\Release\EventGhostPlus.dll dist\
python tools\build_mpe1.py --config packaging\mpe1.json --output dist\EventGhostPlus-1.1.3.999.mpe1
```

## Origin

Upstream source: https://github.com/DaBIGOne/EventGhostPlus. See `NOTICE.md`.
