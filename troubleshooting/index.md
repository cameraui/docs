---
title: Troubleshooting
---

# Troubleshooting

The most common issues and where to look. The **[Logs](/admin/logs)** show what the server is actually doing.

## A camera won't connect

- Check the camera's **[sources](/cameras/settings)**. The Sources tab shows each stream's live status, detected codecs, and URL.
- Make sure the **stream URL and credentials** are correct. Test the RTSP URL in a player like VLC to rule out the camera itself.
- Confirm the camera is on the **same network** as the server, or otherwise reachable from it.
- For brand or discovery-based cameras, check the relevant **[protocol](/cameras/protocols)** or [plugin](/plugins/).

## Live view is black or won't play

- A red circle at the top right of the player means live view is unavailable. Hover or tap it for the reason the streaming engine gave.
- Check the source's **codec** in the Sources tab; very unusual codecs may need transcoding.
- Try a different **streaming mode** in the camera's [interface settings](/cameras/settings).
- Enable **[hot mode and preload](/cameras/add-camera#source-options)** on the source for faster, more reliable opening.

## Detection isn't firing

- Make sure a **motion engine** and, for objects, an **[AI backend](/detection/ai-backends)** are assigned to the camera. See [Set up sensors](/sensors/setup).
- Lower the **confidence** or **motion sensitivity** in [Settings → Detection](/cameras/settings) if events are missed.
- Check your **[zones](/cameras/zones-and-masks)** cover the area, and that the type you expect is listed on one of them.
- Remember the **cascade**: object, face, and plate detection only run after motion or another trigger. See [Detection](/detection/).

## OpenVINO can't find the GPU on bare metal

The OpenVINO plugin logs `libOpenCL.so.1: cannot open shared object file` when the host is missing Intel's OpenCL runtime. Install it with `sudo apt install ocl-icd-libopencl1 intel-opencl-icd`, and make sure the service user is in the `render` and `video` groups. See [Linux → Hardware acceleration](/install/linux#hardware-acceleration).

## No notifications

- Check the **[notification settings](/notifications/)** on the device: the master switch, quiet hours, and whether the device is registered.
- Check the **camera's** notification settings: which objects, sounds, and sensors it alerts on.
- For **push to a phone**, you need the native [mobile app](/install/mobile), [camera.ui Cloud](/remote/cloud) set up, the NVR signed in under **Settings → Recordings**, and notifications turned on in **Settings → Notifications**. A browser uses [push in the browser](/notifications/#push-in-the-browser) instead. If push went quiet, the app usually shows a note with a **Fix** button that sets the phone up again. An outdated app gets no push: update it and open it once. See [Getting push on your phone](/notifications/#getting-push-on-your-phone).

## Recording isn't working

- Recording needs an **active subscription**. See [Recording](/recording/).
- Confirm the camera's **recording mode** is set, either continuous or event.
- Check **[storage](/recording/storage)**: a full disk with **Strict** retention pauses recording until you free space. **Overwrite** only pauses once other data fills the disk and no older recordings are left to delete. Recording also pauses while the storage path can't be reached.
- If **Settings → Recordings** warns that the storage volume is small, recordings rotate away quickly. Either the disk really is that small, or a storage mount you expected never mounted: check the path in **[storage](/recording/storage)**.

## Can't reach the server remotely

- While the app can't connect, it names the cause where it knows it, below **Cannot reach your home server** or in the bar at the bottom. **camera.ui Cloud can't find your server right now** means the server is off or has no internet connection. **This server opens at home or over VPN only** means no remote access is set up yet.
- Open **[Settings → Remote access](/remote/)** and select the info button next to the **connection status**. **Connection details** names the address in use, what the server sees, and every address that was tried with its timing and failure reason. **Copy details** copies the lot for a bug report.
- Confirm cloud access is **enabled** and the server is **registered**, with the tunnel connected.
- In the [cloud dashboard](/remote/cloud#the-cloud-dashboard), **Cloud access is turned off on the server** means the **Enabled** switch in the server's **Cloud** card is off. **Last online** marks a server that has not reached the cloud since then. If that is a leftover entry from an earlier install, remove it and open the current one.
- For a direct connection, use **Test connection** to check the address is reachable.
- The mobile apps need [camera.ui Cloud](/remote/cloud) to connect from outside your network.
- Behind a login proxy such as Pangolin or Authelia, a browser stuck on **Cannot reach your home server** needs its site data for camera.ui cleared once, see [Reverse proxy](/remote/reverse-proxy#behind-a-login-proxy).
- If the app connects over the internet while you're at home, check the **Network** card on the same page: an IP address missing from **Server addresses**, or a **Local address** that doesn't answer, sends the app out over the internet instead.

## I can't sign in

If you know the account but not the password, another administrator can set a new one in **Settings → [Users](/admin/users)** (user menu → **Edit**).

The **master** account is the exception: no other administrator can change it. To reset it, create an empty file named `reset-password` in camera.ui's `volume` folder and restart camera.ui:

- **Docker.** `/data/volume` in the container, for example `docker exec <container> touch /data/volume/reset-password`.
- **Proxmox.** The same inside the LXC: `pct exec <CTID> -- docker exec cameraui touch /data/volume/reset-password`.
- **Linux.** `~/.camera.ui/volume` of the service user.
- **Desktop app.** The folder under [Where your data lives](/install/desktop#where-your-data-lives).
- **Home Assistant app.** `/data/volume` inside the app. The sidebar panel signs in without a password, only the direct address on port 3443 asks for it.

The master then signs in from your own network with its username and the password `admin` and has to set a new password right away. Its sessions are signed out and two-factor authentication is off. The log names the account, and the file removes itself.

## Run diagnostics

**Settings → System → Diagnostics** checks the system, storage, video hardware, plugins, workers, cameras and WebRTC. Each area shows whether it passed. Areas with a problem open on their own and say what to do about it. The video hardware test decodes, crops and encodes short clips and takes a snapshot on every decoder of the machine, so it also finds drivers that deliver a wrong picture.

In Docker, on Proxmox and in Home Assistant the report also covers the container. For Docker and Proxmox it names graphics cards and AI accelerators that the host has but the container didn't get, an image variant that doesn't fit the graphics card, and a data folder without a volume.

**Check device** under **Playback, sound and microphone** tests the browser or app you are using: HTTPS, the video decoder for recordings and scrubbing, live view without WebRTC, sound and the microphone.

**Test live view** under **Live view over WebRTC** opens a camera over WebRTC from the device you are using. The test says how far the connection gets and what to change, and the result goes into the copied report. Run it on the device and in the network where live view doesn't work, on your phone over mobile data for example.

**Copy report** and **Download** give you the report in English for a question or a bug report. It leaves out camera names, addresses and accounts.

If camera.ui doesn't start or you can't open it, run the check on the machine itself:

```sh
cameraui diagnose
```

- **Docker.** `docker exec <container> cameraui diagnose`
- **Proxmox.** `pct exec <CTID> -- docker exec cameraui cameraui diagnose`
- **Home Assistant.** `docker exec $(docker ps -qf name=_camera_ui$) cameraui diagnose` in the Advanced SSH & Web Terminal app, with its protection mode off

Without a sign-in it covers the machine and the video hardware. With `--username <admin>` or an admin API token in `--token` you get the full report of the running server, in Docker with `docker exec -it`. `-o report.txt` writes it to a file, `--json` prints it as JSON. The exit code is 1 when the check finds an error.

## Getting more detail

- Open the **[Logs](/admin/logs)** and filter or search for the issue. You can download the log to share when asking for help.
- For deeper inspection, the **Terminal** gives a shell on the server.

## Still stuck?

Ask the community on [Discord](https://discord.gg/bBGnGcbz8N) or [Reddit](https://www.reddit.com/r/cameraui/), or open an issue on [GitHub](https://github.com/cameraui/camera.ui). Include the [diagnostics report](#run-diagnostics), your logs and the steps that led to the problem.
