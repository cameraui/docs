---
title: Home
---

# Home

Home is where camera.ui opens. The bar at the top holds its pages: **Cameras**, **Home** and one page per room. What goes on them and how is under [Customizing Home](/cameras/home-customize).

<Shot src="/img/cameras/home-cameras.png" alt="The Cameras page of Home with the events strip and camera cards" />

## Pages

- **Cameras.** Every camera as a card, with the latest events above. A new camera joins at the end by itself. With no cameras yet, **Get started** takes admins to [add one](/cameras/add-camera).
- **Home.** Your own page. It starts empty, and you put on it whatever you like from any room.
- **Rooms.** A room's page fills itself with the cameras and sensors of that room, and new ones appear by themselves while **Show new devices** is on. A sensor without a room shows on no page by itself, the [categories](/cameras/home-customize#categories) still reach it.

**Home opens with** under **Settings → Appearance** sets the first page per device, so a tablet in the kitchen can open on the kitchen. Admins create a room with the plus next to the pages. While you edit, the eye on a room hides it and dragging a room changes the order. On a phone that is **Arrange rooms** in the room menu.

## Camera cards

A tap on the picture opens the camera. Play starts the live stream on the card, which then adds the speaker, talk and fullscreen. A disabled camera or one in [privacy mode](/cameras/privacy-mode) shows that instead of its picture.

For admins, the three dots or a right-click on a computer open the camera's actions: settings, log, pausing detection, privacy mode, pausing recording (with an NVR plugin and recording on) and disabling the camera. Pauses set here have no end, the [action widgets](/cameras/home-customize#widgets) offer durations.

A card can hold several cameras, picked under **Camera options** while you edit. Swipe or drag sideways to switch. **Switch cameras** changes on a timer, **Jump to a camera** brings up the one with motion or a detection.

### Events

The strip above the camera cards shows the latest moments, scrollable sideways. A visit with several phases shows one card per moment, like the timeline, and selecting a card opens it at that moment. Cards with a recognized face or a read license plate get arrows to browse the pictures, and resting your finger on a card (or hovering on a computer) plays a short preview. [Episodes](/detection/episodes) appear as a mosaic card showing how many cameras took part.

Its filter sits in the **Page** tab while you edit the Cameras page, and on every **Events** widget. It decides which cameras show which kinds of event, each with its own list of cameras. Person, vehicle, animal, face, license plate, sensor and alarm sound show on every camera until you remove one. **Other sound** shows on no camera until you pick some. **Motion** shows on cameras without object detection, on the others once you pick them. An event only disappears when everything in it is hidden. See [What the views list](/detection/events-and-detections#what-the-views-list). Hidden events are still detected, recorded and found in [Recordings](/recording/browsing).

## Snapshots and how they refresh

The card picture is a stored still image, reused across the app. The source it comes from is set with [Use for snapshot](/cameras/add-camera#source-options). When a camera takes a new one is set under **New picture** in the **Snapshot** section of the [camera settings](/cameras/settings):

- **Regularly.** A timer takes a picture every 10 seconds to 1 hour (60 seconds by default). Looking at the camera never wakes it.
- **When viewed.** A new picture only when someone looks at the camera and the stored one is older than the age you set.
- **Only on request.** The camera is left alone until an automation or the API asks. Made for battery cameras.

A picture taken by an automation shows up on the cards right away, in every mode. Disabled cameras are never asked for a new one.

If a camera is offline or slow to answer, the card keeps the last picture it had rather than going blank.

## The snapshot age badge

The badge in the top right corner of a card shows how old its picture is, counting up every second.

It reads `now` for the first second, then seconds (`14s`), minutes (`3min`), hours (`2h`), days (`5d`), months (`2m`), and years (`1y`).

The badge resets with every new picture, and a small spinner next to the age shows the update. While a card is open it stays around the interval on **Regularly** and around the age you set on **When viewed**. A badge climbing well past that means the camera is not delivering, usually because it is unreachable. On **Only on request** a high value is normal until the next picture is taken.[^badge]

## Next steps

- **[Customizing Home](/cameras/home-customize)** — widgets, profiles and kiosk mode.
- **[Live view](/cameras/live-view)** — watch a camera, with the player controls.
- **[Camview](/cameras/camview)** — several cameras at once in a grid.
- **[Camera settings](/cameras/settings)** — sources, room, detection, and everything per camera.

[^badge]: The badge is only shown on the cards on Home, not in the player or in Camview.
