---
title: Privacy mode
---

# Privacy mode

Privacy mode takes a camera out of view without turning it off. While it is on, nobody gets its live picture, admins included, and every snapshot of it is a privacy picture. Recording and detection keep running unless you pause them too.

Only admins switch it. [Automations](/automations/), [MQTT](/admin/mqtt), the [Home Assistant integration](/home-assistant/integration) and the [Apple TV app](/install/tv) can switch it as well, so "privacy while someone is home" is a geofence trigger with a camera control action.

## Turning it on

In the **General** section of the [camera settings](/cameras/settings):

- **Privacy mode.** Turns it on for this camera.
- **Privacy mode pauses recording.** Nothing is recorded or detected while privacy mode is on. The camera keeps its slot. **Pause recording** under Recording is separate: it stops only recording, with or without privacy mode.
- **Ends.** After 1 h, after 8 h, or no end. At the end, privacy mode turns off by itself.

An admin ends it from the player too, with **End privacy mode**. In an automation, the camera control action has **Privacy Mode** and **Privacy Mode Pauses Recording**.

## While it is on

- **Live view.** Players, [share links](/cameras/shares), cast and the apps show the privacy picture instead of the stream. A stream that is open when privacy mode starts ends.
- **Snapshots.** Cards, the API, MQTT, Home Assistant and [HomeKit](/plugins/homekit#good-to-know) get the privacy picture.
- **Other apps.** Apps that read the camera through its RTSP restream, the [ONVIF](/cameras/onvif-export) or the [RTMP](/admin/streaming#rtmp) export, another NVR for example, keep their stream. Privacy mode covers camera.ui, its apps and its plugins. Remove the camera in the other app if it must not see it.
- **Notifications.** Admins keep getting them, without a picture. Other users only hear from the doorbell and other sensors such as smoke, not from detections.
- **Recordings and events.** What the camera recorded while privacy mode was on is for admins only. Other users see nothing from that time in the timeline, events, episodes, search and exports, and the assistant leaves it out for them too. This stays after privacy mode ends.
- **Detection sensors.** While privacy mode is on, other users don't see what the camera's motion, object, face, plate and audio sensors report. Their history from that time stays hidden from them after privacy mode ends.

## Privacy mode or disabled

A [disabled](/cameras/settings#settings) camera stops streaming, detecting and recording, and starts again from scratch when you enable it. Privacy mode only hides the camera. Turned off, the live picture is back right away.

## Next steps

- **[Camera settings](/cameras/settings)** — everything else per camera.
- **[Automations](/automations/)** — switch privacy mode by time, presence or a sensor.
