---
title: Timeline & playback
---

# Timeline & playback

Each camera's **timeline** scrubs through its recorded footage, with marks where events happened.

<Shot src="/img/recording/timeline.png" alt="Recording timeline and scrubber" />

## Reviewing footage

- **Scrub** along the timeline. Scrubbing uses the low-resolution stream.
- **Play and pause**, skip 30 seconds back or forward, and change the **speed** between 0.25x and 8x. When the connection or the device cannot keep a high speed, playback switches to the low-resolution recording until you slow down again.
- **Find an object.** Admins only. Open **Find**, tap a person or a vehicle in the picture, and get the moments that show it. See [Find an object](/detection/find-object).
- **Event marks** show a thumbnail. Click one, or a full event bar, to play from where it began. On a computer, hovering a thumbnail plays a larger preview next to it, with its time span. On a phone or tablet, hold it: the preview plays above a menu. A right-click opens the same menu on a computer: **Jump to event** and [what a card's menu holds](/recording/browsing#reading-a-card).
- **Motion, sounds, sensors and line crossings** within an event show as small dots, each where it began. Dots too close together for the zoom become one with a count next to its icon. Hover a dot to see what it was and when, click it to jump there.
- **Rings and alarms.** A doorbell press, siren, security system, contact event or alarm sound shows as a full event bar with its own icon and a snapshot, even when the camera saw nothing. A ring during a running motion event appears right away, not after the motion ends.
- **Filter, Export recordings, Lock recordings and Delete recordings** sit behind the arrow button in a corner of the timeline. A dot on the arrow means a filter is on, **Reset filters** at the top of the filter puts it back to the defaults.
- **Filter by event type.** The filter button picks which event types get a picture or a dot on the timeline and a card in the detections list, the bars stay. **Other sound** is off by default, **Motion** on cameras with object detection. Where two pictures would overlap, an object wins over a sensor, then an alarm sound, another sound and motion. Each camera keeps its own filter, on its timeline and in its event dialogs. The Camview timeline over several cameras has a separate one. Both stay with your account.
- **Filter by zone.** In the filter, turn on **Filter by zone** and mark areas on the camera picture to keep only events detected inside them.
- **Zoom** from an overview down to seconds: pinch the timeline with two fingers or scroll with Ctrl held. Larger screens also have a zoom slider or buttons. At the deepest level scrubbing is frame-accurate in the playback quality and the timeline shows a **Fine scrubbing** badge. When a full picture takes too long to load, dragging shows the low-resolution stream and the picture turns sharp when you let go.
- **Jump to a day** with the calendar. Days with footage are highlighted.

## Playback quality

Each camera has a **Playback source** in its [settings](/cameras/settings), under **Interface**: **Auto**, **High resolution**, **Mid resolution** or **Low resolution**. Auto is the default and the one to keep.

A recording can have a hole in one quality and not in another, for example when the high stream dropped out while the low one kept going. On Auto, playback takes the best quality that has footage at that spot, with a badge naming it while it is not the top one, and switches back once the high recording resumes. A pinned quality stays put, hole included.

In [Camview](/cameras/camview) the resolution from its bar counts instead, and High resolution there works like Auto. Scrubbing in Camview always uses the low resolution.

## When a camera was not recording

Icons next to the bar say what was going on. Hover or tap one for the details and the exact times. A small number means that several things happened close together, the details list all of them.

- **Red area, "No recording".** The camera recorded nothing, because it was offline or camera.ui could not be reached. **Recording paused** means the storage is full, **Recording lost** that the disk was too slow even for the lowest quality. See [Storage & retention](/recording/storage#where-recordings-are-stored) for a disk that keeps up.
- **Purple bar.** The camera was in [privacy mode](/cameras/privacy-mode) and recorded nothing.
- **Blue bar.** The NVR plugin ran on another host. Those recordings are there and not shown here.
- **Orange line beside the bar.** A quality is missing, because its stream was gone or the disk was too slow for it. There is still footage, and Auto plays it.
- **Blue or purple line beside the bar.** A recording on request, or privacy mode while recordings went on.
- **Short line across the bar.** A single moment, for example a start of the NVR plugin or a recording that could not start.

Everything spans exactly from where it started to where it ended. Blips shorter than 15 seconds don't show.

When an outage has phases (the high stream goes first, the rest follows, one comes back before the other), each phase is drawn as what it was, and one text gives the total duration.

In a timeline for several cameras, privacy mode of one camera is always a line beside the bar, and the details name the camera.

## Timeline, detections and find

The panel switches between its views: **Timeline**, **Detections** and, for admins with the NVR plugin, **Find** for the [object search](/detection/find-object), with the number of matches next to it. **Detections** lists what was detected: day, time, duration, a preview image and icons for the detected types. Click an entry to jump to it, hover it to play its preview in place, or hold it on a phone or tablet like a timeline thumbnail. Playback runs from one entry to the next, and a detection shorter than 5 seconds plays for 5 seconds.

Above the vertical timeline the views are a switch, in the strip below the picture icons in its top row. A narrow strip shows only the icon of the current view, tap it for the others. On a phone, dots at the bottom of the timeline show the view, tap one or swipe sideways.

## Several cameras at once

In [Camview](/cameras/camview), the timeline follows the camera you open and shows its recordings and events. Only that camera decodes, so scrubbing stays fast in a busy layout. The event filter can show the other cameras' events too, and clicking one jumps to it.

## Trimming

**Export recordings** on the timeline turns on trimming: drag the handles to set start and end, then export the selection. See [Export & download](/recording/export).

## Locking a range

Admins can keep a stretch of footage past the [retention](/recording/storage#how-long-they-re-kept): **Lock recordings**, drag the handles over the span, pick how long with the timer button next to the check (**Forever** by default), then confirm with the check. A lock covers every quality of the camera in that span and the events in it, also when the disk runs full. The time counts from when you lock. Once it is over, the normal retention applies again and footage older than that goes with the next cleanup.

Locked stretches show yellow on the recording bar, with a lock at their end. Click the lock to change how long it holds or to unlock it. **Locked recordings** at the top of **Detections** lists every lock of the camera with the space it takes, click one to jump there.

## Deleting a range

Admins can delete footage from the timeline: **Delete recordings**, drag the handles over the span, then **Delete selection**. The footage and every event inside it are removed for good, per minute, on every open device. The most recent minutes are still being written and can't be deleted yet. When the span holds locked footage, the confirmation lists it: with **Delete locked recordings too** off it stays and the rest goes.

