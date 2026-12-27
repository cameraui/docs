---
title: Set up sensors
---

# Set up sensors

Most sensors come from [plugins](/plugins/): you enable the providing plugin and the sensor in the camera's settings. Every sensor, including ones without a camera, is managed on the **Sensors** page. Both need admin.

## Open the Plugins tab

The **Plugins** tab in a camera's [settings](/cameras/settings) is grouped into categories:

- **Detection.** The detectors: motion, object, audio, face, face recognition, person re-ID, segmentation, license plate, and CLIP.
- **Accessories.** Controllable accessories and state sensors, such as lights, locks, switches, sirens, and contact sensors.
- **Core.** PTZ and battery. A camera uses one of each.
- **Hub.** Smart-home and platform integrations, such as a HomeKit bridge.
- **More.** Enable or disable whole plugins for this camera.

A camera added through a plugin (such as ONVIF or Reolink) also has a category for that plugin, holding its settings.

<Shot src="/img/sensors/plugins-tab.png" alt="Camera settings Plugins tab" />

## Choose the sensors a camera uses

Within a category, pick a **sensor type**. The row below lists where the sensors of that type come from: the plugins turned on for this camera under **More**, and **Virtual** for [virtual sensors](/sensors/virtual). Pick one to see its sensors. Selecting a sensor shows its settings, selecting it again checks or unchecks it. A check mark means the camera uses the sensor:

- **Detection.** The checked sensor is the source of events and recordings. Each type has one, checking another one replaces it. A camera's own detector without a check mark still shows what the camera reports and can start [automations](/automations/).
- **Core.** One PTZ and one battery, checking another one replaces it.
- **Accessories.** The checked ones show on the camera, any number of them.

**Assign sensor** puts an adopted sensor of the picked type and plugin on this camera, a Home Assistant occupancy sensor say, or a virtual one. It is only there while such a sensor is left. One you haven't adopted yet has to be added on the [Sensors page](#the-sensors-page) first, taking a sensor off a camera also happens there.

A sensor that comes to a camera is checked when nothing competes with it: an accessory always, a PTZ, battery or detector when it is the only one of its type. With several, the camera waits for your pick, and camera.ui never changes a pick on its own. A sensor the camera uses appears in the **Sensors** list, where you can rename it.

A doorbell sensor assigned to a camera starts a camera event on every ring, without enabling it under Detection.

## Configure settings

Plugin settings for this camera and per-sensor settings appear as a form in the same place. Changes take effect immediately.

Enabled sensors show up in the camera's Overview and on the video. See [Controls & states](/sensors/controls) to use them, and [PTZ & autotrack](/sensors/ptz) for PTZ cameras.

## The Sensors page

The page has two lists. **Adopted sensors** holds everything camera.ui manages, plugin-provided and virtual. Sensors bound to a camera, its own siren or the detectors of an AI backend say, are listed only when that camera uses them. The filter in the search field picks the sensor types the list shows. The analysis stages of detection plugins, such as Face recognition and CLIP, are hidden until you switch them on there. The settings button next to the search field holds **Show only enabled camera sensors** (on by default) and **Hide camera sensors**. To see everything when cleaning up, turn both off and pick **All types** in the filter.

Each row shows the connection state, name, **ID**, type, room, providing plugin and assigned cameras. The ID is the sensor's address in its source system (for Home Assistant, the entity id) and tells same-named sensors apart; search matches it too. It is a label, not the identity: rename the entity in Home Assistant and the sensor keeps its cameras, automations and history, only the ID changes. Sensors you created yourself have none.

The dot before the name shows one of four states: connected, not connected (the plugin is stopped), unavailable (the plugin runs but cannot reach the sensor, the source reports it as unavailable, or, for a camera's own sensor, the camera is offline), and removed in the source (the entity was deleted there). Nothing is deleted on its own: a removed sensor stays until you delete it, so nothing that referenced it breaks silently. A lock next to the camera marks camera hardware, a crossed-out eye marks a sensor hidden from your smart home, and the icon glows while the sensor is active.

A [device](/sensors/#devices) shows as one row with its sensor count, a click lists its sensors. An eye with a minus marks a device with some of its sensors hidden. **Edit** in the row's menu lets you rename the device, see manufacturer, model, firmware and serial number, set the room of all its sensors, or expose all of them at once; sensors you adopt many at once into an exposed device are exposed too. Click one of its sensors for that sensor's settings. Deleting a device deletes its sensors.

The same sensor on several cameras, like the face or plate sensor of a detection plugin or the siren of a camera plugin, is one row with the number of cameras. Click it to list the cameras, then click a camera for that sensor's settings. The dot shows the worst state among them.

**Discovered** lists what plugins found, with name, ID, type, room and plugin. Nothing is adopted on its own: a plugin like Home Assistant offers everything it understands and leaves the choice to you. Adopting one sensor asks for its name, room, cameras and whether it is exposed, adopting a device for its name, room and exposure. The room from the plugin is already picked, and a room camera.ui doesn't have yet is created when you add it. Sensors adopted many at once skip these settings and take their room from the plugin. Adopted sensors move into the list above. A device found by a plugin is one row: adopting it adopts all its sensors, the arrow lists them to adopt one at a time, and in select mode single sensors can be unticked. **Hide** in a row's menu hides a sensor you don't want, **Show … hidden sensors** brings it back. Hidden sensors belong to your account. The dots at the bottom right select in both lists, to adopt or hide several discovered sensors at once, or to delete or group adopted ones. **Rescan** asks the plugins again; the list also refreshes by itself while the page is open.

<Shot src="/img/sensors/sensors-page.png" alt="Sensors page listing all sensors" />

Click a row to edit the sensor:

- **Name.** How the sensor appears everywhere. In a device this is its own name after the device name.
- **ID.** The sensor's address in the system it comes from, read-only. Only shown when the sensor has one.
- **Room.** Where the sensor is. A sensor from Home Assistant brings its area along, and placing it on the [floor plan](/cameras/floor-plan) sets the room too. A camera's own sensors are in their camera's room. Without a room a sensor is in **Default**, like a camera, and a deleted room hands its sensors to **Default** too.
- **Assigned cameras.** Pick any number of cameras. The sensor shows up on those cameras and can trigger their detection. Camera hardware is fixed to its camera and can't be re-assigned.
- **Expose sensor.** Whether the sensor shows up in HomeKit, Home Assistant, and MQTT.
- **Notifications.** For sensors that can [notify on their own](/notifications/#sensor-notifications). **Notification settings** opens your choice of sensors, **Create automation** a new automation with the sensor as trigger.

A virtual sensor also has its capabilities and its device here, see [Virtual sensors](/sensors/virtual). Controllable sensors can also be operated right in this dialog.

In a row's menu:

- **History.** The sensor's recorded changes of the last 24 hours, the last 7 days or all of them, as a chart: a line for each reading, a colored band for each state. Point at the chart, or drag a finger along it, to read every value at that moment. The list button shows the changes one by one.
- **Delete sensor.** Any adopted or virtual sensor, connected or not. Only a camera's own hardware sensors cannot be deleted while their camera is connected, they would come back with it.[^delete]

## Virtual sensors

Sensors without a plugin behind them are created on the **Sensors** page, see [Virtual sensors](/sensors/virtual).

[^delete]: Deleting removes the sensor and its assignments. A deleted adopted sensor shows up under Discovered again; adopting it once more creates a new sensor, and anything that referenced the old one (automations, smart-home exports) must be pointed at the new one.
