---
title: Dashboard cards
---

# Dashboard cards

Four cards put camera.ui on a Home Assistant dashboard: a camera, a saved [camview](/cameras/camview) view, a strip of recent events and a sensor. A click on a camera or an event opens the camera.ui dialog with the live picture and the timeline, inside Home Assistant.

The cards are served by your camera.ui server, so they always match the version you run. Home Assistant keeps a copy, so a dashboard still renders while the server is down.

<Shot src="/img/home-assistant/cards.png" alt="A Home Assistant dashboard with the events strip, three camera cards and a camview view" />

## Before you start

Set up the [integration](/home-assistant/integration) first. It registers the cards for you, so they appear in the card picker with no resource to add by hand.

Who may use them is an integration option: **Administrators only** by default, or all Home Assistant users. See [card access](/home-assistant/integration#card-access).

## camera.ui Camera

One camera, as the snapshot tile you know from the home view or as the full live player.

```yaml
type: custom:cameraui-card
entity: camera.front_door
mode: snapshot
click: popup
```

- **entity.** Required. A camera.ui camera entity.
- **mode.** `snapshot` (default) shows the tile with its refreshing picture, `live` runs the player in the camera's [activity mode](/cameras/live-view#activity-mode-always-on-and-standby).
- **click.** What a click does: `popup` (default) opens the camera.ui dialog, `ha` jumps to the camera in the sidebar panel, `none` does nothing. On a touch screen the first tap with `popup` or `ha` shows the controls, the next one opens the dialog or the panel.
- **title.** Overrides the name shown on the card.
- **fit.** `contain` (default) shows the whole picture, `cover` fills the card and crops.
- **controls** and **toolbar.** Turn the player controls or the toolbar above them off.
- **detection_indicator.** Turn off the marker that lights up while the camera detects something.

## camera.ui View

A camview view as a widget: the cameras you arranged there, in the same layout.

```yaml
type: custom:cameraui-view-card
view: Garden
```

- **view.** The name of the view to show. Without it the card asks you to pick one.
- **rearrange.** Set to `false` to hide the rearrange button, so the layout cannot be changed from the dashboard.
- **activity_mode.** `per-camera` (default) takes the mode the view has in Camview, or each camera's own [activity mode](/cameras/live-view#activity-mode-always-on-and-standby) where the view has none. `always-on`, `activity` or `standby` sets one mode for the whole view. A tile with its own mode or on snapshots in the view keeps that.

## camera.ui Events

The recent events strip, with thumbnails. A click opens the event.

```yaml
type: custom:cameraui-events-card
entities:
  - camera.front_door
  - camera.driveway
```

- **entities.** Limits the strip to these cameras. Left out, it shows every camera.

## camera.ui Sensor

One sensor as its [card](/sensors/controls#cards) from Home, with the same controls.

```yaml
type: custom:cameraui-sensor-card
sensor: 3f2b8c1e-7a4d-4e2f-9b6a-1c5d8e0f2a7b
size: auto
```

- **sensor.** Required. The editor lists the sensors of the server by name and room.
- **size.** `auto` (default) picks the design from the card's size in the sections view: one row is a compact row, one column narrow is an icon, a square is a tile, wider or taller boxes get the widget, and a large box the full view. `mini`, `small`, `medium`, `widget` or `large` keeps one design at every size. In a masonry view `auto` stays a row.

Users without admin rights in camera.ui see the card without controls.

## Glass look

Every card has an **Appearance** option in its editor. **Glass** makes the card translucent, blurs what lies behind it and adds a soft shadow, in the light and the dark theme.

```yaml
type: custom:cameraui-sensor-card
sensor: 3f2b8c1e-7a4d-4e2f-9b6a-1c5d8e0f2a7b
appearance: glass
```

- **appearance.** `default` keeps the solid card, `glass` turns the look on for this card.

It shows best on a dashboard with a picture or a gradient as its background, which you set in Home Assistant in the settings of the view or with a theme.

## Next steps

- **[Home Assistant integration](/home-assistant/integration)** — entities, automations, card access and the media browser.
- **[Camview](/cameras/camview)** — build the views the view card shows.
- **[Controls & states](/sensors/controls#cards)** — what the sensor cards do.
