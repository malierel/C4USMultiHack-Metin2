# C4USMultiHack-Metin2 (build-fix fork)

Fork of [KoMaR1911/C4USMultiHack-Metin2](https://github.com/KoMaR1911/C4USMultiHack-Metin2)
with fixes that let the `Release | Win32` configuration compile.

**Status:** compiles; not tested in game. Game addresses date from June 2021
and are not expected to match current clients.

## Changes in this fork
- `stdafx.h`: the `SYSCALL` stub now returns a value
- `Globals.h`: removed three undefined `null` offsets (`METINPL`)

These only fix compilation. The three `METINPL` addresses are still unknown.

## Requirements
- Visual Studio 2019 or Build Tools 2019 (C++ tools, v142, x86)
- Windows 10/11 SDK (built with 10.0.26100.0)
- DirectX 8 SDK: headers in `C:\DXSDK\include`, x86 libs in `C:\DXSDK\lib`

Boost is not required. Python 2.7, Detours, PolyHook2 and VMProtect SDK
build files are already included.

## Build
Run in PowerShell from the repository root (Build Tools path shown):

```powershell
& "${env:ProgramFiles(x86)}\Microsoft Visual Studio\2019\BuildTools\MSBuild\Current\Bin\MSBuild.exe" EngineX-Pro.sln /p:Configuration=Release /p:Platform=Win32 /p:WindowsTargetPlatformVersion=10.0.26100.0 /p:PostBuildEventUseInBuild=false
```

Output: `Release\EngineX-Kevra.dll`

## Troubleshooting
| Problem | Cause |
|---|---|
| `d3d8.h` not found | The DirectX 8 SDK is not in `C:\DXSDK` |
| `Protect.bat` not found | Not in the repo; `PostBuildEventUseInBuild=false` skips it |
| `VMProtectSDK32.dll` missing | Runtime dependency, not included; ships with VMProtect |
| `LNK4006` / `LNK4088` warnings | Caused by the project's own `/FORCE:MULTIPLE` setting |

---

## Original README

# C4USMultiHackMetin2-C4US.PL

Self leaked

This is source from Metin2 - C4US.PL

Special credits to without them this source wouldn't have existed

    EroS
    Seremo

This source is created by C4US.PL


this source have included exploits: 
- Deadly Cloud (DMG Hack works on 90% servers)
- Instant fishing for Global (u can fish without any limit)
- Check sync packet and how it works u can teleport any player where u want (named "Przyciaganie" / "Odpychanie" in waithack tab in cheat)

[18.06.2021]
UPDATED!!!
All exploit works after 18.06.2021 update! :)


You have to clone git and compile the dll

I DONT HELP WITH COMPILE!!! DONT SEND PM TO ME ...

DX8 FIX - 
[FIX] – TestCooperativeLevel

[FIX] – Dynamic Vertex Buffer

[FIX] – Dynamic Index Buffer

[FIX] – Backup and Restore Device State

[FIX] – Clip Rect (stencil-based)

[FIX] – Vertex Color Conversion

[FIX] – Render Target + DepthStencil Handling

[FIX] – Lock / Unlock Buffers

[FIX] – DrawIndexedPrimitive Handling

[FIX] – Vertex Shader / FVF

[FIX] – Device Lost / Minimized Scenarios Handling

[FIX] – Cleanup / Release in Every Error Path

