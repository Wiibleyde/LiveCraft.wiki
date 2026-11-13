# Outputs

LiveCraft can send the program to files, to streaming services, to other programs on the network and to extra screens. The outputs live in the bottom bar and in **Settings**.

All outputs are encoded by FFmpeg, which runs as a separate process. [[Install FFmpeg|Installing]] first.

**Before you start an output:** pick the size and frame rate in Settings, **Format**. You cannot change the format while any output is running.

## Record

The **Record** button in the bottom bar starts and stops the recorders. The gear beside it opens Settings, **Recording**.

LiveCraft has two recorders. Tick the second one to write two files at once, for example a high-quality master and a light copy.

| Setting | Choices |
| --- | --- |
| **Profile** | **Standard (container and codec of your choice)**, or an editing profile: see below |
| Container | `mp4`, `mkv`, `mov`, `ts` |
| Codec | The list your FFmpeg offers: see below |
| **Video (kb/s)** | 1000 to 100000. Recorder 1 starts at 25000, recorder 2 at 6000 |
| **Audio (kb/s)** | 64 to 320. Starts at 192 |
| **New file every (min)** | 0 to 240. `0` writes one file |
| **Audio** | **Master**, a bus (**A** to **G**), or a pair or group of buses: **AB**, **CD**, **DE**, **ABCD**, **DEFG** |

The folder is set with **Folder…** at the top of that tab. It starts as `Videos\LiveCraft` in your user folder. Files are named `livecraft-<date>-<time>-<milliseconds>-<recorder number>.<container>`.

When you stop, LiveCraft waits for the file to be finished: it ends on the first picture after the stop, with the picture and the sound up to that point, so both end together. This takes a moment, at most one second. Closing LiveCraft while recording also finishes the files first. Streams, SRT and NDI/OMT outputs stop at once.

> The `StartRecording` and `StartStopRecording` [[functions|Remote-control]] always write to `Videos\LiveCraft`, even if you picked another folder with **Folder…**.

### Codecs

LiveCraft always offers **H.264 CPU**. It adds the others only if your FFmpeg has them:

- **HEVC CPU**, **AV1 CPU**
- **H.264 NVIDIA GPU**, **HEVC NVIDIA GPU**, **AV1 NVIDIA GPU**
- **H.264 Intel**, **HEVC Intel** (Quick Sync)
- **H.264 AMD**, **HEVC AMD**

The list is read from FFmpeg when LiveCraft starts. If a codec is missing from the list, your FFmpeg build does not include it.

### Editing profiles

Each recorder has a **Profile**. With **Standard (container and codec of your choice)**, you pick the container, codec and bit rates as above. With an editing profile, those settings are hidden: the profile decides them, to give pictures that are easy to cut in an editor.

| Profile | File | Picture | Sound |
| --- | --- | --- | --- |
| **MOV ProRes 422 HQ** | `.mov` | 10 bit ProRes 422 HQ. Large files | 24 bit PCM |
| **MXF DNxHR HQ** | `.mxf` | 8 bit DNxHR HQ | 24 bit PCM |
| **AVI MagicYUV (lossless)** | `.avi` | Lossless MagicYUV. Very large files | 16 bit PCM |

Good to know:

- These need an FFmpeg with the `prores_ks`, `dnxhd` or `magicyuv` encoder. If yours lacks it, the settings warn "This ffmpeg cannot encode with <encoder>: recording will fail", and starting the recording fails at once with a clear message. Install a full FFmpeg, or choose another profile.
- There is no bit rate to set.
- MXF and AVI files are not fragmented. If a recording is cut off abruptly (LiveCraft killed, power lost), the file cannot be played. Always stop the recording normally.
- Multi-record keeps its own codec.

## Stream

The **Stream** button starts and stops streaming. The gear opens Settings, **Streaming**.

You can set up to **five destinations**. For each one:

1. Tick **Destination n**.
2. Type the **Server** address your service gave you. The field starts with `rtmp://`, and LiveCraft sends RTMP.
3. Type the stream **Key**. It is hidden, and LiveCraft joins it to the address for you.

Destination 1 has its own **Video (kb/s)** (500 to 50000, starts at 6000) and codec. Destinations 2 to 5 have **Same quality as destination 1 (single encode)**, ticked by default: they all share one encode. Untick it to give a destination its own bit rate and codec, which starts a separate encoder.

The stream carries the Master sound at 160 kb/s.

If you click **Stream** with nothing set up, LiveCraft opens this tab and says "First enter a streaming address in Settings". If a destination stops answering, a message tells you: "Streaming stopped: a destination is no longer responding". Stream keys never show on screen, even inside an error message.

> LiveCraft has not been tried against a live streaming platform yet. Test with a private or unlisted stream first.

## SRT outputs

Settings, **Outputs**, **SRT outputs** has four lines. Tick a line, type an `srt://` address and a bit rate (500 to 50000 kb/s), then click **Start SRT**. The default address is `srt://127.0.0.1:9000?mode=caller`. Put the mode (caller, listener or rendezvous) and any passphrase in the address. SRT output is H.264 with 160 kb/s sound.

Click **Stop SRT** to end it.

## NDI and OMT out

Settings, **Outputs**, **NDI and OMT outputs: the program with the Master sound**.

1. Tick **NDI**, **OMT** or both.
2. Set the **Name**. It starts as `LiveCraft`. Receivers see it after your computer's name.
3. Click **Start NDI / OMT**. Under the button you see how many connections each output has.

A new name applies at the next start. If neither box is ticked, LiveCraft says "First tick NDI or OMT in the output settings". If the sender cannot be created, it says so, and a taken name is the usual cause.

NDI and OMT need their runtimes installed. See [[Installing]].

## Multi-record

**Multi-record** (bottom bar) records **one separate file per source**, alongside the main recording.

1. Click the gear beside **Multi-record**.
2. Tick the sources. Cameras, network streams, NDI and OMT sources, screens, videos and video calls are listed.
3. Pick the **Audio** and click **Start**.

Each file is an `.mp4` in the recording folder, named after the input. It uses recorder 1's codec, with the video bit rate limited to 20000 kb/s, and 160 kb/s sound. Closing an input ends its file.

## Screens: fullscreen, external and MultiView

Three windows can show a picture on other screens. Turn them on in Settings, **Outputs**, or with the **Fullscreen** and **External** buttons.

- **Fullscreen 1** and **Fullscreen 2**: each goes to the monitor number you set. They start at monitor 2 and 3. If LiveCraft sees only one screen, they open as ordinary windows.
- **External output**: a window you can drag to another screen.

For each, you choose the picture: **Output**, **Preview**, **MultiView**, **MultiView 2 (inputs)**, or any single input. In an output window, press `F11` for full screen and `Esc` to close it.

## Snapshots

The camera icon in the bottom bar saves the program as a PNG, JPG or BMP picture. Right-click an input's gear (or choose **Input snapshot…** in the card menu) to save that input alone.

## Playlist

**Playlist** (bottom bar) plays a list of inputs on its own, with a time and a transition for each entry. In the window, add entries with **Add an entry**, set the length and transition of each, and use **Loop**, **Manual** and **Remove overlays** as needed. **Start**, **Stop** and **Next** control it.

## Checking the outputs

The **Statistics** window (bottom bar) lists each encoder with its codec and the frames written and dropped. A recording problem shows on the status line as "Recording stopped: ..." or "Recording: ...".
