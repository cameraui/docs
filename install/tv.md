---
title: Apple TV
---

# Apple TV

The Apple TV app puts your cameras on the big screen: a live wall, your events with playback, and your sensors.[^license] It connects to a server running elsewhere (the [desktop app](/install/desktop) or a [server install](/install/)).

<Shot src="/img/install/tv-app.png" alt="The camera.ui Apple TV app" />

## Download

Currently in **beta**. Join through [TestFlight](https://testflight.apple.com/join/XWw3pmVN): install Apple's TestFlight app on your Apple TV, then open the invite.[^appstore]

| Platform | Requirement |
|---|---|
| Apple TV | tvOS 17 or newer |

## Connecting to your server

The app connects straight to your server, not through camera.ui Cloud.

On the same network the app lists your server by itself. You can also add one by address:

- **On your network.** Enter the server's local address, for example `https://192.168.1.20:3443`.
- **From anywhere.** Enter your own public address, set up with a [custom domain](/remote/custom-domain) and a [reverse proxy](/remote/reverse-proxy), for example `https://cameras.example.com`.

Sign in with your username and password, plus a two-factor code if you use one, or paste an API token.[^token]

The app verifies the server's certificate. From the first sign-in on it accepts only the certificate it saw then, others signed by the server's own certificate authority, and publicly trusted ones. For any other certificate the status at the top shows **Certificate changed**: choose **Sign out** under **Settings** and add the server again to accept the new one.

When the server no longer accepts the sign-in, after a password change for example, the status at the top shows **Signed out**. Choose **Sign out** under **Settings** and add the server again. The same applies after a [backup restore](/admin/backup#restoring) as a copy, and after a move when the server's address changed.

You can add several servers and switch between them under **Settings → Switch server**. With a single server the app opens it right away. With several it starts on the server picker, unless **Open at launch** in one server's settings is set to **This server**.

## Around the app

- **Home.** The latest activity up top, plus camera and storage status and today's event count. Selecting a notification opens its recording. Recent activity follows the [Recent Events filter](/cameras/home) of your account.
- **Camview.** A live wall of your cameras. Grid or mixed layout, rearrangeable tiles, fullscreen per camera. A tile glows and shows icons while its camera sees something, like the [web Camview](/cameras/camview#what-a-camera-is-seeing). **Fill wall** drops the borders and fills the screen, **Whole picture** letterboxes each camera in its tile instead of cropping it. Both are remembered per view.
- **Events.** Your events grouped by day, with filters for persons, faces, vehicles, animals, doorbell, sensors, sounds, and motion. Selecting one plays it back from that moment. **Filter** narrows the list to cameras or rooms and to favorites, under All to events or episodes, under Sounds to single sounds, and under Vehicles to type and color. Each Apple TV keeps its own choice.
- **Episodes.** [Episodes](/detection/episodes) show up as mosaic cards among your events and on the Home screen. Opening one plays the whole story and switches cameras by itself. Left and right jump between cameras.
- **Talk back.** In the fullscreen player, the microphone button speaks through the camera, if the camera supports two-way audio.
- **PTZ.** A camera that can pan, tilt or zoom gets a move button in the player. Hold a direction to keep moving, a short press nudges. Home position and presets appear when the camera has them. Admin accounts only. See [PTZ & autotrack](/sensors/ptz).
- **Privacy mode.** A camera in [privacy mode](/cameras/privacy-mode) shows a privacy cover instead of its live picture, its recordings still play. In the player, admin accounts turn it on with the eye button and end it with **End privacy mode**.
- **Top Shelf.** With the app in the top row of the Apple TV home screen, the Top Shelf shows your newest detections. **Settings → Top Shelf** picks the cameras whose events appear there, per Apple TV.
- **Language.** The app speaks English and German and follows your Apple TV's language. **Settings → Language** picks one for this Apple TV.

Playback follows each camera's [playback source](/recording/timeline-playback#playback-quality), episodes included. On Auto a gap in the high recording plays the next quality that has footage, the same as in the web interface.

### Sensors

The Sensors page lays out every sensor as a tile, grouped by type, with its current state.[^sensors] Switching them takes an admin account, other accounts see states and history only.

- **Click to switch.** Lights, switches, outlets, fans, air purifiers, humidifiers and chimes switch on select, a scene runs, and a robot vacuum or mower starts or pauses. Locks only lock on a click, garages, covers and valves only close, a sounding siren turns off, and a display clears what it shows. Unlocking, opening, sounding a siren and disarming take the panel.
- **Hold for the panel.** Holding select, or pressing play/pause, opens the panel with every control the device offers (brightness and color, volume, modes and target temperature, speed, position, sources, presets) and its last 24 hours. Sensors without a click action open it on select.
- **Live.** Sensors and states update as they change on the server.

## Updates

During the beta the app updates through TestFlight.

If the server or its recording plugin is older than the app needs, the app shows an **Update needed** screen naming what to update. Update it on the server, then reopen the app.

[^license]: An active camera.ui subscription covers recording (NVR) and the features built on it, such as playback. Live view is free.
[^appstore]: The app moves to the App Store with the public release.
[^token]: Create an [API token](/admin/security#api-tokens) in camera.ui under Settings, Account, API tokens.
[^sensors]: These are the same sensors as the web Sensors page. Detection sensors tied to a single camera stay hidden here.
