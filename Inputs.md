# Inputs

An input is anything that can be in preview or on air: a camera, a file, a title, a scene. To add one, click **Add input** at the bottom left. You can also drag files onto the window.

Each input is a card. Double-click a card, or click its gear, to open its settings. The settings window has these tabs: **General**, **Colour**, **Key**, **Correction**, **Effects**, **Position**, **Layers**, **Triggers**, **Audio** and **Copy**. The **General** tab also holds the settings of the input's own kind, described below. See [[Switching and layers|Switching-and-layers]] for the picture tabs and [[Audio]] for the sound tab.

## The Add input menu

| Menu entry | What you get |
| --- | --- |
| **Video…** | One or more video files |
| **Video list…** | Several files played one after the other |
| **Camera** | A list of the cameras the system reports ("No camera found" if none) |
| **Network stream (SRT, RTMP, RTSP, TS)** | A stream from an address |
| **NDI**, **OMT** | A source found on the network, or one typed by name |
| **Web page** | A web page, drawn by a browser |
| **Video call** | A remote guest in a browser. See [Video calls](Video-calls) |
| **Screen capture** | Your screen |
| **DVD** | A drive, a `VIDEO_TS` folder or an `.iso`. See [Slides and DVD](Slides-and-DVD) |
| **Image…** | A picture (png, jpg, jpeg, webp, bmp) |
| **Photos (folder)…** | A folder of pictures shown as a slide show |
| **PowerPoint presentation…** | A presentation. See [Slides and DVD](Slides-and-DVD) |
| **Image sequence…** | Numbered pictures played as a video |
| **Audio input** | A microphone, or **System audio** |
| **Audio file…** | mp3, wav, m4a, flac, ogg or aac |
| **Title** | **Lower third**, **Centred**, **Ticker**, **Countdown** or **Custom…**. See [[Titles]] |
| **Scene (layers)** | An input made of other inputs. See [Switching and layers](Switching-and-layers) |
| **Mix (second mixer)** | A small second mixer you can use as an input |
| **Telestrator** | A drawing layer you draw on while live. See [[Titles]] |
| **Virtual set** | See [Virtual sets](Virtual-sets) |
| **Video delay** | Shows another input again a little later, with its sound. See [Video delay](#video-delay) |
| **Colour and bars** | **Colour**, **Colour bars**, **Animated bars**, **Clock**, **Test tone** |

A new input is added to the tab (category) you are looking at, if you are on one.

Dropping files on the window does the same: a picture becomes an image, a sound file an audio file, a folder a photo input, a presentation a PowerPoint input, a DVD folder or `.iso` a DVD, and anything else a video. Dropping a `.livecraft`, `.regie` or `.vmix` project opens it (after asking, if the desk is not empty).

## Files

### Video

On the card, **Loop** repeats the file, and play, pause and restart sit next to **GO** and **Cut**. In the settings:

- **Loop playback**
- **speed** from 0.1 to 4
- **Mark in here**, **Mark out here** and **Clear** to play only a part
- the position bar and play controls

On the **General** tab, three boxes decide what happens when the input goes on and off air: **Play when put on air**, **Restart from the beginning**, **Pause when taken off air**. By default it plays when put on air and pauses when taken off air, and does not restart.

Files heavier than 1080p at 60 frames per second, and network streams, are decoded on the graphics card, and decoding falls back to the processor by itself if the card fails. You can turn this off in Settings, Options: **Decode on the graphics card**.

### Video list

In the settings, each file has a check box to enable it, **Move up**, **Remove**, and you can **Add files…**. Options: **Auto next**, **Always the first**, **Loop**, **Shuffle**.

### Image sequence

Pick the first file. Its name must end with a number, or you get "The file name must end with a number". Set **frames per second** (1 to 120) and **Loop**.

### Photos

Pick a folder. **seconds per photo** sets how long each stays (0 means manual). To move between photos, right-click the card and pick an **Item** number, or use the `NextPicture` and `PreviousPicture` [[functions|Remote-control]].

### Image and audio file

An image has a **Change image…** button to swap the file. An audio file has play controls and **Loop playback**.

## Live sources

### Camera

Pick the camera in the settings (it is named from the list Windows gives through DirectShow). If it has a PTZ head, type its address in **PTZ address** and click **Control…** (or right-click the card, **PTZ control…**). LiveCraft sends VISCA over IP by UDP. If you type no port, it uses 52381. The window has arrows, **Zoom +**, **Zoom -**, **Home** and saved positions (click to recall, right-click to store).

> LiveCraft has not been tried with a physical PTZ head yet.

### Network stream

Type the address in **Stream address**, for example `srt://host:port?mode=caller`. **buffer (ms)** adds delay from 0 to 5000 ms to smooth a stream. A new network input starts with `srt://` filled in.

If the source drops, the card says "Source lost, retrying…" and tries again.

### NDI and OMT

Open **Add input**, then **NDI** or **OMT**. LiveCraft searches the network ("Looking for sources…") and lists what it finds. Click one to add it. Use **Other NDI source…** (or **Other OMT source…**) to type a name by hand: in the settings, **Source** picks from the list and **Exact name** takes a full name.

If the runtime is missing, the menu says so. See [[Installing]].

### Web page

Type the address in **Page address**. **Transparent background (heavier)** keeps the page's transparency, for overlays. Web pages are drawn by Edge or Chrome, so one must be installed. A page that is not on air slows down by itself.

### Screen capture

Captures your screen. On Windows it captures every screen.

### Audio input and system audio

**Audio input** lists the microphones the system reports ("No microphone found" if none). **System audio** captures everything the computer plays. System audio and the test tone are added **muted**, so unmute them in the mixer. If a microphone is lost, the card says "Microphone lost, retrying…".

### Video call

See [[Video calls|Video-calls]].

## Generated inputs

- **Colour**: a solid colour you pick.
- **Colour bars** and **Animated bars**: test pictures.
- **Clock**: a clock picture.
- **Test tone**: a tone, for checking levels. Added muted.

## Video delay

**Add input**, **Video delay** shows another input a chosen time later, with its sound. Use it to line up a source that arrives late, to make a delayed return, or to show a moment again without setting up a [[replay|Replay]].

In its settings:

- **Delayed input**: pick the input to delay from the list (**Delay source**).
- **Delay**: the time, in milliseconds, from 0 to 10 seconds. The slider applies its value when you let go, so dragging it on air does not stutter.
- The window also tells you the longest time this delay may take, and how much memory all video delays keep together.

What to know:

- **Memory limits the delay.** LiveCraft keeps the pictures in memory, and all video delays share 3 GB. A moving source at 1080p30 can be delayed 10 s, at 1080p60 about 6.4 s and at 4K30 about 3.2 s. A delay gets what the others leave, so a longer delay or a bigger format can shorten the ones after it.
- **The sound is the delayed input's own**, after its settings and before its fader. A camera's microphone is an input of its own: give it a delay too.
- The delay has its own fader, buses and follow. It plays its source's sound whether the source is muted or not.
- It shows the finished picture of the source, with layers, colour and keys, so a delayed scene works. A delay of a delay adds up.
- **A delay can never show itself**, directly or through a layer, a key fill, a Mix, a virtual set or another delay. LiveCraft refuses such a change and says which delay, and the lists leave those inputs out.
- Changing the time or the source restarts nothing. A longer delay holds the picture and plays silence until it fills. A shorter one jumps ahead.
- If the source is closed, the delay plays out what it holds, then shows black. **Undo** points it back at its source.
- Opening another project clears what every delay kept.

[[Functions|Remote-control]] `SetVideoDelay` (`Value` is the time in milliseconds) and `SetVideoDelaySource` (`Value` is the input's number, name or key, empty for none) set them from a shortcut, a script, the web controller or the API. In the XML state the input has the type `VideoDelay`.

## Making inputs behave

On the **General** tab of any input:

| Setting | What it does |
| --- | --- |
| **Name** | The name on the card |
| **Tab** | The category it belongs to |
| **Collapse** | Folds the card to a narrow strip |
| **Mirror** | Flips the picture |
| **Click on thumbnail** | What a click on the card does. The default is **Preview**. It can be **Put on air**, **Cut**, or toggle one of the **Overlay** channels |
| **GO button** | What **GO** on the card does: **Put on air** (quick play), **Transition 1** to **Transition 4**, or **Function**, which runs any [function](Remote-control) with a value |

The **Triggers** tab runs [[functions|Remote-control]] automatically, in order, when something happens to this input: **Goes on air**, **Leaves air**, **Overlay on**, **Overlay off**, **Playback finished**, **Countdown finished**, **Countdown: time elapsed**, **Countdown: time remaining**, **Playback: time elapsed**, **Playback: time remaining**. Each trigger has a function, an input, a value, and a delay in milliseconds.

Right-click a card and choose **Duplicate (virtual input)** to make a second input on the same source, named "<name> (virtual)". Closing an input with × can be undone with **Undo** in the top bar.

The **Copy** tab copies position, colour, key and effects from another input.

## When an input shows a message

A short message on the card tells you what is wrong. The usual ones are in [[Troubleshooting and FAQ|Troubleshooting]].
