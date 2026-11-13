# Troubleshooting and FAQ

Most problems show up as a short message on the card of an input, or on the status line at the bottom of the window (it stays about twelve seconds). The **Statistics** window (bottom bar) lists the status of every input and encoder.

## Messages and what to do

| Message | Cause and fix |
| --- | --- |
| "ffmpeg not found: install it for this source" (or "...for this output") | FFmpeg is missing. See [[Installing]]. Put `ffmpeg.exe` on your `PATH` or beside `livecraft.exe`, or name it in `LIVECRAFT_FFMPEG`, then restart LiveCraft |
| "Source lost, retrying…", "Microphone lost, retrying…", "System audio lost, retrying…" | The device or stream went away. LiveCraft tries again by itself |
| "No camera found" / "No microphone found" | The system lists none. Check that no other program holds the device, then open the **Add input** menu again |
| "Chrome, Chromium or Edge is needed for web pages" | Install Microsoft Edge or Google Chrome |
| "Web page not answering, reopening…", "Web page crashed, reopening…" | The browser behind a web input stopped. LiveCraft reopens it |
| "Neither PowerPoint nor LibreOffice is installed" | Install one. See [Slides and DVD](Slides-and-DVD) |
| "NDI runtime not found..." / "OMT library not found..." | See [[Installing]] |
| "First enter a streaming address in Settings" | Settings, **Streaming**: tick a destination, fill in **Server** and **Key** |
| "No recorder enabled" | Settings, **Recording**: tick a recorder |
| "Streaming stopped: a destination is no longer responding" | The service dropped the connection. Check the address, the key and your upload speed |
| "Port 8088 already in use" | Another program, or a second LiveCraft, holds the port. See below |
| "Locked: open the padlock to stop" | Click the padlock at the bottom right |
| "Machine overloaded" | The computer cannot keep up. See below |

## FFmpeg is not found

LiveCraft looks for FFmpeg in the file or folder named by the `LIVECRAFT_FFMPEG` variable, then in the folder of `livecraft.exe`, then on your `PATH`. Settings, **About** shows which one it found. If it says the variable does not name a usable ffmpeg, give the full path of `ffmpeg.exe` or of its folder, or remove the variable. After `winget install Gyan.FFmpeg`, close and reopen LiveCraft so that it sees the new `PATH`. To check, open a new terminal and run `ffmpeg -version`.

## SRT does not work

If an SRT input or output is set up and your FFmpeg cannot do SRT, Settings, **About** says so. An older FFmpeg may come first on your `PATH`. Install a recent one, or point `LIVECRAFT_FFMPEG` at it, then restart LiveCraft.

## A recording fails at once with "needs the ... encoder"

You chose an editing profile (ProRes, DNxHR or MagicYUV) and your FFmpeg lacks its encoder. Install a full FFmpeg, or choose another **Profile**. See [[Outputs]].

## The picture falls back to the processor

Settings, **Format**, says "On the processor: <reason>" when the graphics card is not in use. The reason is shown. It may be that no suitable card exists, that the card is only a software emulation, or that it failed. Update the graphics driver, then untick and tick **Compose on the graphics card**. On the processor, 1080p works on a desktop machine and 4K does not.

## The computer is overloaded

- Lower the output format (Settings, **Format**).
- Check that decoding on the graphics card is on (Settings, **Options**).
- Use a hardware encoder for recording and streaming if your FFmpeg offers one (see [[Outputs]]).
- Look at the **Statistics** window for the encoders' **Dropped** column.

## Where are my files?

See the table in [[Settings and languages|Settings-and-languages]]. In short: session in `%APPDATA%\LiveCraft`, recordings in `Videos\LiveCraft`.

LiveCraft does not write a log file. What it knows goes to the status line, the cards and the Statistics window.

## My session

LiveCraft saves the desk every 30 seconds and when it closes. After a crash, start it again and your desk is back, up to the last save.

- If LiveCraft is already open, a project you double-click opens in that window. If that window does not answer, the new one runs without saving the session and shows **Session not saved**. See [[Settings and languages|Settings-and-languages]].
- When you open a project from the command line or by double-clicking, the previous desk is copied to `session.prev.json` and LiveCraft says "The previous desk is kept in session.prev.json".
- If `session.json` cannot be read, LiveCraft renames it to `session.illisible.json` (it is not deleted) and starts with an empty desk.
- An older `%APPDATA%\Regie\session.json`, from when the program had another name, is read if there is no `LiveCraft` session yet.

## The firewall

By default, LiveCraft's remote control listens only on this computer. Windows may ask about the firewall when you turn on **Reachable from the local network**, give a guest a [[video call|Video-calls]] link, or use NDI, OMT or SRT. Allow the network you trust. If a phone cannot reach `http://<address>:8088/`, check that **Reachable from the local network** is ticked **and that you restarted LiveCraft**, that you used the computer's network address and not `127.0.0.1`, and that the firewall allowed it.

## Only one LiveCraft at a time

Remote control uses fixed ports, 8088 and 8099. A second copy running at the same time cannot open them and says so. Close the other copy.

## The installer

The Windows installer's wizard is in French in this alpha. The `FFmpeg.txt` file beside `livecraft.exe` is in French too.

## FAQ

**Is LiveCraft ready for a real show?** No. It is an early alpha, and has not been tried with physical cameras, capture cards, PTZ heads or a live streaming platform. Use it for tests and rehearsals, and tell us what breaks.

**Does it cost anything?** No. It is free, open source (MIT or Apache-2.0), with no account and no licence key.

**Does it run on Linux or macOS?** From source, as an experiment. See [[Linux and macOS|Linux-and-macOS]].

**Does it include FFmpeg?** No. See [[Installing]].

**Can I open my vMix project?** Yes, with limits. See [[Opening vMix projects|Opening-vMix-projects]].

**Can I stream to several services at once?** Yes, up to five destinations. See [[Outputs]].

**Can I change the remote control ports?** No. They are 8088 (web and HTTP) and 8099 (TCP).

**Why does my guest's browser warn about a certificate?** LiveCraft makes its own https certificate. See [[Video calls|Video-calls]].

## Reporting a problem

Open an [issue](https://github.com/Wiibleyde/LiveCraft/issues) and include:

- your Windows version and the LiveCraft version (v0.1.0-alpha.1 for the first alpha),
- your hardware: camera, capture card, graphics card, audio device,
- what you did, what you expected, and what happened, with any message from the card or status line,
- a screenshot of the **Statistics** window if an output is involved.

**Do not post project files or screenshots that show stream keys or passphrases.** For questions and ideas, use [Discussions](https://github.com/Wiibleyde/LiveCraft/discussions). To report a security problem, see [SECURITY](https://github.com/Wiibleyde/LiveCraft/blob/main/SECURITY.md).
