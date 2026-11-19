---
title: ONVIF export
---

# ONVIF export

camera.ui can hand its cameras to other apps as ONVIF devices: another NVR, an ONVIF client, or the ONVIF integration of Home Assistant.[^h265] The ONVIF server holds all cameras in one device, and each camera can also get a device of its own. Snapshot sources and disabled cameras are left out.

## ONVIF server

The ONVIF server is off by default. Switch on **ONVIF server** under **Settings → [Streaming](/admin/streaming)** and save. In the other app, add an ONVIF camera with the address of the camera.ui server and port 2005. An app that asks for the full address takes the one in **Address**, `http://<server>:2005/onvif/device_service`.

Every camera is a video source of this device, with its high, mid and low resolution streams as profiles. camera.ui keeps the list up to date on its own: adding, renaming, disabling or removing a camera changes it without a restart.

## A device per camera

Some apps take an ONVIF device as a single camera and add only one camera of the device with all cameras. Give such an app each camera as a device of its own: in the camera's settings, open **Streaming**, switch on **ONVIF export**, enter a free **ONVIF port** and save. In the other app, add the camera with the **Address** shown below the port, `<server>:<port>`.

The device of a camera has only this camera's streams and runs whether the ONVIF server is on or not. A disabled camera keeps its port and gets its device back when you enable it again.

## Search

While a device runs, camera.ui answers the ONVIF search of other apps in the network.[^docker] Some apps list only one camera per server: add the others with their address.

## Login

The ONVIF server asks for no login: anyone who reaches the port sees the names of all cameras. Keep the ports inside your own network.

The video itself runs over RTSP and needs the **Username** and **Password** of the **RTSP** card under **Settings → Streaming**. Enter them as the camera's login in the other app. If they are still `admin` and `admin`, change them before you turn the export on. What an RTSP client gets without a query of its own is set by **Default query**, video and audio unless you changed it.

[^h265]: Home Assistant's ONVIF integration only takes H.264 streams and leaves out a camera's H.265 profiles.

[^docker]: In Docker the search needs host networking.
