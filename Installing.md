# Installing

LiveCraft's released builds are for Windows. For Linux and macOS, see [[Linux and macOS|Linux-and-macOS]].

## Get the files

Go to the [latest release](https://github.com/Wiibleyde/LiveCraft/releases/latest). You will find:

| File | What it is |
| --- | --- |
| `LiveCraft-<version>-windows-x64-setup.exe` | The installer |
| `LiveCraft-<version>-windows-x64-portable.zip` | The same files in a folder: unzip and run |
| `SHA256SUMS.txt` | Checksums of both files |

Alpha builds are not signed. Their file names contain `-unsigned`.

To check a download, compare its hash with `SHA256SUMS.txt`:

```powershell
Get-FileHash .\LiveCraft-*-setup.exe -Algorithm SHA256
```

## Install FFmpeg first

LiveCraft does not include FFmpeg. It needs it to play files, to capture cameras and the screen, and to record and stream. Without it, the affected inputs and outputs show "ffmpeg not found: install it for this source" (or "...for this output").

To install it, use either way:

1. In a terminal: `winget install Gyan.FFmpeg`
2. Or download a Windows build from <https://ffmpeg.org/download.html>, unzip it, then either add its `bin` folder to your `PATH`, or copy `ffmpeg.exe` into the same folder as `livecraft.exe`.

Then start LiveCraft again.

**Where LiveCraft looks for FFmpeg.** It looks once, at start, in this order:

1. The `LIVECRAFT_FFMPEG` environment variable. Give it the full path of `ffmpeg.exe`, or of the folder that holds it.
2. The folder of `livecraft.exe`.
3. Your `PATH`.

The first one it finds is used. If `LIVECRAFT_FFMPEG` is set but does not name a usable FFmpeg, LiveCraft does not go on to the other places: it says so, so that a wrong setting is never hidden. `ffprobe` is taken from beside the FFmpeg that was found. The installer's FFmpeg page reads the same variable. After any change, restart LiveCraft.

To see which FFmpeg LiveCraft uses and what it can do, open Settings, **About**. See [[Settings and languages|Settings-and-languages]].

Some features need more from FFmpeg:

- **DVDs** need the `dvdvideo` demuxer, which is in the gyan.dev "full" builds. See [[Slides and DVD|Slides-and-DVD]].
- **Hardware encoders** (NVENC, Quick Sync, AMD AMF) are only offered if your FFmpeg has them. See [[Outputs]].

## Option A: the installer

1. Run `...-setup.exe`. It installs for your Windows account and needs **no administrator rights**.
2. The installer wizard is in French in this alpha. If FFmpeg is not found, it shows a page that explains how to get it.
3. It adds a Start menu entry, and a desktop shortcut if you tick that box.
4. It offers to make `.livecraft` project files open in LiveCraft. It also adds LiveCraft to the "Open with" list for `.vmix` and `.regie` files, without taking those types over.

The default folder is `%LOCALAPPDATA%\Programs\LiveCraft`. To uninstall, use **Apps & features** in Windows. Uninstalling removes the program and its file types. It keeps your session in `%APPDATA%\LiveCraft`, your projects and your recordings.

For an unattended install: `setup.exe /VERYSILENT /SUPPRESSMSGBOXES /DIR=<folder>`. Adding `/ALLUSERS` installs for everyone instead.

## Option B: the portable zip

Unzip it anywhere and start `livecraft.exe`. LiveCraft still keeps its session in `%APPDATA%\LiveCraft`.

## Two CPU builds, one chosen for you

The package holds two builds of the same program:

- `livecraft.exe` runs on every 64-bit Windows processor.
- `livecraft-avx2.exe` is faster at composing pictures, but needs a processor with AVX2 and related features.

You always start `livecraft.exe`. If your processor has every feature the faster build needs and `livecraft-avx2.exe` sits beside it, `livecraft.exe` starts that one with the same arguments and waits for it. If the faster build cannot start, or crashes within two seconds, `livecraft.exe` runs the program itself instead. Closing or killing either one ends the other.

So keep the two files in the same folder, and always start `livecraft.exe`. The shortcuts and file types already do.

## The first Windows warnings

### SmartScreen

Alpha builds are not signed, so Windows SmartScreen may say it protected your PC. Click **More info**, then **Run anyway**. You can check the file against `SHA256SUMS.txt` first.

### Windows firewall

Windows may ask whether to let LiveCraft communicate on the network when something in it listens or sends on the network. This can happen when you turn on **Reachable from the local network** for [[remote control|Remote-control]], when you give a [[video call|Video-calls]] guest a link, or when you use NDI, OMT or SRT. Choose the network type you trust, usually private. By default, remote control only listens on this computer.

## Optional: NDI and OMT

NDI and OMT are loaded only when you use them. Without them, everything else works, and LiveCraft says what is missing.

- **NDI** needs the NDI runtime, which comes with [NDI Tools](https://ndi.video/tools/). After installing it, restart LiveCraft.
- **OMT** (Open Media Transport) needs `libomt.dll` and `libvmx.dll` from the [Open Media Transport release](https://github.com/openmediatransport/libomtnet/releases). Put them beside `livecraft.exe` or somewhere on your `PATH`, then restart LiveCraft.

## Optional: a browser, PowerPoint or LibreOffice

- **Web page inputs and video calls** need Microsoft Edge or Google Chrome. LiveCraft looks for them in their usual install folders (`Program Files`, `Program Files (x86)` and `%LOCALAPPDATA%`). Without one, it says "Chrome, Chromium or Edge is needed for web pages".
- **PowerPoint inputs** need Microsoft PowerPoint, or [LibreOffice](https://www.libreoffice.org) as a second choice.

## Next

[[Getting started|Getting-started]]
