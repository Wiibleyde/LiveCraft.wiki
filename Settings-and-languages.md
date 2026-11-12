# Settings and languages

Click **Settings** in the top bar. The window has eleven tabs on the left.

![The Outputs tab of Settings](images/settings-outputs.png)

| Tab | What is in it |
| --- | --- |
| **Format** | **Output format**: 480p, 720p, 1080p, UHD, 4K DCI or Vertical HD, and 24, 25, 30, 50 or 60 fps, then **Apply**. Locked while any output runs. Also **Picture composition**: **Compose on the graphics card**, and which one is in use |
| **Options** | **Interface language**. **Take on air**: the quick play effect and length. **Production clocks**. **Decode on the graphics card** |
| **Outputs** | **Fullscreen** 1 and 2, **External output**, **SRT outputs**, **NDI and OMT outputs**. See [[Outputs]] |
| **Recording** | The folder and the two recorders. See [[Outputs]] |
| **Streaming** | Up to five destinations. See [[Outputs]] |
| **Audio** | Devices for Master, headphones and buses A to G, and **Fade to black also mutes the audio**. See [[Audio]] |
| **Shortcuts** | Your own key bindings. See [[Remote control|Remote-control]] |
| **Scripts** | Scripts. See [[Remote control|Remote-control]] |
| **Data** | CSV or text files linked to titles. See [[Titles]] |
| **Web control** | The ports, **Reachable from the local network**, **Password** |
| **About** | A short description, the reminder that FFmpeg is installed separately, and the NDI trademark notice |

A new project starts at 1080p, 30 fps. Sizes in a project are saved as fractions of the picture, so a project survives a change of format.

## Picture composition: graphics card or processor

LiveCraft composes the picture on your graphics card (DirectX 12 or Vulkan) when it finds a suitable one, and on the processor otherwise. **Format** tells you which: "On the graphics card: <name>" or "On the processor: <reason>".

If the card fails, LiveCraft switches to the processor by itself. The reason is shown, for example "no suitable graphics card", "<name> is only a software emulation", "graphics card lost" or "the graphics card stopped responding". When you see one of these, untick and tick **Compose on the graphics card** to try the card again.

On the processor, 1080p is fine on a desktop processor. 4K needs a DirectX 12 or Vulkan card.

## Interface language

LiveCraft speaks **English** and **French**.

- It follows your system language. If your system language is neither, it uses French.
- To change it, go to Settings, **Options**, **Interface language**, and click **English** or **Français**. The change is immediate and is remembered.
- To start in a language from the command line: `livecraft --lang en` (or `fr`). This also keeps that choice.

To add another language, see [CONTRIBUTING](https://github.com/Wiibleyde/LiveCraft/blob/main/CONTRIBUTING.md). A language is one text file in the `locales` folder.

## Where LiveCraft keeps things

| What | Where (Windows) |
| --- | --- |
| Session: your desk and settings, saved every 30 seconds and when you close | `%APPDATA%\LiveCraft\session.json` |
| The session before you last opened a project from the command line or by double-click | `%APPDATA%\LiveCraft\session.prev.json` |
| Recordings | `Videos\LiveCraft` in your user folder, unless you picked another with **Folder…** |
| Snapshots | The dialog offers `Pictures\LiveCraft` |
| Imported LUTs | `%APPDATA%\LiveCraft\luts` |
| Replay files | `%TEMP%\LiveCraft-ralenti` |
| Converted slides | `%TEMP%\livecraft-slides` |

Stream keys, the remote-control password and similar secrets are sealed with your Windows account in the session file. A copy of the file on another account cannot read them. If sealing fails, LiveCraft says "Keys and passwords could not be protected: they are not saved and must be typed again at the next start". Project files never contain keys or passphrases.

## Command line

```text
livecraft --project show.vmix             open a project, .vmix or .livecraft
livecraft --import-report show.vmix       say what a .vmix keeps, without opening it
livecraft --screenshot out.png            start, save a picture of the window, quit
livecraft --lang en                       start in English (or fr), and keep that choice
```

`--selftest`, `--soak` and `--livecheck` are checks for developers. See the [README](https://github.com/Wiibleyde/LiveCraft/blob/main/README.md).
