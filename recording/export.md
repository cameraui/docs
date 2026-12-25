---
title: Export & download
---

# Export & download

## Export a clip

<Shot src="/img/recording/export-trim.png" alt="Trimming a clip on the timeline" />

On the [timeline](/recording/timeline-playback), drag the trim handles to the start and end, then export an **MP4**. The download button asks for **Best quality** or **Smallest files** and shows the size of each. Smallest files takes the lowest stream the camera records. Best quality takes the highest one that covers the whole selection, also from a [recording on request](/recording/#recording-on-request). A quality with longer holes is left out, so nothing is missing from the file. If the camera records only one, the download starts right away. A selection of more than 24 hours is exported like in the dialog below, as one MP4 per day in a ZIP.

## Export multiple recordings

<Shot src="/img/recording/export-recordings.png" alt="The Export recordings dialog" />

The download button in the Recordings view opens **Export recordings**: one or more cameras, a time range across days, a quality (Best quality or Smallest files), and optionally a timelapse interval. You get one MP4 per camera per day (first and last day cut to the selected range, days in between in full) and a size estimate up front. Several files come as one ZIP, a single file as a plain MP4.

Both exports convert the recordings of an MJPEG camera to H.264. That takes longer, and the files end up well below the dialog's size estimate.

A clip or a single file is sent while it is read from the recordings: the download starts at once, nothing is written to the disk, and the MP4 plays while it is still loading. A ZIP is put together one file at a time on the disk with the recordings and needs room there for about twice its largest file. One that would leave too little room for recording is refused, a shorter range or **Smallest files** helps.

Only a few exports run at the same time, and a download that stays paused for several minutes is cancelled. Recordings a running export still needs are kept for it. If a download takes hours, those past their retention can still be deleted and are then missing from the export.

## Timelapse

Both export flows can produce a **timelapse** instead, sampling frames at an interval to compress a long period into a short clip.
