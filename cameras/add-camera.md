# Adding a camera

There are two ways to add a camera: let camera.ui **discover** it, or **add it manually** with its stream URL. Both start from the **Cameras** page.

## Before you start

- The camera is on the same network as your server.
- For network discovery, enable **ONVIF** in the camera's own settings.
- Have the camera's **username and password** ready. For a manual add, also have its **RTSP URL** (from the camera's manual or app).

## Discover a camera

The Cameras page lists devices that have been **discovered**, ready for you to add. A camera shows up here when camera.ui's built-in discovery finds it on your network (ONVIF and other protocols), or when a [plugin](/plugins/) that manages cameras reports one. Cameras you have already added appear under **Adopted cameras**. Discovery and adding are for admins; other users open the same **Cameras** page as a plain list and tap through to any camera.

1. Open **Cameras**. Discovery runs automatically. If a camera doesn't appear, select **Rescan**.
2. Select a camera under **Discovered**. If asked, enter **username** and **password** (a few cameras use a PIN) and select **Connect**.
3. **Confirm camera** shows what camera.ui read from the camera step by step: **Camera** with name and room, [Operation](#operation), **Sources** and [Plugins](#plugins). Adjust them if needed, **Next** moves on.
4. On the last step select **Add camera**. The camera moves to **Adopted cameras** and its settings open.

A plugin also tells camera.ui whether a camera runs on battery, streams through a cloud or is a doorbell, and the dialog starts from that.

**Hide** in a device's menu hides it, **Show … hidden devices** brings it back. The dots at the bottom right select in both lists, to remove several adopted cameras or hide several discovered devices at once.

<Shot src="/img/cameras/discovered-devices.png" alt="Cameras page with discovered devices" />
<Shot src="/img/cameras/connect-dialog.png" alt="Connect dialog with username and password" />

## Add a camera manually

For cameras that aren't discovered, or to set up streams yourself, select **Add camera** on the Cameras page.

1. Give the camera a **Name**, change the **Room** if needed, and select **Next**.
2. Check [Operation](#operation) and select **Next**.
3. Under **Sources**, set up at least one stream:
   - Pick a **Source role**: **High resolution**, **Mid resolution**, or **Low resolution** for streaming, or **Snapshot** for stills. At least one streaming role is required.
   - The **Source name** follows the role, for example `main` for High resolution and `sub` for Low resolution. Change it if you like.
   - Paste the full stream **URL** including the protocol, for example `rtsp://user:pass@192.168.1.50:554/stream`. camera.ui detects the protocol from the URL and shows **Detected protocol** under the field. Use the **(i)** button next to the field for protocol-specific help, or **Test camera source** to preview a frame.
4. The **+** next to the URL adds another URL to the same source. For a second source, for example a low-resolution stream for fast scrubbing, select **Another source** below the sources. It starts with the next free role.
5. Select **Next**, choose the [plugins](#plugins) and select **Add camera**. The camera's settings open.

**Back** takes you to the previous step.

::: tip
The **NVR** plugin, if installed and enabled, is activated for every new camera automatically, whether you added it manually or adopted it from **Discovered**. Recording then starts on its own as long as your subscription has a free camera slot. You can change the mode or turn recording off per camera, see [Recording](/recording/).
:::

<Shot src="/img/cameras/add-camera-dialog.png" alt="Add camera dialog with sources and roles" />

### Sources and roles

A camera can have several **sources**, each with a **role**:

- **High / Mid / Low resolution** are streaming tiers. camera.ui uses the one that fits the situation, such as a low-resolution stream in a multi-camera grid and a high-resolution one at full screen.
- **Snapshot** provides still images.

One source is enough; a lower-resolution stream makes grids and playback lighter. Each source needs its own name within the camera; a name already in use is rejected with a note under the field. Once a source is saved its name is fixed.

### Source options

The dialog shows **Audio track** per source and, with more than one source, **Use for snapshot**. **Keep streams ready** under [Operation](#operation) sets hot mode and preload for all sources. The other options are in the camera's settings under **Sources**.

- **Use for snapshot.** The camera's snapshots come from this source: the cards, Home Assistant, HomeKit, automations and the API. A source with the **Snapshot** role always comes first. Without either, snapshots come from the lowest resolution stream, so turn this on for the main stream if you want sharper ones.
- **Hot mode.** Keeps the connection to the camera always active, so there's no reconnect delay when a stream is opened.
- **Preload.** Preloads the stream so the camera view opens with minimal delay.
- **Audio track.** Switched off, the audio track of this source is removed. On by default.
- **Two-way audio.** Switched off, the talk channel of this source is removed and camera.ui no longer requests it from the camera. On by default.
- **Stream timeout.** Seconds without video before the stream is reconnected. Left empty it is 5 seconds for a camera you entered yourself and 60 for a source a plugin provides, since the plugin already watches its camera.
- **Connection timeout.** Seconds the camera gets for each step of connecting. Raise it for cameras that wake up slowly, a battery model for example. Empty means 5.

With hot mode and preload on, opening a stream is near-instant, whether the camera uses H.264 or H.265.

## Operation

**Power** (**Mains** or **Battery**) and **Connection** (**Local** or **Cloud**) set how the camera runs. A stream URL of a cloud service switches **Connection** to **Cloud**.

| | Mains, local | Battery | Cloud |
|---|---|---|---|
| Activity mode | Always on | Standby | Standby |
| New picture | Regularly | Only on request | When viewed |
| Recording mode | Continuous | Ad-hoc | Ad-hoc |
| Keep streams ready | on | off | off |

A battery camera that streams through a cloud gets the battery values. Each value can be changed in the dialog and later in the camera's settings. **Keep streams ready** switches hot mode and preload for all sources.

## Plugins

The last step lists the enabled plugins that can work with the camera. It is left out when there are none.

- **Detection** is preselected, one plugin each for motion, objects and audio. With several installed for the same job, it is the one most of your cameras use. What the camera's own plugin already detects stays off.
- **ONVIF**, **Home Assistant** and hubs such as **HomeKit** stay off until you turn them on. ONVIF then needs the camera's address and login in its settings.

You can change the choice later under **Plugins → More** in the camera's settings, see [Set up sensors](/sensors/setup).

## Connection protocols

**RTSP** works with almost any IP camera and is the usual choice, while **ONVIF** powers discovery. The protocol list also covers specific brands and systems, some of which connect directly and others through a [plugin](/plugins/). See [Connection protocols](/cameras/protocols) for the full list.[^cloud]

[^cloud]: Cameras that depend on a vendor cloud (such as Ring or Nest) can be connected, either directly or through a plugin, but they are **not recommended** and **not covered by support**. Use local RTSP / ONVIF cameras for a reliable experience.
