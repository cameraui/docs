---
title: Camview
---

# Camview

Camview shows several cameras at once in a grid.

<Shot src="/img/cameras/camview-grid.png" alt="Camview multi-camera grid" />

## Create a layout

1. Open **Camview** and select the plus (**New View**).
2. Give the view a name and pick a grid size, from a single camera up to 64 in an 8x8 grid.
3. Select **Next** and fill the empty places as described below.

## Edit a view

The pencil in the top bar edits the open view in place. The tiles stay where they are and show a still picture, empty places show as dashed outlines, and on a wide screen the camera list slides in on the right. **Save** keeps your changes, **Cancel** drops them.

- **Add cameras.** Drag a camera from the list onto an empty place. **Add all cameras** below the list fills every empty place, and when there is nothing left to add it reads **Remove all cameras**. On a narrow screen tap the plus in an empty place, both buttons and a plus for a single camera float at the bottom right.
- **Move and swap.** Drag a tile onto another place, on a phone or tablet after holding it for a moment. A dashed outline shows where it lands, and the tile in the way moves over to your tile's place. On an empty place the camera moves there, on another camera the two swap places and each takes the other's size.
- **Free spots.** On a computer you can also drop a camera on a free spot of the grid. A placed camera moves there with its size, one from the list gets a new place.
- **Resize.** On a computer, drag a tile by its bottom-right corner. Tiles in the way move down to make room.
- **Remove and add places.** The minus in a camera's corner takes it out of the view and leaves an empty place. The cross removes an empty place, **Add place** at the bottom right adds one at the first free spot, below the grid when it is full.
- **Auto-arrange** in the top bar removes the empty places and packs the tiles together. **Fit aspect ratios** removes them as well and sizes each tile to its camera's aspect ratio.

On phones the cameras sit in one column, so moving changes their order, and resizing and fitting aspect ratios aren't there. A view itself is saved to your account. Its arrangement is kept in the browser you made it in, and phones and computers keep their own.

## Set up each tile

While you edit a view, the options button in a camera's top-right corner sets two things for its tile:

- **Activity mode.** Like the view, or its own [activity mode](/cameras/live-view#activity-mode-always-on-and-standby) that wins over the one in the bar.
- **Picture.** **Live**, or a snapshot every 2 seconds up to once a minute. A snapshot tile shows a still picture that refreshes at that pace, and its time shows next to the options button. A click shows the camera live, with the **Activity** mode also when something happens.

Snapshot tiles use the camera's own [snapshots](/cameras/home#snapshots-and-how-they-refresh) and only ask for a new one when the last is older than their time. A camera set to **Only on request** keeps its picture.

To set many tiles at once, select **Select cameras** at the bottom right, tap the cameras and pick an activity mode or a picture for all of them, or remove them from the view.

## Several cameras in one tile

A tile can hold a group of cameras and shows one of them at a time. While you edit a view, **Cameras in this tile** in the tile's options adds or removes cameras, one that has a tile of its own is greyed out there. The minus in the corner takes the whole group out of the view.

Dots at the top of the tile show which camera is on. A click on a dot or a swipe across the tile switches. With more than one camera the options add:

- **Switch cameras.** By hand, or every 10 seconds, 30 seconds or minute.
- **Jump to a camera.** On motion or on a detection the tile shows that camera and stays on it while it sees something.

A group stays on its camera while you talk, play back recordings or have it enlarged or in fullscreen. The timeline shows the recordings of every camera in the group, playback runs for the one on show.

## Fit the picture to the card

The **Picture in the card** button in the top bar offers four choices:

- **Keep aspect ratio** (default) and **Fit inside** show the whole picture, with black bars where the shapes differ.
- **Crop to fit** fills the card and cuts off the edges.
- **Stretch to fit** fills the card and distorts the picture.

The choice is saved with the view, so it follows your account to every device, and it applies to live and to playback. Expanding a tile, fullscreen and zoom always show the whole picture again. The button is on computers only, but a view keeps the fit you picked there when you open it on a phone.

## Control all cameras at once

A bar at the bottom of the grid controls every camera in the view together. The microphone in its middle talks to all cameras with two-way audio at once, click it again to stop. Next to it you can:

- Pick the resolution for all.
- Pick the streaming mode for all (Auto, WebRTC, MSE).
- Mute or unmute all.
- Turn the detection markers on or off.
- Pick one activity mode for all (Always On, Standby, Activity), or **Per Camera** to let each camera keep its own [activity mode](/cameras/live-view#activity-mode-always-on-and-standby). Per Camera is the default. Each view remembers its mode, a tile with its own mode keeps it.
- Fullscreen the whole grid.

With a tile expanded, resolution, streaming mode, sound and the microphone act on that camera only.

The arrow at the right end of the bar folds it into a button in the corner. Click that button to bring the bar back. In fullscreen the bar starts hidden, the button next to the exit button shows and hides it. The timeline button there brings the timeline in below the grid.

## What a camera is seeing

While a camera sees something its tile glows, and small icons name what is in the picture: motion, person, vehicle, face, plate and the rest. An object's icon stays while camera.ui still tracks it, motion while the motion sensor reports it. **Detections** in the bar at the bottom switches both off for the whole view. The choice is saved with your account.

## Focus one camera

Click a tile to expand it to the full view, click it again to go back to the grid. A sleeping tile (moon icon) only wakes on that click, the next one expands or collapses it. On a touch screen the first tap shows the tile's controls, the next one expands it. A view with a single tile stays as it is.

The fullscreen button in a tile's control bar shows that camera alone. There the dots in the control bar also offer **Shortcuts** and a **Timeline** for this camera. If you play back recordings there, the other cameras pick up the same point in time when you leave fullscreen.

## Playback across the grid

Open the timeline to scrub through recordings for the whole view at the same time, with playback kept in sync across every camera. See [Timeline & playback](/recording/timeline-playback).

With a single camera in the view, or one tile expanded, the timeline also has **Export** for that camera, as on the camera page. The clip is saved in the highest recorded quality. See [Export & download](/recording/export).

## Find objects across the grid

Switch the grid's timeline to **Find** or press <kbd>F</kbd>. Every tile can be picked then, each one freezes on its own while the others keep playing, and the matches of all picks form one list. The tile of a camera without object detection says **No object detection**. A scrub moves every frozen tile to the new moment. A tile in fullscreen has **Find** in its own timeline, a match of another camera opens that camera. See [Find an object](/detection/find-object#picking-an-object).

## Performance

Camview starts every camera at its **low resolution** so a full grid stays smooth. The resolution in the bar applies to live view and to recordings, scrubbing through recordings stays at low. A single view holds up to **64** cameras. Give your cameras a low-resolution [source](/cameras/add-camera#sources-and-roles). With many cameras in one view, set the activity mode in the bar to **Activity** or **Standby**: most tiles then show a still picture until something happens or you click them. Tiles on [snapshots](#set-up-each-tile) keep that picture current without a stream. A tile with [several cameras](#several-cameras-in-one-tile) streams only the one it shows.
