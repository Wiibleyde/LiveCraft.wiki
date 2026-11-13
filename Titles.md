# Titles, clocks and the telestrator

## Titles

Add a title from **Add input**, then **Title**. There are four built-in styles and a designer.

| Style | What it is |
| --- | --- |
| **Lower third** | A name and a subtitle at the bottom of the picture |
| **Centred** | Text in the middle |
| **Ticker** | Scrolling text |
| **Countdown** | A countdown clock |
| **Custom…** | A title you draw yourself, see below |

A new title starts with the text "Your title" and the subtitle "Subtitle". Titles have a transparent background, so you usually use them as an [[overlay|Switching-and-layers]] or as a layer in a scene.

### Editing a built-in title

Open the card's settings (double-click the card). On the **General** tab:

- **Text** and **Subtitle** (the subtitle is hidden for tickers and countdowns).
- A style switch: **Lower third**, **Centred**, **Ticker**, **Countdown**.
- **Text** colour and **Accent** colour.
- **Font**: the name of a font installed on the computer. Empty uses the built-in font.
- For a ticker, a speed in **pixels per frame** (1 to 20).
- For a countdown, a length in **seconds** (5 to 7200). New countdowns start at five minutes.

### Presets

Click **Save this text as a preset** to keep the current text and subtitle. The card shows how many presets it has. Right-click the card and pick a preset to load it into the title in one click.

### Countdown controls

Right-click a countdown card for **Start**, **Pause** and **Reset**. The functions `StartCountdown`, `PauseCountdown`, `StopCountdown` and `SetCountdown` (with a value such as `00:01:30`) do the same from [[remote control|Remote-control]].

### Changing text from outside

The `SetText` function sets a title's text. Pass `SelectedName` with a name containing "sub" (or ending in `1`) to set the subtitle instead.

## Custom titles

**Title**, **Custom…** adds a **Custom title** and opens the designer. You can reopen it from **Edit title…** in the card's right-click menu.

- **+ Text** adds a text, with size, colour and **Bold**.
- **+ Shape** adds a rectangle, with **Width**, **Height**, colour and **Opacity**.
- **+ Image…** adds a picture, with **Width** and **Height**.
- **Remove** deletes an item.

## Data sources

A title can read its text from a CSV or text file, for example scores or names.

1. Settings, **Data**, **Add a source**.
2. Click **File…** and pick the CSV or text file. The file is read again whenever it changes.
3. Set the **row** to show. Set an automatic step in seconds if you want it to move to the next row by itself (0 does not).
4. In the title's settings, tick **Linked to a data source**, then set the **source** number, the **title column** and the **subtitle column**.

## Production clocks

Two small clocks sit under the T-bar. Turn them on or off in Settings, **Options**, **Production clocks**. Double-click them to configure each one. The types are **Time**, **Event**, **Recording**, **Streaming**, **Time left** (what remains of the video in program) and **Show**. You can invert the colours, show minutes, seconds or tenths, use a 12-hour display, and set an hour offset. An **Event** clock takes a **Start** and **End** time. The other types do not pause or reset.

### The show clock

A **Show** clock counts the time of your show. In its settings it has two buttons:

- **Start**, which becomes **Pause** while it runs. Press it again to carry on from where it stopped.
- **Reset**, which sets it back to zero and stops it.

You can also drive it with four [[functions|Remote-control]], from a shortcut, the web controller, the HTTP API or a script: `StartShowClock`, `PauseShowClock`, `StartPauseShowClock` and `ResetShowClock`. They take no value. All clocks of the **Show** type share one count.

The show clock is not saved with the project or the session. It starts at zero each time LiveCraft starts, so it never shows a stale time at the next show.

## Telestrator

**Add input**, **Telestrator** adds a drawing layer. Right-click its card, **Draw…**, to open the drawing window.

- Choose a colour, **Line**, **Square** or **Circle**, and a pen size.
- Draw with the mouse. **Undo** removes the last stroke, **Clear** removes everything.
- It is drawn over the input you pick as its **Background image**, or over the output if you pick none.

You can also draw from a tablet: open `/telestrator` on the web control (for example `http://<your computer>:8088/telestrator`). See [[Remote control|Remote-control]] for how to reach it.
