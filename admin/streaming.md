---
title: Streaming
---

# Streaming

**Settings → Streaming** (admins only) sets what the streaming engine offers other apps: the camera streams over RTSP, the ONVIF server, the RTMP server, WebRTC for live view and the HomeKit port. Most changes apply while everything keeps running. A new RTSP or WebRTC port restarts the streaming engine, the page asks first, and live views and recordings pause for a few seconds. Without host networking in Docker, publish a changed port as well.

## RTSP

Other apps take each camera stream over RTSP, on port 2001 by default.[^desktop] A camera's settings show the RTSP URL of each of its streams under **Streaming**.

- **Username** and **Password.** The login other apps use for the streams. A new installation starts with the username `cameraui` and a random password. An installation that still used `admin` and `admin` gets a random password with its update and keeps the username. Apps that use the old login need the new one.
- **Default query.** What an app gets when its RTSP URL asks for nothing else: **Video and audio** by default. The other choices narrow it to the video or to MP4 codecs, or widen it to every audio track or every track. **Own query** takes any query the streaming engine understands.

## ONVIF

**ONVIF server** starts the ONVIF device with all cameras, on port 2005 by default, and **Address** shows what other apps enter. A camera gets a device of its own in its settings under **Streaming**. See [ONVIF export](/cameras/onvif-export).

## RTMP

**RTMP server** starts the RTMP server, on port 2003 by default. Apps send RTMP streams to camera.ui or take camera streams from it, with **Address** followed by the name of a stream, as in its RTSP URL. The RTMP server has no login: while it is on, anyone on your network can take the camera streams and send their own. A camera's settings show the addresses of its streams under **Streaming**, and its streams stay off the RTMP server when you switch off **RTMP** there.

## WebRTC

**Port** is where live view over WebRTC connects, 2004 by default. **Addresses** adds addresses with port that the apps try as well, a hostname or a second IP for example. `stun:2004` adds the server's public address. **Relay through cameraui.com** and the **STUN** and **TURN** servers on the same card are explained under [Remote access](/remote/#webrtc).

## Other ports

**SRTP (HomeKit)** carries the video of the [HomeKit](/plugins/homekit) plugin, port 2002 by default. The port has to be free on the machine.

## Advanced

**Edit go2rtc.yaml** opens the streaming engine's file for what the page doesn't cover. The save asks first and restarts the streaming engine when a change needs it. camera.ui writes the camera streams and the ONVIF camera list into the file itself, edits there don't last.

[^desktop]: The desktop app adds 100 to every default port, so RTSP is on 2101, WebRTC on 2104 and so on.
