# Video calls

A **Video call** input brings a remote guest into your show. The guest opens a link in an ordinary browser and sends their camera and microphone. They see the program as it goes out, and hear the sound you choose. They install nothing.

> Video calls are new in this alpha. Try one before the show, with the real guest and their real connection.

## What you need

- **Microsoft Edge or Google Chrome** on the computer that runs LiveCraft. The call is received by a hidden browser. Without one, the input says "Browser unavailable".
- A guest with a camera and microphone, and a modern browser.

## Add a guest

1. Click **Add input**, then **Video call**. The input is called **Guest** and its settings open.
2. Under **Link to send the guest**, click **Copy link**, and send the link to the guest.
3. The status says **Waiting for the guest** until they join, then **Guest connected**.

The guest opens the link, reads "You are a guest on a show. Your browser will ask for your camera and microphone.", clicks **Join**, and allows the camera and microphone when the browser asks. They have buttons to mute the microphone and to turn the camera off. If the connection drops, they get **Reconnect**. If the browser refused the camera, they get "Try again".

The guest's picture and sound arrive as an input like any other: put it in preview, take it on air, use it in a scene. See [[Inputs]] and [[Switching and layers|Switching-and-layers]].

## Which link works for whom

The link looks like `https://<address>:8088/call/<secret>`. It always uses **https**, because browsers refuse to open the camera on plain http. Port 8088 is the same one as the [[remote control|Remote-control]].

| Where the guest is | What to do |
| --- | --- |
| On this computer | Nothing: the default link uses `127.0.0.1` |
| On your local network | Settings, **Web control**: tick **Reachable from the local network**, then restart LiveCraft. The link then uses this computer's address on the network |
| On the Internet | Fill **Address in the link** with your public name or address, with port 8088 open to this computer, **or** with the address of an https relay |

Until you tick **Reachable from the local network**, the settings warn: "Only this computer can open this link. For a guest elsewhere, tick “Reachable from the local network” in Settings, Web control, then restart."

**The certificate warning.** LiveCraft makes its own https certificate for each run. The guest's browser does not know it and will ask them to accept it before opening the camera. Tell your guest to expect that.

A guest link only opens that guest's page and call. It never gives access to the controls, and it needs no password even when you have set one for remote control. Plain http from another computer is refused unless the address in the link starts with `https://` (a relay that took the guest's https itself).

**New link** makes a new secret. The old link stops working and the guest is disconnected. Use it when a link has leaked, or between shows.

### Guests outside your network

Open **Guests outside the local network (STUN, TURN)** in the input settings. Type one or more STUN or TURN addresses separated by spaces, for example `stun:stun.example.org:3478`, and a TURN user and password if the server needs them.

> The TURN user name and password are written into each guest's page, where the guest can read them. Use a TURN account kept for calls, or short-lived credentials.

## What the guest sees and hears

The guest sees the program picture, at a small size (640 pixels wide, 15 frames per second) so that a weak connection can follow. Under the picture, the page says "You are connected to the studio. Above is the show as it goes out."

What the guest **hears** is the **Sound sent back to the guest** setting:

| Choice | Meaning |
| --- | --- |
| **Master without the guest** | The main mix without the guest's own voice. This is the default |
| **Bus A** to **Bus G** | A mix you build for the guest |
| **No sound** | Nothing |

The default avoids the classic problem: if the guest heard the full Master, they would hear their own voice coming back a moment late.

## The guest's sound in your show

The guest's microphone is an input with sound. Like other remote sources it **follows on air** by default, so you hear it while the guest is in program, an overlay or a scene on air. If you want to hear the guest while they are not on screen, turn **Auto mix** off for that input in the mixer. See [[Audio]].

## Good to know

- A call input can be recorded on its own with [[Multi-record|Outputs]].
- **Duplicate (virtual input)** on a call gives the copy a link of its own.
- Keeping video call guests on the shared clock, as files and cameras are, is an open item on the [roadmap](https://github.com/Wiibleyde/LiveCraft/blob/main/ROADMAP.md).
