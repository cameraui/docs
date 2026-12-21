---
title: Controls & states
---

# Controls & states

Once a camera has [sensors set up](/sensors/setup), you can see their state and operate the ones that support it.

## Where sensors appear

- **The camera's Overview** (in the [settings](/cameras/settings) drawer) shows a card for every sensor assigned to the camera.
- **[Shortcuts](/cameras/shortcuts)** put a sensor on the video.
- **[Home](/cameras/home-customize#widgets)** shows the sensors of a room on its page, and any you pick on your own page.
- **The [floor plan](/cameras/floor-plan)** shows a sensor's card when you point at it or select it.
- **[Home Assistant](/home-assistant/card#camera-ui-sensor)** dashboards show a sensor's card with the camera.ui Sensor card.
- **The [Sensors page](/sensors/setup#the-sensors-page)** lists every sensor in the system. Its edit dialog shows the full view, including for sensors assigned to no camera.

## Cards

A card shows a sensor's state, and a tap does the main thing: switch a light, run a scene, start a robot. The card's icon opens the full view with what the card has no room for, such as color, modes, presets and the recent history. Read-only sensors and doorbells open the full view on a tap. On Home, a right-click on a card opens **Details** for the full view and **History**. Point at the history in the full view, or tap it on a phone, to see the value at that time.

Swipe across a card to set a level where the device has one: brightness, position, speed, a target temperature or humidity, the volume of a media player. The full width of the card covers the whole range.

Unlocking, opening a garage door or a gas valve, switching a security system off and sounding a siren take a press and hold. A tap does the other direction: lock, close, arm, silence.

A card switches at once and waits for the device to report the new value. If that takes a moment, a ring turns around the card's icon, and the full view says it is waiting for the device. If the device reports an error or doesn't take the value, the card goes back to the device's state and says why for a moment.

A card turns pale and reads **Offline** while its plugin is stopped, the device can't be reached or, for a camera's own sensor, the camera is offline. It can't be switched until the sensor is back, its full view still opens.

<Shot src="/img/sensors/sensor-cards.png" alt="Sensor cards in the camera overview" />

## Read-only sensors

These show their current state but aren't operated:

- **Contact.** Open or closed, for a door or window.
- **Temperature** and **humidity.** The current reading.
- **Occupancy.** Occupied or empty.
- **Smoke** and **leak.** Clear or triggered.
- **Gas, carbon monoxide, glass break, heat, cold, vibration, tamper, problem,** and **power.** Clear or triggered.
- **Illuminance** and **CO₂.** The current reading.
- **Air quality.** A rating from excellent to poor, with the readings the sensor has below it, such as PM2.5.
- **Presence.** Home or away, with the zone while away.
- **Battery.** Level and charging.
- **Button.** The last presses: single, double or long.
- **Access.** The last attempts, granted or denied, with the user and the method where the reader reports them.
- **Detection.** Motion, objects, faces, license plates and audio: what the camera detects now, or when it last did. The full view shows the camera's still image with boxes around what it detects, the play button top right switches to the live image. For an audio sensor it shows the sound level. A sensor of a disabled camera says so.

## Controllable accessories

These you can operate (admin only):

- **Light.** On or off, and brightness, color temperature and color where supported.
- **Switch.** On or off.
- **Outlet.** On or off, and whether something plugged in draws power where the outlet reports it.
- **Lock.** Lock or unlock. A jammed lock shows as jammed.
- **Siren.** On or off, and volume where supported.
- **Chime.** Play its tone, with the tone, the volume and how often it repeats where supported.
- **Display.** Show your own text or one of the device's presets, and for how long where supported.
- **Garage.** Open or close.
- **Cover.** Blinds, shutters, curtains, awnings, doors and windows. Open, close or stop, and move to a position or tilt the slats where supported. In the full view of a cover with a position, hold open or close to count the position up or down, the cover moves there when you let go.
- **Thermostat.** Choose a mode and set the target temperature, or a range in heat and cool mode. Presets, fan modes and a target humidity where supported.
- **Fan.** On or off, and speed, direction, oscillation and presets where supported.
- **Humidifier.** Humidifiers and dehumidifiers. On or off, the target humidity, and a mode where supported.
- **Air purifier.** On or off, and speed, presets, auto mode and child lock where supported. A due filter change shows on the card.
- **Water heater.** Boilers and hot water tanks. Choose a mode and set the target temperature, and the away mode where supported.
- **Robot vacuum and lawn mower.** One button per command the robot offers, such as start, pause and dock, plus locate and spot clean on a vacuum. A vacuum also sets its suction where supported.
- **Media player.** TVs, speakers, receivers and projectors. Play, pause, stop and skip, and power, volume, mute and the input where supported.
- **Valve.** Water and gas valves and irrigation zones. Open or close, and move to a position or set how long it runs where supported. While it runs, the card counts down the time left.
- **Scene.** Run it. The card shows when it last ran.
- **Doorbell.** Trigger a ring from its full view.
- **Security system.** Arm it as Home, Away or Night, the modes the system has, or hold **Disarm**. An alarm that goes off shows on the card.

PTZ cameras have their own [controls and autotrack](/sensors/ptz).
