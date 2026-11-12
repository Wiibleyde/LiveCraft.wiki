# Switching and layers

This page covers how pictures go on air (transitions and overlays), how to build a picture from several inputs (scenes and layers), and how to adjust a picture (colour, key, effects, position).

## Transitions

The column between the two monitors holds the controls.

| Control | What it does |
| --- | --- |
| **Go live** | Sends the preview to the output with the **quick play** transition |
| **Cut** | Swaps preview and program at once |
| Four transition buttons | Each runs its own effect and length. The small arrow beside a button sets its length (50 to 10000 ms) and its effect |
| **T-bar** | A manual transition. It uses the effect of the first transition button |
| **Fade to black** | Fades the program to black and back |

By default the four buttons are **Fade**, **Merge**, **Roller door** and **Zoom**, each one second. The quick play transition is a 500 ms **Fade**. To change it, go to Settings, **Options**, **Take on air**: pick an effect and a length (50 to 5000 ms).

**Fade to black** also mutes the sound by default. To keep the sound, untick **Fade to black also mutes the audio** in Settings, **Audio**.

### The effects

**Cut**, **Fade**, **Alpha fade**, **Merge**, **Zoom**, **Wipe**, **Reverse wipe**, **Vertical wipe**, **Reverse vertical wipe**, **Slide**, **Reverse slide**, **Vertical slide**, **Reverse vertical slide**, **Fly**, **Fly rotate**, **Cross zoom**, **Cube**, **Cube zoom**, **Barn door**, **Roller door**, and **Stinger 1** to **Stinger 8**.

A stinger is a transition made from another input, usually a video with its own motion graphics. Set it up in the **Overlays** window (bottom bar), on one of the tabs **S1** to **S8**:

- the input to play,
- **Duration (ms)** (100 to 10000),
- **Cut point (ms)**, the moment in the stinger when the picture underneath switches,
- **Under the overlays**.

### Transition buttons on a card

Each card has a **GO** button. In the card's settings, **General**, **GO button**, you can make it run quick play, one of the four transitions, or any [[function|Remote-control]].

## Overlays

LiveCraft has eight overlay channels, numbered 1 to 8, drawn over the program. A channel remembers what it showed last.

- The numbered buttons in the transition column switch a channel on with the input that is in **preview**, or off. Hover a button to see what it holds ("Last: name" or "Will take the input in Preview").
- Every card also has eight small number buttons. Click number *n* to toggle that input on channel *n*.

![The Overlays and stingers window](images/overlays.png)

Open the **Overlays** window (bottom bar) and pick a tab **1** to **8** to set a channel:

| Setting | Meaning |
| --- | --- |
| **Overlay n** | The input on this channel |
| **Full frame** or **Picture in picture** | Whether it covers the picture or sits in a box. For a box you set **Size**, **Horizontal** and **Vertical** position, and a **Border** with **Rounding** |
| **Effect** | How it comes and goes: **Cut**, **Fade**, **Zoom**, **Wipe**, **Vertical wipe**, **Slide** or **Vertical slide**, with a length in ms |
| **Closes after** | A time in ms after which the overlay leaves by itself. `0` means it stays |

The functions `OverlayInput1` to `OverlayInput8` (and `...In`, `...Out`, `...Off`, `...Last`) and `OverlayInputAllOff` do the same from [[remote control|Remote-control]] or a shortcut.

## Scenes and layers

A **Scene (layers)** is an input made of other inputs. Add one from **Add input**, then open its **Layers** tab.

- **Add a layer** adds an input as a layer (up to 10 layers).
- **Drag a layer to move it, with Shift to resize it.**
- Each layer can have a border and can be shown or hidden. The functions `LayerOn`, `LayerOff` and `LayerOnOff` show and hide layers from remote control.
- **Save as template** keeps the layout, so you can reuse it.

A scene with a full-size layer for a camera and a small layer for a second camera is a picture-in-picture. The sample project has examples: **Picture in picture**, **1 CAM**, **2 CAM** and **Holding screen**.

### Mix

**Mix (second mixer)** gives you a small mixer inside an input. In its settings you pick a **Preview** input and an **Output** input, a length in ms, and click **Cut** or **Fade**. Use it as any other input.

## Adjusting a picture

These tabs are in the settings of every input with a picture.

### Colour

**Blacks**, **Whites**, **Red**, **Green**, **Blue**, **Transparency** and **Saturation** sliders, and **Reset**.

### Correction

Colour balance for **Shadows (lift)**, **Midtones (gamma)** and **Highlights (gain)**, each with red, green and blue, and **Hue**.

### Key

Pick a key mode: **None**, **Colour**, **Green screen**, **Luma** or **Key / fill**.

- For **Colour** and **Green screen**, pick the **Colour to remove**, either with the colour box or with **Eyedropper** (then click the picture). **Green screen** also has **Auto setup** buttons (**Green 1**, **Green 2**, **Blue**), and **Spill removal**.
- **Tolerance** and **Softness** work for every mode except **Key / fill**.
- **Key / fill** takes a second input as the key: "black transparent, white opaque".

### Effects

Add any of **Gaussian blur**, **Sharpen**, **LUT** or **Alpha mask**. Each has **Strength** (except the alpha mask) and can be limited to part of the picture with **Limit to left**, **right**, **top**, **bottom**. A **LUT** or **Alpha mask** takes a file with **File…**. LiveCraft reads `.cube` and PNG LUTs. You can switch each effect off with its tick box and reorder them with **Move up**.

### Position

**Zoom**, **Horizontal**, **Vertical**, **Rotation**, **Rotate source by 90°**, and **Crop left**, **Crop right**, **Crop top**, **Crop bottom**.

The **Copy** tab copies position, colour, key and effects from another input.

## Check the picture

- **Safe areas** (preview monitor header) steps through the guides: off, margins, 80 %, 90 %, a grid, and a 9:16 vertical frame.
- **Waveform and vectorscope** (preview monitor header) opens a scope window with **RGB**, **Luma**, **Parade** and **Vectorscope** views.
