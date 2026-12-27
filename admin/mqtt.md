---
title: MQTT
---

# MQTT

The **Settings → MQTT** page (admins only) connects camera.ui to an MQTT broker. Once connected, camera.ui publishes server events, camera states, detections, snapshots and sensor values as MQTT topics, and accepts commands for your sensors. It's off by default.

<Shot src="/img/admin/mqtt.png" alt="The MQTT settings page" />

## Turning it on

Switch **Enabled** on and fill in the connection. Every save restarts the connection, so a wrong value shows up right away in the status card at the top.

## Mode

**Mode** decides where the broker lives: an **External broker** you already run (Mosquitto, the Home Assistant Mosquitto add-on and so on), or the **Built-in broker** that camera.ui runs itself.

### Built-in broker

camera.ui starts the broker on **Port** (default `1883`). **Broker address** shows where devices connect, `mqtt://<server host>:<port>`, and they sign in with:

- **Username.** Defaults to `cameraui`.
- **Password.** Generated randomly on first start, replaceable with your own.[^anon]

#### Encrypted connections

Switch **TLS** on and the broker also takes encrypted connections on **TLS port** (default `8883`), at `mqtts://<server host>:<TLS port>`. It shows the server's certificate: the [built-in one](/remote/certificate) when a device connects by IP address, [your own](/remote/certificate#uploading-your-own) when it connects by a name on it. To trust the built-in one, a device needs the [downloaded certificate](/admin/system#certificates) as its CA.

**Unencrypted from the network** keeps port `1883` open for devices that don't use TLS yet. Turn it off once all of them do, the port then only answers on the server itself.

- **Home Assistant.** In the MQTT integration, set **Broker certificate validation** to *Custom* and upload the downloaded certificate. With your own certificate from a public CA, *Auto* is enough.
- **Zigbee2MQTT.** Under `mqtt:`, set `server: mqtts://<server host>:8883` and `ca: /path/to/cert.pem`.

### External broker

- **Host.** The broker's hostname or IP, for example `192.168.1.10`.
- **Port.** Defaults to `1883`.
- **Protocol.** `mqtt:// (TCP)` or `mqtts:// (TLS)`. Default is `mqtt://`.
- **Username** and **Password.** Leave both empty for an anonymous broker. An empty password field after saving keeps the stored password.

## Client ID and topic prefix

- **Client ID.** The name camera.ui registers with at the broker. Defaults to `cameraui`. Change it if something else on your network already uses that ID.
- **Topic prefix.** Everything camera.ui publishes lives below this prefix. Defaults to `cameraui`. Letters, numbers, `_`, `-` and `/` separators only.

## TLS

The TLS fields appear for an external broker on `mqtts://`.

- **Verify server certificate.** On by default. Turn it off only for a broker with a self-signed certificate.
- **CA certificate (PEM).** The certificate authority that signed the broker's certificate.
- **Client certificate (PEM)** and **Client key (PEM).** For brokers that require client certificates.

## Testing and status

**Test connection** opens a short-lived, separate connection with the values currently in the form, without saving. For the built-in broker, save first: the test connects to the running broker.[^test]

The status card at the top shows the live state of the connection. **Disabled** also means that an external broker has no host set, and on **Error** the card shows the broker's message. While the built-in broker runs, the card shows its ports, and why the TLS port could not be opened if it is taken.

## Topic reference

`<prefix>` below is your topic prefix, `<id>` the camera's ID, `<sensorId>` a sensor's ID. In topic segments, `#`, `+`, `/` and whitespace are replaced with `-`.

Sensors publish under their own tree, not under a camera, since a [sensor](/sensors/) can belong to several cameras or none. Only [exposed](/sensors/) sensors are published; turning the expose toggle off clears the sensor's retained topics.

### What camera.ui publishes

| Topic | Payload | Retained |
|---|---|---|
| `<prefix>/status` | `online` · `offline` | yes |
| `<prefix>/server/state` | JSON with the server version and a timestamp | yes |
| `<prefix>/server/event` | JSON, `started` or `shutdown` with a timestamp | no |
| `<prefix>/server/notification` | JSON, system notifications | no |
| `<prefix>/plugin/<name>/status` | `started` · `stopped` · `error` · `crashed` | yes |
| `<prefix>/camera/<id>/status` | `online` · `offline` | yes |
| `<prefix>/camera/<id>/frameworker` | `online` · `offline` | yes |
| `<prefix>/camera/<id>/meta` | JSON: id, name, room, type, disabled, camera info | yes |
| `<prefix>/camera/<id>/event` | JSON detection event, start to end | no |
| `<prefix>/camera/<id>/motion` | `ON` · `OFF` | yes |
| `<prefix>/camera/<id>/detection/<label>` | `ON` · `OFF`, one topic per detected label | yes |
| `<prefix>/camera/<id>/privacy` | `ON` · `OFF`, the camera's [privacy mode](/cameras/privacy-mode) | yes |
| `<prefix>/camera/<id>/snapshot` | JPEG of the camera's snapshot, with every new picture | yes |
| `<prefix>/sensor/<sensorId>/meta` | JSON: ID, type, name, display name, short name, device, plugin, assigned cameras | yes |
| `<prefix>/sensor/<sensorId>/availability` | `online` · `offline`, offline while the sensor's device or camera can't be reached | yes |
| `<prefix>/sensor/<sensorId>/<property>` | the property's value as JSON | yes |
| `<prefix>/sensor/<sensorId>/vacuum_state` | for a robot vacuum: JSON with its activity and suction level, the state Home Assistant reads | yes |
| `<prefix>/sensor/<sensorId>/lock_state` | for a lock: `locked` · `unlocked` · `locking` · `unlocking` · `jammed` · `unknown`, the state Home Assistant reads | yes |

`<prefix>/status` is also the last will: if camera.ui goes away without saying goodbye, the broker publishes `offline` for it.

The motion topic goes `ON` when an event includes motion, a label topic when that label is first detected. Both go back to `OFF` when the event ends. The event payload carries the detection details without any image data.

### What camera.ui subscribes to

| Topic | Purpose |
|---|---|
| `<prefix>/camera/<id>/privacy/set` | `ON` or `OFF` turns privacy mode on or off |
| `<prefix>/sensor/<sensorId>/<property>/set` | Set a sensor property |

Publish to a `/set` topic to control a sensor: `ON` and `OFF` become true and false, anything else is read as JSON and falls back to plain text. Detection sensors ignore commands, their values come from the camera.

Automations with an MQTT trigger subscribe to their own topics on top of this.

## Home Assistant discovery

**Home Assistant discovery** makes Home Assistant create the devices and entities for you, no YAML. It's off by default.

::: warning Pick one path, not both
MQTT discovery is one of two ways to get camera.ui entities into Home Assistant. The other is the [Home Assistant integration](/home-assistant/integration), which needs no broker. The two do not merge: run both and every device shows up twice. Use MQTT discovery if you already run a broker, otherwise use the integration.
:::

Turn it on and check the **Discovery prefix**. It has to match the discovery prefix configured in Home Assistant, which is `homeassistant` unless you changed it.

### Cameras

Home Assistant builds one device per camera, using the camera's name, plus its model and firmware version when camera.ui knows them. Each device gets:

- **Status.** A connectivity sensor, listed under diagnostics.
- **Motion.** A motion sensor.
- **Snapshot.** A camera entity fed by the snapshot topic.
- **Privacy mode.** A switch for the camera's privacy mode.
- **Person, Vehicle, Animal.** Detection sensors, only for cameras that have object detection.

### Sensors

Every [exposed sensor](/sensors/) becomes a device of its own when its type maps to a Home Assistant one.[^detsensors] A sensor assigned to exactly one camera is linked below that camera's device. The sensors of a [device](/sensors/#devices) share one Home Assistant device instead, with the device's name, manufacturer, model and firmware.

| camera.ui sensor | In Home Assistant |
|---|---|
| Contact, occupancy, presence, smoke, leak, glass break, gas, carbon monoxide, heat, cold, vibration, tamper, problem, power, doorbell | `binary_sensor` |
| Temperature, humidity, battery, carbon dioxide, illuminance, air quality | `sensor` |
| Button, access reader | `event` |
| Switch, outlet | `switch` |
| Light | `light`, with brightness, color temperature and color where it has them |
| Siren, chime | `siren` |
| Display | `text` |
| Lock | `lock` |
| Garage door, cover | `cover`, with position, tilt and stop where it has them |
| Valve | `valve`, with position where it has one |
| Fan | `fan`, with speed, direction and oscillation where it has them |
| Air purifier | `fan`, with speed, filter life and filter change where it has them |
| Humidifier | `humidifier`, with its modes and the humidity it measures where it has them |
| Water heater | `water_heater`, with its modes |
| Robot vacuum | `vacuum`, with its suction levels where it has them |
| Lawn mower | `lawn_mower` |
| Scene | `scene` |
| Thermostat | `climate`, with a target humidity where it has one |
| Security system | `alarm_control_panel` |

All but the `binary_sensor`, `sensor` and `event` entities can be controlled from Home Assistant, a security system and a thermostat in the modes they have. Volume, tones, display presets, the presets of a fan or an air purifier and the presets and fan modes of a thermostat come as number and select entities next to them, the auto mode and child lock of an air purifier and the away mode of a water heater as switches. Volume, tones, display presets and the child lock sit under **Configuration** on the device page.

### Areas and availability

When Home Assistant creates the device of a camera or sensor that has a room, it puts the device into the area of that name. Devices that already exist keep their area, or stay without one. The room Default is left out.

Entities stay available only while both camera.ui and the camera are online. A sensor's entities need camera.ui and the sensor's device, and a camera's own sensors go offline with their camera. Status and Privacy mode are the exceptions: they follow camera.ui alone, so Status can still report the camera as offline.

Turning discovery back off, turning MQTT off, or changing the discovery prefix or topic prefix removes the entities camera.ui created.

## Next steps

- **[Automations](/automations/)** — react to an incoming MQTT message, or publish one as an action.
- **[Sensors](/sensors/)** — the sensors that show up on the sensor topics and in Home Assistant, and the expose toggle that controls it.

[^detsensors]: Detection sensors (motion, object, audio, face, license plate and the like) get no entity of their own. They feed the Motion and detection entities above. Media players get none either, Home Assistant has no MQTT media player. The [camera.ui integration](/home-assistant/integration) brings them in.
[^anon]: Clearing the username or the password lets the built-in broker accept any client without credentials.
[^test]: Testing the built-in broker before it's ever been saved reports that the broker isn't running.
