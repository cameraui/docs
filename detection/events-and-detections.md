---
title: Events & detections
---

# Events & detections

When detection fires, camera.ui groups what it finds into an **event**.

<Shot src="/img/detection/event-detections.png" alt="An event with its detections" />

## The pieces

- **Event.** Everything that happens during one continuous burst of activity at a camera. An event has a start and an end, and can update as it goes.
- **Segment.** A stretch of an event where the AI kept seeing objects, with its own thumbnail. Objects leaving and coming back start a new segment, and an event where the AI never sees an object, like a doorbell press with nobody in view, has none.
- **Detection.** Something the AI found in a segment, such as a person or a vehicle, with a confidence score.
- **Attribute.** Extra detail on a detection, such as a recognized face, a license plate, or a semantic (CLIP) embedding used for search.

## Triggers vs detections

- A **trigger** is a signal that something happened: motion, a doorbell, a contact sensor, an alarm sound. A trigger can start an event on its own.
- A **detection** is what the AI actually recognized in the video, like an object, a face, or a plate.

You can filter and alert on a doorbell press (a trigger) or only when a person is seen (a detection).

## What the views list

[Home](/cameras/home) and [Recordings](/recording/browsing) list an event when it holds an object, a sensor trigger or an alarm sound: glass breaking, a scream, a gunshot, an alarm, a siren, a smoke or car alarm, or a doorbell. Events with only motion or other sounds, such as speech or a dog barking, stay out until you filter for them. A camera without object detection lists its motion-only events too. On the [timeline](/recording/timeline-playback) they keep their thin bar.

## The picture an event carries

Every card, push and AI description shows one picture for the moment, and camera.ui picks the frame and the crop for it. It frames the subject, so a person arrives as a whole person, not as a close-up of a shoulder. Whatever moves in the picture at the same time is framed with it, whatever stands still is not. When a face is recognized later in the same event, the "Unknown" crop is dropped rather than kept alongside the name.

A camera that reports detections without saying where in the frame they were, many Reolink and ONVIF cameras, gives nothing to frame. When camera.ui runs motion detection on the camera's picture itself, the moving part is framed instead, which is less precise. Otherwise the picture shows the whole scene. An [object assist](/detection/ai-backends#object-assist) plugin gives those cameras real boxes.

## Stationary objects

**Ignore stationary objects** is on by default in a camera's [Settings → Detection](/cameras/settings): once an object (a parked car, a bin) has held still for a while, camera.ui stops counting it as a detection, across later events too. Its box still shows in the live view. It counts again once it moves off the spot, or if the camera pans or tilts. A person who keeps leaving their spot and coming back keeps counting. Small movements while sitting or standing are not enough for that.

## The detection trace

Every event keeps a record of what the detector actually saw. Admins open it from the dots menu on a card in [Recordings](/recording/browsing) or the trace icon in the event dialog. Opened from a card it starts at the moment the card shows, from the camera view at the moment on screen. For an event that ran for hours, click the clock next to the frame count below the picture to jump to a time; **Earlier frames** loads what came before.

It steps through the event frame by frame with pictures from the recording, keeping only a few frames around each activity, and shows per frame the objects and the tracks they belong to, the motion boxes, the raw detections from 25 % confidence up, the camera's own detection reports, and the zones as they stood at the time. Where something was seen but did not become an event, the trace names the reason: under the confidence threshold, inside a privacy zone, outside the object zones, a label the zone does not accept, cut off at the edge of a [zoomed motion window](/detection/ai-backends#where-detection-looks), or a track too young to be confirmed. On a camera's own report, the raw detections are what [object assist](/detection/ai-backends#object-assist) found on that frame. What it found is labelled **object assist**, what only the camera reported **camera AI**. When it did not find a reported object, the trace says so, and the event keeps the camera's report. Faces and plates dropped by the camera's settings show dashed, with the setting they missed. When a less certain sighting kept a track going, the track shows that frame's confidence next to the last certain one. Each face read shows whom it matched, or who came closest when nobody did (both people when two came about equally close), and how many reads agree on the name. Every track carries its state, from tentative through active, stationary and lost to departed.

For the whole event, **Triggers** lists what started it and kept it going (motion, sounds, sensors and line crossings), each with the times it went off, counted from the start of the event.

Frames zoom like the live view (wheel, pinch, double tap). On a phone, a swipe down on the title or the picture closes the trace. An event without a recording shows its detection data without frames. If the browser cannot decode the main stream, the pictures come from the smaller one and are matched by time instead of exactly.

**Download bundle** packs the whole trace into one file for a bug report. The video in it covers the whole event, or the 10 minutes around the selected frame when the event ran longer.

## Where events show up

Events drive the rest of camera.ui:

- **[Recordings](/recording/browsing)** — browse and filter past events.
- **[Notifications](/notifications/)** — get alerted about the ones that matter.
- **[Semantic search](/detection/semantic-search)** — find events by describing them.
