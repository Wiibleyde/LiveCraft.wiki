# Audio

The audio mixer is at the bottom right of the desk. Show or hide it with the **Audio mixer** button above the cards, or with **Simple** and **Advanced** in the top bar.

![Audio settings of an input](images/input-audio.png)

## How the mixer is laid out

- **OUTPUTS** on the left: the **Master** strip, then a strip for each bus (**Bus A** to **Bus G**) that at least one input is sent to.
- **INPUTS** on the right: one strip for each input that has sound and is **Visible in the mixer**.

Every fader goes from 0 to 120 %. Each strip has a level meter.

### An input strip

| Control | What it does |
| --- | --- |
| Gear | Opens the input's **Audio** settings |
| **S** | Solo: listen to this input on the headphones |
| Follow icon | **Auto mix: follows on air.** When on, you hear the input only while it is on air |
| Speaker icon | Mutes or unmutes |
| **FX** | The input's [plug-ins](#plug-ins-clap) |
| **M A B C D E F G** | Where the input is sent. **M** is Master. A new input goes to Master only |

### Who follows the picture

Auto mix is on for files, lists, DVDs, cameras, network streams, NDI and OMT sources, and video call guests: you hear them only while they are on air (in program, in an overlay, in a transition, or inside a scene that is on air). It is off for microphones, system audio and the test tone, which are heard all the time. Turn it on or off per input.

The test tone and system audio are added muted: unmute them to hear them.

### Master and buses

**Master** is the main mix. It has a fader, a meter, a mute button **M**, **FX** for plug-ins, and a small **Headphones volume** knob.

A **bus** is a separate mix. Use one to build a mix for a guest, for a second recording, or for a monitor speaker. Each bus strip has its own fader, a mute button, **FX**, and an **M** button, **Send to Master**, that adds the bus to Master.

Recordings, streams and SRT carry **Master** by default. A recorder or multi-record can carry a bus instead, or several buses as separate tracks: see [[Outputs]].

## Settings of one input

Open the input's settings, then the **Audio** tab.

| Setting | Range or choices |
| --- | --- |
| **Gain (dB)** | -20 to 30 |
| **Balance** | left to right |
| **Delay (ms)** | 0 to 1000, to line sound up with the picture |
| **Headphones volume** | 0 to 1 |
| Channels | **Stereo**, **Left only**, **Right only** |
| **Visible in the mixer** | Show or hide the strip |
| **Pre-fader listen** | Hear the input on the headphones before its fader |
| **Compressor** | **Ratio** and **Threshold (dB)** |
| **Noise gate** | **Threshold (dB)** |
| **Equaliser** | Ten bands, with **Flatten** to reset them |
| **Level to each bus** | How much goes to **Master** and to each bus |

If an input has no sound, the tab says "This input has no audio".

## Output devices

Settings, **Audio** chooses where sound goes:

- **Master**: the device that plays Master.
- **Headphones (empty: default output)**: the device for solo and pre-fader listen.
- **Bus A** to **Bus G**: a device for each bus.

This is how you send a bus to a separate sound card or a monitor. The list shows **Default output** and the devices the system reports. If a device goes away, for example unplugged headphones, LiveCraft tries again every couple of seconds and sound keeps flowing to the others.

The same tab has **Fade to black also mutes the audio**.

## Plug-ins (CLAP)

You can put [CLAP](https://cleveraudio.org) audio plug-ins on any input, on any bus, and on Master.

1. Click **FX** on the strip. (For an input you can also use the end of its **Audio** tab.) A **Plug-ins** window opens.
2. Click **Add a plug-in** and pick one from the list. If it is not listed, use **Search again**, or **Choose a file…** to pick a `.clap` file.
3. In the chain, you can untick a plug-in to bypass it, move it up or down, open its own **Window**, or **Remove** it. LiveCraft shows its latency in samples and milliseconds.

Plug-in settings are saved in the project.

LiveCraft looks for plug-ins in the standard CLAP folders and in the folders named in the `CLAP_PATH` environment variable. On Windows the standard folders are `%COMMONPROGRAMFILES%\CLAP` and `%LOCALAPPDATA%\Programs\Common\CLAP`. Only plug-ins that process sound are listed. LiveCraft examines each file in a separate process, so a plug-in that crashes while being examined does not take the show down. It says how many plug-in files it could not read.

A plug-in file must be chosen on this computer before it will run. If a project asks for one that was not, LiveCraft says "This file was not chosen on this computer: pick it again or search again to allow it".

## Shortcuts for sound

The functions `Audio`, `AudioOn`, `AudioOff`, `AudioAuto`, `AudioBus`, `Solo`, `SetVolume`, `SetGain`, `SetBalance`, `SetMasterVolume` and `MasterAudio` work from [[remote control|Remote-control]] and shortcuts. Volume values are percentages, so `100` is full level and the maximum is `120`.
