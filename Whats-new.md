# What's new in 0.1.0-alpha.2

This page lists what changed since [0.1.0-alpha.1](https://github.com/Wiibleyde/LiveCraft/releases/tag/v0.1.0-alpha.1).

## New

- **Video delay input.** Shows another input again a little later (0 to 10 s), with its sound. See [Inputs](Inputs#video-delay).
- **Show clock.** A new production clock type, **Show**, with **Start**, **Pause** and **Reset**, and four functions to drive it. See [Titles](Titles#the-show-clock).
- **Editing recording profiles.** **MOV ProRes 422 HQ**, **MXF DNxHR HQ** and **AVI MagicYUV (lossless)**, for pictures that are easy to cut. See [Outputs](Outputs#editing-profiles).
- **Update check.** LiveCraft tells you when a newer version is out, once a day at most, and you can turn it off. Nothing is downloaded. See [Settings and languages](Settings-and-languages#about-version-updates-and-ffmpeg).

- **One window.** Opening a `.livecraft` file while LiveCraft runs hands it to the open window. See [Settings and languages](Settings-and-languages#one-window-at-a-time).

## Better

- **Finding FFmpeg.** LiveCraft now looks in the `LIVECRAFT_FFMPEG` variable, then beside `livecraft.exe`, then on your `PATH`. Settings, **About** shows which FFmpeg is used, its version, SRT support and which hardware encoders really work, with **Check again**. See [Installing](Installing).
- **Recordings end cleanly.** When you stop a recording, its picture and its sound now end together. Stopping can take up to one second. See [Outputs](Outputs#record).

## New functions

`StartShowClock`, `PauseShowClock`, `StartPauseShowClock`, `ResetShowClock`, `SetVideoDelay` and `SetVideoDelaySource`. See [Remote control](Remote-control#functions).
