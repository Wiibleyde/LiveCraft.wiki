# Opening vMix projects

LiveCraft can open `.vmix` project files, so that you can bring an existing show over and carry on. This is a convenience for moving your own work. LiveCraft is not affiliated with or endorsed by the makers of vMix. The `.vmix` format is not published: LiveCraft reads it from project files its authors were given, so some things are not understood yet.

## How to open one

- **Open**, **Open…** in the top bar, and pick the file (the file type list includes `.vmix`).
- Or drop the file on the window, or start LiveCraft with `livecraft --project show.vmix`.
- **Add the inputs of a project…** merges a `.vmix` into the desk you already have.

**Your file is never changed.** It opens as an unnamed copy: **Save** asks for a new `.livecraft` name. LiveCraft shows a window, **vMix project opened**, with the numbers of inputs, layers and overlays, and three lists:

- **Unknown inputs, kept empty**: inputs of a type LiveCraft does not read. They stay as empty scenes with their name, so numbering and references stay right.
- **Missing files**: videos, images or presentations whose files are not on this computer.
- **Good to know**: notes on what was changed or left out.

## Look first, without opening

```text
livecraft --import-report show.vmix
```

prints a summary and the same lists, then exits. It starts nothing else, so it is safe to run on any file.

## What comes across

| Kept | Notes |
| --- | --- |
| Output size and frame rate | |
| Inputs and their names, in order | Videos (with loop, range and speed), images, presentations, audio inputs, colours and colour bars, web pages, network streams and SRT streams (the address is rebuilt, including latency, stream id and passphrase) |
| Scenes and layers | Positions, borders and hidden layers, up to the first ten layers |
| Overlays | Which input is on which of the eight channels, and what each channel showed last |
| Tabs (categories) | Names, colours, and which input is in which |
| Preview and program | The state you left them in |
| Folded cards | |
| Audio | Volume, mute, balance, auto mix, headphones, delay, gain, bus on or off for Master, channel, mixer visibility, equaliser, compressor and noise gate |
| Colour and picture | Black and white points, red, green and blue, transparency, saturation, hue, lift, gamma, gain, cropping, colour key and luma key |
| Effects | Gaussian blur and LUTs. A LUT file is used from its own place if still there, else from the copy stored in the project, which LiveCraft puts in `%APPDATA%\LiveCraft\luts` |
| Production clocks | The type, when it is a time or a time left |
| Recording folder | Recorder 1 gets the folder of the project's recording file |
| Titles | The text, subtitle, colour, font, size and presets, on a simple remade title |

## What does not come across

- **Inputs of other types** become empty placeholders (see above). Cameras, NDI sources and some other types are not read by this version.
- **Animated title templates**: the text is kept on a simple remade lower third or centred title ("title rebuilt without the original graphic template").
- **Effects other than blur and LUTs**: skipped, with a note per effect.
- **Embedded LUTs that cannot be recovered**: skipped, with a note.
- **Triggers**: not imported, with a note per input.
- **Streaming destinations**: left behind on purpose, because they can hold private keys. Type them again in Settings, **Streaming**.
- **Screen captures** come in as capture of the whole screen, not of a single window.

## After opening

Check each input: open its card, see that its source is where you expect, and test the sound. Then **Save as** a `.livecraft` file. If a project opens badly, tell us what is missing, without posting files that hold stream keys or passphrases. See [CONTRIBUTING](https://github.com/Wiibleyde/LiveCraft/blob/main/CONTRIBUTING.md).
