---
title: Camera settings
---

# Camera settings

Admins open a camera's settings drawer with the **Settings** (cog) button on the camera.

<Shot src="/img/cameras/settings-drawer.png" alt="Camera settings drawer" />

## Overview

On top the camera's latest snapshot, the play button in its corner switches to the live picture. Below it the camera's status and device info, **Open camera** to go to its page, and a [card](/sensors/controls#cards) for each of its sensors and accessories, detection first. Under detection, a **Source** tag marks the sensor that starts the camera's events. Read-only sensors (contact, temperature, motion, and so on) show their current state, and you can operate the controllable ones right here, such as turning a light on, locking a door, or arming a security system.

## Sources

Manage the camera's stream [sources](/cameras/add-camera#sources-and-roles) as in [adding a camera](/cameras/add-camera): each source's name, role (high, mid, low resolution, or snapshot), stream URLs, and options such as hot mode, preload, and the audio track. Each source also shows its live status and the codecs the camera itself sends, with profile, level and sample rate where the camera reports them, and the video bitrate measured while the source runs, for example "H.265 · Main · 5 @ 1.4 Mbit/s" or "AAC · 16 kHz".

## Settings

The main configuration form, grouped into sections:

- **General.** Name, room, camera type, whether the camera is disabled, and [privacy mode](/cameras/privacy-mode) (also where you remove a camera). The room puts the camera on that room's page of [Home](/cameras/home#pages) and is the room the camera sits in on the [floor plan](/cameras/floor-plan). Pick one of your rooms or create one here. The delete button next to it removes the picked room: its cameras move to **Default** and the room leaves the floor plan. Moving a camera to another room takes it off the floor plan until you drag it into the new room there.
- **Branding.** Manufacturer, model, and other device details.
- **Interface.** Everything about how this camera is shown and played: the [streaming mode and source](/cameras/live-view#streaming-modes), the [playback source](/recording/timeline-playback#playback-quality) for recordings, the [activity mode](/cameras/live-view#activity-mode-always-on-and-standby), and the display aspect ratio. For the ratio, pick a preset (16:9, 4:3, 1:1, and more) or type a custom `width:height` like `21:9`. **Player format** gives the player on the camera page and in the event and episode windows a shape of its own, 16:9 or 4:3, and fills the rest with black bars. That helps with very wide cameras: the player gets higher, and a zoom has more room.
- **Streaming.** How other apps reach this camera: the RTSP URL of each stream, an [ONVIF device of its own](/cameras/onvif-export#a-device-per-camera) with its port, and whether its streams are on the [RTMP server](/admin/streaming#rtmp).
- **Detection.** Per-camera tuning for motion, object, audio, face, license plate and sensor detection: sensitivity, confidence, timeouts, triggers, the sounds that count and stationary-object handling, plus a snooze switch. Every section has a reset button next to its heading that puts that section back to its defaults. The confidence values the AI backends use come from here, so a change applies right away. Which object types the camera reports is set in **Zones**. See [Detection & AI](/detection/).
- **Recording.** Whether and how this camera is recorded: the mode, the pre-buffer, and which streams go to disk. **Pause recording** stops it for now, the camera keeps its slot. An installed NVR plugin does the recording. See [Recording](/recording/).
- **Notifications.** What this camera pushes to your phone: the camera's own on/off switch, video in push, the sensors in the opened push, which sounds and sensors notify, the cooldown and the notification speed. Which detections notify you is set in **Zones**, on the alert zones. See [Notifications](/notifications/).
- **Autotrack.** Let a PTZ camera follow detected objects automatically. See [PTZ & autotrack](/sensors/ptz).
- **Snapshot.** When the camera takes a new still image: regularly, when viewed, or only on request. See [Snapshots and how they refresh](/cameras/home#snapshots-and-how-they-refresh).
- **Zones.** Draw motion, object, alert and privacy zones, and crossing lines. See [Zones & privacy](/cameras/zones-and-masks).
- **Frame worker.** Picks the decoder hardware (CUDA, VAAPI, Quick Sync, and more) and device for this camera. Auto chooses the best available. A second decoder selection applies while the camera decodes on an assigned [worker](/admin/workers), so host and worker can use different GPUs; on Same as server the worker uses the first selection. With a worker assigned, the **Decoder** line shows where the camera decodes right now. **Main stream without GPU** forces detection onto the high-resolution stream on CPU-only systems, where it costs real processing power; with a hardware decoder the high-resolution stream is already analysed when something is detected, so leave it off.

## Plugins

Enable plugins for this camera, pick the [sensors and accessories](/sensors/) it uses, and adjust the settings a plugin offers per camera. See [Set up sensors](/sensors/setup) for the full walkthrough.
