---
title: Sensors & accessories
---

# Sensors & accessories

A **sensor** is any non-video capability in camera.ui: a detection, an environmental reading, or a controllable accessory. Most sensors come from [plugins](/plugins/); virtual sensors you create yourself.

Every sensor is its own entity. It keeps its name, settings, and history no matter which cameras it is attached to, and it can be assigned to one camera, to several, or to none at all.

## Types of sensor

- **Detection.** Motion, object, audio, face, license plate, and semantic (CLIP). These are covered under [Detection & AI](/detection/).
- **Environmental & state.** Contact, temperature, humidity, occupancy, smoke, leak, battery, gas, carbon monoxide, CO₂, heat, cold, vibration, tamper, glass break, problem, power, illuminance, and air quality. These are read-only.
- **Presence.** Whether a person is home, and the zone while they are away. Read-only.
- **Buttons and access.** A button reports each press, single, double or long, and an access reader each attempt at the door and whether it was granted. Both are read-only and serve as triggers for [automations](/automations/).
- **Accessories.** Light, switch, outlet, lock, siren, chime, display, garage, cover, thermostat, fan, humidifier, air purifier, water heater, robot vacuum, lawn mower, media player, valve, scene, security system, and doorbell. These can be controlled.
- **PTZ.** Pan, tilt, and zoom. See [PTZ & autotrack](/sensors/ptz).

## Camera hardware and standalone sensors

- **Camera hardware.** A camera's own plugin registers them on that camera: its doorbell button, spotlight, siren, or battery. The assignment is fixed; you can't move them to another camera.
- **Standalone.** Everything else, from a smart plug brought in by an integration to a virtual sensor you created. You decide which cameras it belongs to, on the **Sensors** page. An assigned sensor shows up on those cameras and can trigger their detection, see [the cascade](/detection/motion#the-cascade).

Deleting a camera takes its camera-hardware sensors with it. A standalone sensor that was assigned to it stays and only loses the assignment.

## Devices

A plugin can group the sensors of one physical device, such as the contact and temperature of a door sensor. They stay separate sensors with their own cameras, settings and history, but carry the device name in front of their own: "Hallway Temperature". A sensor that stands for the whole device, such as the contact of a door sensor, is called by the device name alone. A plugin groups the sensors it provides, and you group [virtual sensors](/sensors/virtual#group-into-a-device) yourself. Sensors of different plugins never share a device, and camera hardware always belongs to its camera. The battery of a device shows its charge on the device's row on the Sensors page and goes along as the device's battery to HomeKit and Home Assistant.

## Setting up and using sensors

Plugin sensors are enabled per camera, and every sensor is managed on the **Sensors** page, where integrations offer what they find under **Discovered**. See **[Set up sensors](/sensors/setup)**, and **[Controls & states](/sensors/controls)** to read state and operate accessories.

Virtual sensors need no plugin, see **[Virtual sensors](/sensors/virtual)**.

## Export to your smart home

Each sensor has an **Expose sensor** toggle. Exposed sensors show up in HomeKit, Home Assistant, and MQTT, the sensors of a device as one device there; turn the toggle off to keep a sensor local to camera.ui. A camera's own PTZ and battery always go with their camera and have no toggle.

## In automations

Sensors can trigger [automations](/automations/), a contact opening for example, and automations can operate accessories such as a light.
