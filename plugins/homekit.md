---
title: HomeKit and HomeKit Secure Video
---

# HomeKit and HomeKit Secure Video

The HomeKit plugin adds your cameras and sensors to **Apple Home**. Cameras stream and record through the Home app across your Apple devices; sensors appear as accessories you can see and control there.

<Shot src="/img/plugins/homekit-pairing.png" alt="HomeKit camera settings with pairing QR code" />

## What you need

- **A home hub.** An Apple [home hub](https://support.apple.com/en-us/102557) in your home. Without one there is no access from away and no HomeKit Secure Video.
- **An iCloud+ plan for HomeKit Secure Video.** The plan sets how many cameras record: one with 50 GB, up to five with 200 GB, any number from 2 TB. Recordings don't count against your iCloud storage.
- **An iPhone or iPad to add cameras.** Watching works on Mac and Apple TV too.

## Setup

1. Install and enable the **HomeKit** plugin.
2. Assign it to the cameras you want in Home, on the plugin's **Cameras** tab or from a [camera's Plugins tab](/sensors/setup).
3. Open a camera's **HomeKit settings**. Each camera is added to Home on its own, with its own **QR code** and **PIN**.
4. In the Apple **Home** app, choose **Add Accessory** and scan the camera's QR code, or enter its PIN.

Sensors share one [bridge](#the-bridge), and each [TV](#tvs-and-projectors) is an accessory of its own. They pair the same way, with the QR codes in the [plugin's settings](#bridge-and-tvs).

To pair on the device camera.ui is open on, choose **More options** in the Home app and type the PIN.

**HomeKit Secure Video** recording works once you've set it up in Home.

## Secure Video on iOS 27

Cameras with an HEVC (H.265) main stream use Apple's newer secure video services. Live view at home and away, recording and two-way audio all run on the camera's own HEVC stream without transcoding, so a 4K camera doesn't cost a CPU core. This needs iOS 27 or tvOS 27 on the devices you watch on and on the home hub.

The home hub uploads Secure Video recordings to iCloud. With **Upload recordings directly** under **Secure Video**, the plugin uploads them itself. Detection, notifications and face recognition still run on the home hub. A camera that is already in Home needs pairing again whenever you switch this, on or off: remove it from Home, **Reset Pairing**, add it again.

### The classic services

Cameras with an H.264 main stream stay on the classic HomeKit camera services, because Apple's new remote view only takes HEVC. Any other codec, MJPEG for example, uses them too, transcoded to H.264. The plugin picks the path from the main stream's codec when it publishes the camera.

If your home stays on iOS 26 or older, turn on **Force legacy path** under **Secure Video**. The camera then uses the classic services and its HEVC stream is transcoded to H.264. A transcoded picture takes the width the Home app asks for, never more than the camera sends, and keeps the camera's aspect ratio and frame rate. The bitrate follows the picture size.

### Remote view on slow connections

Away from home, a camera with a second [source](/cameras/add-camera#sources-and-roles) in **Low Resolution** or **Mid Resolution** also offers a small picture from it:

- **Secure Video.** The Home app switches to the small picture on slow connections such as LTE. It is transcoded on the server unless the source is HEVC already. Without such a source, live view over LTE shows no picture.
- **Classic services.** Remote view starts on the small picture, transcoded to H.264 when needed, and moves to the main stream without a break once the connection holds.

A transcoded small picture takes the aspect ratio set under **Interface** in the [camera settings](/cameras/settings).

## What ends up where

Whether a sensor comes across at all is the **Expose sensor** toggle on the [Sensors page](/sensors/setup#the-sensors-page). Where a sensor lands depends on its [camera assignment](/sensors/setup).

### Cameras

A camera is always its own accessory, with a motion sensor on it. camera.ui's detection feeds that motion sensor, so it works whether or not a motion sensor is assigned. A sensor assigned to the camera becomes part of the camera's accessory:

- **Motion** feeds the camera's motion sensor and gets no accessory of its own.
- **Doorbell** adds the doorbell button to the camera.
- **Battery** adds the charge level and the low-battery warning.
- **Spotlight and siren** become controls on the camera when they are the camera's own hardware. A standalone light or siren stays on the bridge, even when you assign it to a camera.

Doorbell, battery, spotlight and siren are part of it only while the camera uses them, set in its [Plugins tab](/sensors/setup#choose-the-sensors-a-camera-uses).

### The bridge

Every other sensor becomes its own accessory behind a single bridge, including motion sensors, doorbells, lights and sirens that belong to no camera. In Home the bridge is called **camera ui Bridge**, without the dot. It runs as soon as the plugin does, with or without sensors. Pair it once and every sensor you expose later joins automatically.

The sensors of a [device](/sensors/#devices) become one accessory with the device's name, manufacturer, model and firmware, the device's battery included.

Contact, occupancy, smoke, leak, carbon monoxide, carbon dioxide, temperature, humidity, illuminance, air quality, lock, garage door, switch, motion and doorbell sensors show as the Home accessory of the same kind. The others:

| Sensor | In Home |
|---|---|
| Presence | Occupancy sensor, occupied while the person is home |
| Vibration | Motion sensor |
| Glass break, access | Contact sensor that opens on a break or a granted attempt |
| Button | Programmable switch with the presses the button offers |
| Light | Light that dims within its range, with color temperature and color where it has them |
| Outlet | Outlet that shows whether something plugged in draws power, where it reports that |
| Siren | Switch |
| Chime | Switch that plays its tone |
| Display | One switch per preset, left out without presets |
| Scene | Switch that runs the scene and turns itself off |
| Robot vacuum, lawn mower | Switch that is on while it cleans or mows. Off sends it back to its dock, or stops or pauses it where it has none |
| Cover | Door or window when it is one, otherwise a window covering, with position and tilt where it has them |
| Fan | Fan with speed, direction and swing where it has them |
| Humidifier | Humidifier or dehumidifier with its target humidity |
| Air purifier | Air purifier with speed, auto mode, child lock and filter state where it has them |
| Thermostat | Thermostat with the modes it has, and a target humidity where it has one |
| Water heater | Heater that only heats, with its target temperature |
| Valve, irrigation zone | Valve or sprinkler, with run time and time left where it has them |
| Security system | Security system with only the modes it has |

The irrigation zones of one device become a single sprinkler with one valve per zone, in the order the device numbers them and zones without a number last, by name. A zone you hide in Home stays hidden.

Home shows temperatures in the unit set on the iPhone or iPad, under **Settings → General → Language & Region → Temperature**. The units set in camera.ui don't change that.

### TVs and projectors

TVs and projectors are accessories of their own, outside the bridge and whatever their camera assignment. Each one turns on and off, switches between its inputs, sets its volume and mutes where the device can, and takes play and pause from the Control Center remote. Inputs you hide or rename in Home stay that way, also when the device's source list changes.

A media player that doesn't say what it is becomes a TV too, such as a TV or Nest Hub from the Cast integration of Home Assistant. Media players that report themselves as speakers or receivers stay out of Home, the plugin's log names them.

## Fast streaming

Opening a camera in Home takes a few milliseconds, with H.264 or H.265, as long as the source is kept ready: enable [hot mode and preload](/cameras/add-camera#source-options) on the cameras you bridge.

Hot mode on the main stream also decides whether HomeKit Secure Video recordings include the seconds before an event. Without it the camera is not kept connected, a recording opens the stream when the event starts and has nothing from before. Plugins switch hot mode off for battery cameras, so they can sleep.

The picture in Home follows the camera's [snapshot setting](/cameras/home#snapshots-and-how-they-refresh). While an event runs or the doorbell rings, HomeKit fetches a fresh one.

## Settings

### Camera settings

**Pairing** holds the camera's QR code and PIN. **Reset Pairing** generates a new code when pairing breaks; add the camera to Home again after.

Under **Secure Video**:

- **Force legacy path.** Keeps the camera on [the classic services](#the-classic-services). Off by default.
- **Upload recordings directly.** The plugin uploads recordings to iCloud instead of the home hub. HEVC cameras only. Off by default.
- **Allow transcoding for mobile data.** Lets camera.ui transcode a low or mid resolution source that is not HEVC, so remote view works over LTE. An HEVC source goes out as it is unless **Always transcode** is on. On by default; when off, such a camera may show no picture over LTE. The log says on each remote start which source goes out and whether it is transcoded.

The last two are hidden while **Force legacy path** is on.

Under **Advanced**:

- **Always transcode.** Transcodes live view even when HomeKit could play the camera's stream as it is, on both paths. Off by default.
- **Stream as requested.** Sends live view in the size, frame rate and bitrate HomeKit asks for, so every live stream is transcoded. A source smaller than the request keeps its size. Off by default.
- **Always transcode for HKSV.** Transcodes Secure Video recordings to H.264 in the size, frame rate and bitrate HomeKit asks for, even when HomeKit could take the camera's stream as it is. Off by default.
- **Use Hardware Acceleration** and **Use Hardware Acceleration for HKSV.** Use the GPU, if there is one, when live view or a recording has to be transcoded. On by default. Turn the HKSV one off for a camera whose recordings break up.
- **Override Port** and **mDNS advertiser.** A fixed port instead of an automatic one (0), and the backend that announces the camera on the network.

### Bridge and TVs

The plugin's own settings hold the same for the bridge under **Bridge**: its QR code, PIN, port, mDNS advertiser and **Reset Bridge Pairing**. Each TV gets a tab of its own there, named after it, with its QR code, PIN and **Reset Pairing**. If two TVs share a name, one tab also carries the four characters the Home app shows after that TV's name while pairing. The bridge's mDNS advertiser applies to the TVs too.

## Good to know

- Cameras that support two-way audio can be talked to from the Home app.
- A camera in [privacy mode](/cameras/privacy-mode) shows the privacy picture in Home instead of its live picture. Secure Video keeps recording unless **Privacy mode pauses recording** is on, which also shows the camera as turned off in Home. A camera disabled in camera.ui shows as turned off too and records nothing.
- A sensor shows **No Response** in Home while its plugin is stopped, its device can't be reached or, for a camera's own sensor, the camera is offline. So does a command the device turns down, and the sensor keeps its state. A TV keeps its last state.
- Names you give in Home stay after a restart: cameras with their light, siren, motion sensor and doorbell, sensors on the bridge and TVs. Renaming the camera, sensor or TV in camera.ui replaces the name from Home.
- Cameras, TVs and the bridge listen on the **Server addresses** under **Settings → Remote Access → Network**, or for a plugin on a worker on the addresses set with **Edit Worker** (see [Worker assignments](/admin/worker-assignments#plugins)). With none set they listen on all of them; if streams stutter or fail, pick the wired LAN address. An address that does not exist on the machine is skipped, and the log names it with the addresses it found.
- The pairings are kept in the plugin's settings on the main server, so cameras, TVs and the bridge stay paired when the plugin moves to a worker or back.
- A backup restored as a **Copy** (see [Restoring](/admin/backup#restoring)) gives the bridge, the cameras and the TVs new pairing codes, so they don't answer for the original server. Add them to Home again on the copy. A **Move** keeps the pairings.

## Next steps

**[HomeKit Secure Video with any RTSP or ONVIF camera](https://cameraui.com/guides/homekit-secure-video)** — guide on cameraui.com: what Apple requires and what to check when Home records nothing.
