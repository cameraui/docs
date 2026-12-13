---
title: Virtual sensors
---

# Virtual sensors

A **virtual sensor** is a sensor with no plugin behind it. You create it yourself, camera.ui holds its state, and you set that state from the UI or from an [automation](/automations/).

Typical uses: a doorbell you trigger from an automation, a contact you flip when an MQTT message arrives, a switch for something no plugin reports. Otherwise it behaves like any other [sensor](/sensors/): assign it to cameras, place it on the video as a [shortcut](/cameras/shortcuts), export it to your smart home, use it as an automation trigger.

Creating, renaming, and deleting virtual sensors needs admin.

## Create a virtual sensor

**Create virtual sensor** on the **Sensors** page asks for:

- **Type.** What the sensor represents. Can't be changed later.
- **Name.** How the sensor appears in camera.ui, for example "Front Door". Two virtual sensors of the same type can't share a name.
- **Capabilities.** What the sensor offers beyond its basic state, for the types listed with capabilities below. Light, siren and media player start with some picked, the other types with none. The controls, HomeKit and Home Assistant show only what is picked. You can change them later in the sensor's edit dialog, where a change applies at once and the control above shows it.
- **Input names.** For a media player with inputs: the inputs to switch between, HDMI 1 or Netflix say. Press Enter after each name. HomeKit shows them as the TV's inputs, Home Assistant as its sources.
- **Kind.** For a contact, cover, valve, humidifier or media player: what it is exactly, a door or a window, a blind or a curtain, a TV or a speaker say. The controls draw it that way, and Home Assistant and HomeKit show it as that device where they have one. You can change it later in the sensor's edit dialog.
- **Device.** Puts the sensor into a device, see [Group into a device](#group-into-a-device).
- **Room.** Where the sensor is, **Default** until you pick one. In an existing device it takes the device's room.
- **Expose sensor.** Whether HomeKit, Home Assistant and MQTT get the sensor. On by default.

The sensor starts in its idle state: off, closed, locked, or disarmed, depending on the type. It belongs to no camera until you assign cameras from its row; it then shows up in their Overview.[^cameradelete]

<Shot src="/img/sensors/virtual-sensors-list.png" alt="Virtual sensors on the Sensors page" />

## Available types

- **Doorbell.** A ring you trigger. It resets itself two seconds later.
- **Switch.** On or off.
- **Outlet.** On or off. Capabilities: in use.
- **Contact.** Open or closed, for a door, window or garage door.
- **Occupancy.** Occupied or empty.
- **Presence.** Home or away. A zone such as `Work` marks the person away and shows in place of Away.
- **Smoke.** Clear or triggered.
- **Leak.** Clear or triggered.
- **Light.** On or off. Capabilities: brightness, color temperature, color.
- **Siren.** On or off. Capabilities: volume.
- **Lock.** Locked or unlocked.
- **Garage.** Open or closed.
- **Cover.** Open or closed. Capabilities: position, tilt.
- **Valve.** Open or closed. Capabilities: position.
- **Security System.** Off, Home, Away, or Night.
- **Thermostat.** A mode and a target temperature. Capabilities: temperature range, activity, humidity reading, target humidity.
- **Fan.** On or off. Capabilities: speed, direction, swing.
- **Humidifier.** On or off and a target humidity. Capabilities: humidity reading, activity.
- **Air Purifier.** On or off. Capabilities: state, speed, auto mode, child lock, filter state.
- **Water Heater.** A mode and a target temperature. Capabilities: away mode.
- **Robot Vacuum.** Commands such as start and dock. The activity follows the command: after start it cleans, after dock it is docked.
- **Lawn Mower.** Commands such as start and dock. The activity follows the command: after start it mows, after dock it is docked.
- **Media Player.** Commands such as play and pause. Capabilities: on and off, volume, mute, inputs, now playing. The state follows the command: after play it plays, after pause it is paused, after stop it is idle.
- **Scene.** A run you trigger. It ends on its own a second later.
- **Temperature.** A temperature reading.
- **Humidity.** A humidity reading.
- **Gas.** Clear or triggered.
- **Carbon Monoxide.** Clear or triggered.
- **Heat.** Clear or triggered.
- **Cold.** Clear or triggered.
- **Vibration.** Clear or triggered.
- **Tamper.** Clear or triggered.
- **Glass Break.** Clear or triggered.
- **Problem.** Clear or triggered.
- **Power.** Clear or triggered.
- **Illuminance.** A light-level reading in lux.
- **CO₂.** A carbon dioxide reading in ppm.

## Control it

Doorbell, Switch, Outlet, Light, Siren, Lock, Garage, Cover, Valve, Security System, Thermostat, Fan, Humidifier, Air Purifier, Water Heater, Robot Vacuum, Lawn Mower, Media Player and Scene get the same controls as plugin-provided ones (see [Controls & states](/sensors/controls)): on an assigned camera's **Overview** tab, and in the sensor's edit dialog on the **Sensors** page, which also covers sensors assigned to no camera.

Contact, Occupancy, Presence, Smoke, Leak, Temperature, Humidity, Gas, Carbon Monoxide, Heat, Cold, Vibration, Tamper, Glass Break, Problem, Power, Illuminance, and CO₂ are read-only. Their value comes from an automation.

Lock, Garage, Cover, Valve and Security System switch immediately, with no "locking" or "opening" state in between, also when an automation or Home Assistant sets them. A cover or valve with a position moves there at once and counts as open above 0 %. Where a humidifier, air purifier or thermostat reports its activity, it shows idle while it runs and off when it is off.

The last state survives a restart.

## Control it from an automation

In the [automation editor](/automations/), a **Control sensor** action sets a virtual sensor, and a **Sensor change** trigger reacts when its state changes. For the read-only types this is the only way to set a value: an automation that receives an MQTT message, for example, can put that value on a virtual temperature sensor.

## Group into a device

Virtual sensors that belong together, a lock and its door contact say, form a [device](/sensors/#devices). Pick it under **Device** when you create or edit a sensor, or select several sensors on the **Sensors** page and use **Group into a device**. The device takes the name you give it, and HomeKit and Home Assistant show it as one device. **No device** takes a sensor out again, and a device without sensors goes away. Only virtual sensors can share a virtual device.

## Rename or delete

On the **Sensors** page: click the row to rename, use the row's delete button to remove. Deleting a device removes its sensors too.[^delete]

A new name applies everywhere (Overview, shortcuts, automations), and automations using the sensor keep working.

[^cameradelete]: Deleting a camera only removes the assignment. The sensor itself stays and can be assigned to other cameras.

[^delete]: Deleting a virtual sensor stops any automation that references it. Creating a new sensor with the same type and name does not restore the link, since it is a new sensor. Point the automation at it again.
