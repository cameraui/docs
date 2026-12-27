---
title: Integration
---

# Home Assistant integration

The **camera.ui integration** connects an existing camera.ui server to Home Assistant. Your cameras, their sensors, motion and object detection, PTZ controls and the full camera.ui interface all show up inside Home Assistant.

It talks to the server directly over your local network, and events arrive by push, without an MQTT broker. The integration's domain is `cameraui`. To run camera.ui itself inside Home Assistant OS, see the [App](/home-assistant/app) page.

## Install

The integration needs Home Assistant 2026.3 or newer. [This link](https://my.home-assistant.io/redirect/hacs_repository/?owner=cameraui&repository=homeassistant-integration&category=integration) opens it in your Home Assistant. Without the link, search for **camera.ui** under **Settings → Marketplace** and install it.

Without the Marketplace (Home Assistant before 2026.11), find **camera.ui** in [HACS](https://hacs.xyz), download it and restart Home Assistant.

## Connecting

### Discovery

camera.ui advertises itself on the local network over mDNS (`_camera-ui._tcp.local.`), unless **Local discovery** is off under **Settings → [System](/admin/system#server)**. When Home Assistant sees it, a **camera.ui found** card appears under **Settings → Devices & services**. Open it and enter your API token; the host and port are filled in from discovery.

<Shot src="/img/home-assistant/discovery-card.png" alt="The discovered camera.ui card in Home Assistant" />

### Manual setup

If discovery doesn't reach the server (a different subnet, for example), add it by hand:

1. Go to **Settings → Devices & services → Add integration** and search for **camera.ui**.
2. Enter the **Host**, **Port** (default `3443`) and your **API token**.

### API token

Both paths need an [API token](/admin/security#api-tokens). Create one in camera.ui under **Settings → Account → API tokens**.

Use a token from an **admin account**: controlling sensors and PTZ from Home Assistant needs admin rights. With a viewer token the entities show up, but their controls are rejected.

Setup checks the token against the server: a rejected token gives an authentication error, an unreachable server a connection error.[^ssl]

[^ssl]: The server is reached over HTTPS. The integration does not verify the certificate, so a self-signed camera.ui certificate works without extra setup.

## What you get

The integration creates **one Home Assistant device per camera** and keeps the list in sync. It re-reads the camera list every 60 seconds, and a camera you remove in camera.ui is removed from Home Assistant automatically.

When Home Assistant creates the device of a camera or sensor that has a room, it puts the device into the area of that name and creates the area if needed. Devices that already exist keep their area, or stay without one. The room Default is left out.

### Cameras

Each camera device carries a **camera entity** that streams live and serves snapshots. The device is labeled with the manufacturer `camera.ui` and links back to the server's web interface.

With an admin token the device also gets a **Privacy mode** switch for the camera's [privacy mode](/cameras/privacy-mode). While it is on, the camera entity shows the privacy picture and offers no stream. A disabled camera offers no stream either.

<Shot src="/img/home-assistant/device-page.png" alt="A camera.ui device in Home Assistant with its sensors" />

### Sensors

Every sensor you expose with the **Expose sensor** toggle on the [Sensors page](/sensors/setup#the-sensors-page) is mirrored into Home Assistant, whether it belongs to a camera or not. Camera hardware (a camera's own spotlight, siren or battery) has no toggle: it always follows its camera and lands on the camera's device. The sensors of a [device](/sensors/#devices) share one Home Assistant device with its name, manufacturer, model and firmware. Every other sensor becomes a device of its own, linked below its camera when it is assigned to exactly one.

| camera.ui sensor | Platform | From Home Assistant |
|---|---|---|
| Binary / contact | `binary_sensor` | Read only |
| Measurement | `sensor` | Read only |
| Switch | `switch` | On, off |
| Light | `light` | On, off; brightness, white tone and color where it has them |
| Siren, chime | `siren` | On, off |
| Lock | `lock` | Lock, unlock |
| Garage door, cover | `cover` | Open, close; stop, position and tilt where it can |
| Thermostat | `climate` | Mode, target temperature or range; target humidity where it has one |
| Fan, air purifier | `fan` | On, off; speed, direction and oscillation where it can |
| Humidifier | `humidifier` | On, off, target humidity, modes |
| Water heater | `water_heater` | Mode, target temperature |
| Robot vacuum | `vacuum` | Start, pause, stop, return to dock, beep to be found, spot cleaning, fan speed |
| Lawn mower | `lawn_mower` | Start, pause, dock |
| Media player | `media_player` | Play, pause, stop, skip, on, off, volume, mute, source |
| Valve | `valve` | Open, close; position where it can |
| Scene | `scene` | Run |
| Alarm system | `alarm_control_panel` | Arm home, away or night, disarm |
| Button, access | `event` | Fires on each press (single, double or long) and each access attempt (granted or denied), with the method and the user as attributes |
| Display | `text` | Shows its message on the display |

Robots, media players and alarm systems offer only the commands and modes the device has.

A sensor's settings sit next to its main entity. The volume, a chime's tone, a display's presets and an air purifier's child lock are under **Configuration** on the device page.

| Setting | Entity |
|---|---|
| Volume of a siren or chime | `number` |
| A chime's tone, the presets of a display, fan or air purifier, a thermostat's presets and fan modes | `select` |
| Auto mode and child lock of an air purifier, away mode of a water heater | `switch` |
| Each reading of an air quality sensor, an air purifier's filter life | `sensor` |
| A filter that needs a change | `binary_sensor` |

Adding, renaming, re-assigning, exposing or deleting a sensor in camera.ui updates the matching Home Assistant entity live, without a restart. A sensor shows as unavailable while its plugin is stopped, its device can't be reached or, for a camera's own sensor, the camera is offline.

### Motion and object detection

Every camera gets a **motion** binary sensor. It is on while camera.ui detects motion in the picture, like the camera's motion sensor.

Cameras with object detection also get one binary sensor each for **person**, **vehicle** and **animal**. Each is on while camera.ui tracks that object in the picture and turns off once it has left. With [Ignore stationary objects](/detection/events-and-detections#stationary-objects) on, an object that holds still for a while counts as gone too. With a camera that detects objects itself, the sensor stays on while the camera reports them.[^objectclass]

With camera.ui before 2.6.1 the motion and object sensors stay on until the whole detection ends.

If the connection to camera.ui drops, the entities become unavailable. Once it is back, a detection that is still running carries on without a second `start`. One that ended in the meantime ends then: motion and object sensors turn off, recognition sensors clear and `cameraui_event` fires `end`.

[^objectclass]: The motion sensor has the `motion` device class, the object sensors have `occupancy`. There is no device class per object.

### Recognition sensors

Cameras with the matching detector get value sensors for **face**, **license plate** and **classification**. The sensor's value is the recognized labels, and the raw detections are available in its attributes.

### Updates

Home Assistant also gets **update entities** for the camera.ui server and its plugins, which install from Home Assistant's updates list. With the backup option in the update dialog, camera.ui writes a [backup](/admin/backup) first and stops the update if that fails. A server update that a [worker](/admin/workers) would not survive stops with the worker's name: update that worker first, or start the update on camera.ui's Updates page and confirm it there ([Updating](/install/updating)). With **Allow updates from Home Assistant** off in the integration options, the updates stay visible without an install button.

### Assistant usage

With an admin token the **camera.ui** device also gets **Assistant cost this month** and **Assistant tokens this month**: the [assistant usage](/admin/assistant-setup#thinking-cost-and-limits) of all users and plugins, the cost as camera.ui's estimate in US dollars. Both start at 0 at the beginning of each month (UTC) and after a **Reset** in camera.ui. Home Assistant's statistics keep the running total, so a statistic card shows the cost of any period, since your last top-up for example. If the assistant is off when the sensors are added, they come disabled: enable them on the device page.

## PTZ

Pan, tilt and zoom is exposed as a **service**, `cameraui.ptz`, rather than as an entity. Target one or more camera entities and pick an action:

- **continuous.** Move at a set speed until stopped, using `pan`, `tilt` and `zoom` as speeds.
- **stop.** Stop a continuous move.
- **move.** Move by a relative step.
- **absolute.** Go to an absolute position.
- **home.** Return to the home position.
- **preset.** Recall a saved preset by name.

The `pan`, `tilt` and `zoom` fields run from `-1` to `1`. The `preset` action needs a preset name. If none of the targeted cameras has PTZ, the service reports an error.

```yaml
action:
  - service: cameraui.ptz
    target:
      entity_id: camera.driveway
    data:
      action: preset
      preset: gate
```

## Automations

### Device triggers

Each camera device offers three triggers in the automation editor, matching the `start`, `end` and `recognized` states of the [event bus](#the-event-bus):

- **Detection started.** A detection began on the camera.
- **Detection ended.** The detection cleared.
- **Object recognized.** A face, plate or classification was recognized during a detection.

A new object label during a detection (`object`) has no device trigger, use the event bus for it.

### The event bus

The integration also fires a `cameraui_event` on the Home Assistant event bus, several times across one detection's lifecycle:

| `state` | When |
|---|---|
| `start` | A detection begins. |
| `object` | A new object label appears during the detection. |
| `recognized` | A face, plate or classification is recognized during the detection. |
| `end` | The detection clears. |

Each event carries these fields:

| Field | Contents |
|---|---|
| `camera_id` | The camera's id. |
| `camera_name` | The camera's name. |
| `state` | One of the values above. |
| `detection_types` | The detection types involved. |
| `event_id` | The id shared by all events of one detection. |
| `labels` | Object labels seen. |
| `faces` | Recognized faces. |
| `plates` | Recognized license plates. |
| `classifications` | Other recognized attributes. |
| `attributes` | The full raw attribute list. |

Filter on `state` to act on a specific point in the lifecycle:

```yaml
automation:
  - alias: Notify on recognized face
    trigger:
      - platform: event
        event_type: cameraui_event
        event_data:
          state: recognized
    action:
      - service: notify.mobile_app
        data:
          message: >-
            {{ trigger.event.data.faces | join(', ') }}
            seen at {{ trigger.event.data.camera_name }}
```

```yaml
automation:
  - alias: Turn on light when a person appears
    trigger:
      - platform: event
        event_type: cameraui_event
        event_data:
          state: object
    condition:
      - "{{ 'person' in trigger.event.data.labels }}"
    action:
      - service: light.turn_on
        target:
          entity_id: light.driveway
```

## Sidebar panel

Setup adds a **camera.ui** entry to the Home Assistant sidebar that embeds the full camera.ui interface. Administrators always see it, signed in with the integration's token. Everyone else sees it only when **Cards and panel** in the integration options is set to **All Home Assistant users** and a **Viewer token** is stored there. They are signed in as the camera.ui user of that token and share its account, so whatever camera.ui stores per user is the same for all of them.

## Dashboard cards

Four cards come with the integration and register themselves: a camera, a camview view, a strip of recent events and a sensor. See [Dashboard cards](/home-assistant/card) for their options.

### Card access

The integration option **Cards and panel** decides who may use them: **Administrators only**, the default, or **All Home Assistant users**. The cards reach camera.ui through Home Assistant using the integration's own token, so opening them up hands every Home Assistant user what that token can see. **Viewer token** takes a second camera.ui token for everyone who is not a Home Assistant administrator, so they get a restricted camera.ui account instead.

All dashboards that use one token share its [connection limit](/admin/users#connection-limit). With many wall displays, a **Viewer token** gives the non-administrators a limit of their own.

## Recordings in the media browser

Events that have a recording appear in Home Assistant's **Media** browser under camera.ui: first the cameras, plus an **All cameras** entry, then the days, then the events themselves, each with a thumbnail and named by its time and what was detected. A click plays the clip, and it starts while the export is still running. Any entry can be sent to a TV or a speaker with `media_player.play_media`.

<Shot src="/img/home-assistant/media-browser.png" alt="The media browser showing one day of events with thumbnails" />

**Clip quality** in the options picks what those clips use: the sub stream, small and quick, or the main stream at full quality.

## Next steps

- **[App](/home-assistant/app)** — run camera.ui itself as a Home Assistant OS app.
- **[Dashboard cards](/home-assistant/card)** — configure the cards on a dashboard.
- **[Sensors](/sensors/setup)** — assign sensors to a camera so they reach Home Assistant.
