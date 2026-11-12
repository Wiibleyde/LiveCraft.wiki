# Linux and macOS

LiveCraft runs on Linux and macOS **from source**, as an experiment. There are no packaged builds for them yet. It has run on Linux under WSL. On macOS it is only built and tested by CI so far.

To build and run it, follow the [README](https://github.com/Wiibleyde/LiveCraft/blob/main/README.md): you need Rust (edition 2024) and FFmpeg on your `PATH`, then:

```sh
cargo run --release
```

The README's [Platforms](https://github.com/Wiibleyde/LiveCraft/blob/main/README.md#platforms) section lists what each system uses for cameras, audio, screen capture and secrets, and what to install (ALSA headers and `pkg-config` on Linux, FFmpeg from Homebrew on macOS). The first time on macOS, allow the camera, the microphone and screen recording for the terminal or the app that starts LiveCraft.

Known differences:

- On Linux under Wayland, screen capture goes through XWayland and only sees windows of X programs. Without X11 or XWayland you get "Screen capture needs an X11 or XWayland session".
- On macOS, if screen recording is not allowed you get "No screen to capture: allow screen recording".
- Your session lives in `~/.config/LiveCraft` on Linux (or under `XDG_CONFIG_HOME`) and in `~/Library/Application Support/LiveCraft` on macOS. Recordings go to the `Videos` (Linux, in your language's folder name) or `Movies` (macOS) folder, under `LiveCraft`.
- Other things on this wiki, such as the Windows installer, the two CPU builds and Windows-specific paths, apply to Windows only.

Please tell us how it goes through an [issue](https://github.com/Wiibleyde/LiveCraft/issues).
