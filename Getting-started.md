# Getting started

This page takes you from an empty desk to a recording and a stream. It assumes you have [[installed LiveCraft and FFmpeg|Installing]].

The first time you start LiveCraft, you get an empty desk, in a 1080p, 30 frames per second output.

> **No camera at hand?** Use **Open**, then **Open the sample project** (top bar). It loads a worked example with test inputs (colour bars, moving bars, titles, scenes and a clock) that needs nothing installed. You can follow most of this page with it.

## 1. Know the three places that matter

- **Preview** (left monitor, orange header) is what you are getting ready.
- **Program** (right monitor, green header) is what goes out: to the recorder, to the stream, to every output.
- **Input cards** (bottom left) are your sources. A card header is green when the input is in program, orange when it is in preview, and blue otherwise.

The column between the monitors holds the transition buttons. The [[The desk|The-desk]] page describes the whole screen.

## 2. Add inputs

There are three ways:

- Click **Add input** at the bottom left, then pick a kind from the menu: video, camera, screen, web page, title, and so on. Each kind is described in [[Inputs]].
- Drag files from Windows Explorer onto the LiveCraft window. A video, an image, an audio file, a folder of photos, a presentation or a DVD folder each become the matching input.
- Open a saved project (see step 8).

A new input appears as a card. Cameras and microphones that Windows lists show up in the **Camera** and **Audio input** sub-menus.

## 3. Put an input in preview, then on air

1. Click a card once to put it in **preview**. Or press the number key `1` to `9` for the first nine inputs.
2. Take it to program with one of these:
   - **Cut** (in the column, or `Space`) swaps preview and program at once.
   - **Go live** (or `Enter`) sends preview to program with the quick play transition. By default that is a half-second **Fade**.
   - One of the four **transition buttons** (by default Fade, Merge, Roller door and Zoom, one second each) runs that effect. Click the small arrow beside a button to change its effect and its length.
   - Drag the **T-bar** for a manual transition.
3. Shortcut for speed: `Shift` plus a number key takes that input straight on air with the quick play transition. The **Cut** button on a card cuts that input to program without touching preview.

**Fade to black** fades the program to black. It also mutes the sound, unless you turn that off in Settings, Audio.

## 4. Check the sound

Every input that has sound appears in the audio mixer at the bottom right. Microphones are heard whether or not they are on air. Files, cameras, streams and guests follow the picture: you hear them while they are on air. The test tone and system audio are added muted. See [[Audio]].

The **Master** strip on the left of the mixer is what recordings and streams carry by default. Watch its meter.

## 5. Set the output format

Open **Settings** (top right), then the **Format** tab. Pick a size (480p, 720p, 1080p, UHD, 4K DCI or Vertical HD) and a frame rate (24, 25, 30, 50 or 60), then click **Apply**. You cannot change the format while a recording, stream or other output is running.

The same tab says whether the picture is composed on your graphics card or on the processor.

## 6. Record the program

1. The bottom bar has a **Record** button. Click it to start. A timer runs on the button and the status line says where the file goes.
2. Click it again to stop. If the padlock is closed, stopping is refused until you open it.

By default, recorder 1 writes an `.mp4` with H.264 on the CPU at 25000 kb/s video and 192 kb/s audio, in `Videos\LiveCraft` in your user folder. Files are named like `livecraft-20261112-101500-123-1.mp4` (date, time, milliseconds, recorder number).

To change the container, codec, bit rates, folder or to cut the file every so many minutes, click the small gear at the left of the **Record** button, or open Settings, then **Recording**. There are two recorders: tick the second one to write two files at once.

See [[Outputs]] for the details.

## 7. Stream the program

1. Open Settings, then **Streaming**.
2. Tick **Destination 1**. Type the **Server** address your streaming service gave you (it starts with `rtmp://`) and the stream **Key**. The key is hidden as you type.
3. Click **Stream** in the bottom bar.

If no destination is ticked and filled in, LiveCraft opens this tab and says "First enter a streaming address in Settings". You can have up to five destinations. See [[Outputs]].

> LiveCraft has not been tried against a live streaming platform yet. Test with a private or unlisted stream first, and tell us what happens.

## 8. Save your work

- **Save** and **Save as** (top bar) write a `.livecraft` project file. A project file never contains stream keys or passphrases.
- **Open** has three entries: **Open…**, **Add the inputs of a project…** (merges another project into this one) and **Open the sample project**.
- **Last** reopens the last project you saved or opened.
- LiveCraft also saves your session by itself every 30 seconds and when you close it, so a crash does not lose the desk. See [[Troubleshooting and FAQ|Troubleshooting]] for where.

## 9. Lock the dangerous buttons

The **padlock** at the bottom right protects sensitive buttons while you are live. When it is closed, you cannot stop recording, streaming or multi-record, close an input, or start a new or different project.

## Where next

- [[Inputs]] to add everything you need.
- [[Switching and layers|Switching-and-layers]] for overlays, scenes and picture-in-picture.
- [[Titles]] for names and tickers.
- [[Remote control|Remote-control]] to run the desk from a phone or tablet.
