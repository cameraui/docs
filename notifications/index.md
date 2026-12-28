---
title: Notifications
---

# Notifications

## Where alerts arrive

- **In the app.** Every alert lands in the bell and in the [notification list](#the-notification-list), on every device.
- **Desktop app.** While it's running, including in the tray, it shows native system notifications for the server it's connected to, except while its window is in front. No cloud or account needed.
- **Phone (push).** The [mobile app](/install/mobile) gets push even when it's closed, delivered end-to-end encrypted through camera.ui Cloud.[^license]
- **Browser (push).** Chrome, Edge, Firefox and Safari get push straight from your server, also with no camera.ui tab open. See [Push in the browser](#push-in-the-browser).

## The notification list

The bell shows the newest alerts, **Show all** opens the full list. What the bell lists and counts is set under **Bell** in your [notification settings](#your-notification-settings). Opening an alert marks it read, and a push without a target of its own opens the alert in the list. **Clear the bell** removes only what the bell shows, hold it or right-click it to delete all notifications.

The list keeps the last 100 alerts per camera, per plugin, per automation, per sensor and for camera.ui itself. Alerts from the same camera a few minutes apart fold into one row. Search covers the texts, camera and source names, and the filter narrows the list to **Unread**, **Warnings and errors**, **Cameras**, **Plugins**, **System**, **Automations** or **Sensors**. With **Cameras** or **Plugins**, a second button next to the filter narrows the list to one camera or plugin. A system notification or plugin you switch off in your [notification settings](#your-notification-settings) stays out of the list too. On a phone or tablet, swipe an alert left to delete it, or right to mark it read or unread, in the bell too.

- **Plugin warnings and errors.** When a plugin logs warnings or errors, admins get an entry per plugin or camera that collects them, with how often each message came and when. Once the plugin has been quiet for a while or has restarted, the next warning starts a new entry. **Open log** opens the log of that plugin or camera at the last message and highlights the warnings and errors of that second. If the log no longer reaches back that far, a note says where it starts.
- **Alerts in a loop.** A plugin or automation that sends far more alerts than usual is held back for a short while, and one entry says how many were held back.

Both kinds of entries stay in the list and never push.

### Muting

The crossed-out bell next to the settings in the full list mutes your alerts for 1, 8 or 24 hours or until you turn them back on, the one in the bell for 1 hour. Push and the desktop app stay quiet on all your devices, critical alerts still come through, and the list stays current. While alerts are muted, the bell icon at the top is crossed out and a line above the list says until when. **Unmute** ends it.

The crossed-out bell in the details of a camera alert mutes only that camera for 1 hour.

An [automation](/automations/) can turn push off too, for everyone, one camera or one user. It stays off until an automation turns it back on, also when you delete the automation. The line above the list says so, and **Unmute** ends it. For everyone and for cameras only an admin can do that.

## Getting push on your phone

Phone push needs all of these. If one is missing, alerts only land in the in-app bell:

1. **The native app.** Push to a phone goes to the [mobile app](/install/mobile) from the App Store or Play Store. A browser or the web app (PWA) uses [push in the browser](#push-in-the-browser) instead.
2. **camera.ui Cloud.** Push is delivered through [camera.ui Cloud](/remote/cloud), so the server needs it enabled and [paired](/remote/pairing) to your account. The app opens the server through that account, a server added with [Connect directly](/install/mobile#directly) gets no push. Without a subscription only [a few important alerts](#push-without-a-subscription) reach the phone.
3. **The NVR signed in.** The NVR plugin sends the pushes. Open **Settings → Recordings** and sign in with your camera.ui account in the **License & cloud** card, also without a subscription.
4. **Turned on.** In the app, open **Settings → Notifications** and turn the master switch on. Once the app may send notifications, the phone signs up for push with the server by itself. If you removed the phone from the device list, tap **Sync this device** to get push again.

**Push ends with the sign-in.** When you sign out of the app, or its session ends elsewhere through **Sign out other devices** or a new password, that phone gets no push from this server until you sign in again.

**Push repairs itself after a reinstall.** Reinstalling the app, clearing its data or a new phone resets the push token, and the app re-registers with the server in the background. If it can't (the phone's notification permission is off, say), a **Push notifications stopped working** note with a **Fix** button appears on any screen. **Re-sync** in **Settings → Notifications** does the same. The **This device** row only asks for a sync when the server really doesn't know this phone.

**Mute from the push.** Press and hold a camera push and pick **Mute camera for 1 hr** or **Mute all for 1 hr**. Both apply to this phone and to the server the push came from, and alerts about camera.ui itself still come through. To drop the buttons from one server's pushes, turn off **Mute buttons** under **Push on this device** in its [notification settings](#your-notification-settings).

### The opened push on the iPhone

On iPhone and iPad, press and hold a camera push to open it. You see the moment and switch sensors without opening the app:

- **Clip and Live.** The clip plays right away, **Live** changes to the live picture of the camera. Drag the bar to move through the clip, tap the picture to pause it, and turn on the sound with the speaker. Without [Video in push](#what-each-camera-alerts-you-about) you see the picture instead of the clip. When an alert covers several cameras, the arrow in the live picture shows the next one.
- **Talk.** In the live picture of a camera with [two-way audio](/cameras/live-view#two-way-audio). It opens the app on that camera with the microphone on.
- **Sensors.** Up to six of them, such as lights, locks, sirens and blinds. Tap to switch, drag sideways for brightness, position or speed. Unlocking, opening, disarming and sounding a siren needs a hold, and on a locked phone the hold opens the app instead. Switching takes an admin account, everyone else sees the states.

Without a selection of your own, the sensors of the camera come first, then those of its room. Change that per camera with **Sensors in the opened push**, see [What each camera alerts you about](#what-each-camera-alerts-you-about). When they can be used is set per phone under **Push on this device**.

The live picture and the sensors come straight from your server, so away from home they need [remote access](/remote/).

### Push without a subscription

These reach your phone without a subscription too, everything else stays in the bell and in the browser:

- **Danger at home.** A smoke, carbon monoxide, gas, heat or water [sensor](#sensor-notifications) that goes off.
- **Remote access.** It is down or back, or the server has to be connected to camera.ui Cloud again.
- **From the cloud.** New sign-ins, shared servers and [a server that is offline](/remote/cloud#the-cloud-dashboard).

These alerts are an extra and need a working internet connection. They don't replace a smoke detector with its own siren.

## Push in the browser

Without the app, a browser can get push from your server directly, no camera.ui Cloud needed. Turning on notifications in **Settings → Notifications** in a browser also turns on **This device**, and the browser asks for permission. Later, **This device** switches it on or off, and while the browser has no permission, a note with **Allow** shows above the switches. The browser shows up in the device list as **Web Push**. Each browser and each address of the server is signed up on its own.

- **A trusted certificate.** Browsers only allow push on an address whose certificate they trust: your own domain with an [uploaded certificate](/remote/certificate) or behind a [reverse proxy](/remote/reverse-proxy), or the LAN address on a computer that installed the [downloaded certificate](/admin/system#certificates). On a certificate warning you clicked through, **This device** says so instead of showing the switch.
- **iPhone and iPad.** Only in camera.ui added to the Home Screen, iOS 16.4 or later. Open the server in Safari, pick **Share → Add to Home Screen**, and turn push on in the app you added.
- **Internet.** Your server hands the alert to the push service of the browser maker (Google, Mozilla, Apple or Microsoft), so it needs internet access. The alert is end-to-end encrypted on the way, and the browser loads the picture from your server. Chrome and Edge on Windows and Android show it large, Chrome on a Mac and Firefox as a small picture next to the text. Safari, also on iPhone and iPad, shows no picture.
- **Brave.** Brave turns off the push service it needs. Turn on **Use Google services for push messaging** under `brave://settings/privacy`, then switch **This device** on again.
- **Not twice.** While camera.ui is open and in front in that browser, the alert only shows in the app. The desktop app has its own notifications, so the switch is not there.

Signing out turns push off for that browser. The same happens when its session ends elsewhere, for example through **Sign out other devices** or a new password, until you sign in there again.

## Push stays private

Alerts are end-to-end encrypted before they leave your server. camera.ui Cloud, Google and Apple only forward them and cannot read them. Alerts that camera.ui Cloud sends itself are not encrypted this way: a new sign-in, a shared server or [a server that is offline](/remote/cloud#the-cloud-dashboard). Your phone loads pictures and clips, also with **Video in push**, straight from your own server, so the cloud never sees a frame.

## Your notification settings

<Shot src="/img/notifications/notification-settings.png" alt="Notification settings" />

**Settings → Notifications** belongs to your account and applies on every device you sign in on.[^device]

- **Master switch.** All notifications on or off. Off for a new account, and the other sections only appear once it's on.
- **This device.** On a phone, shows whether it gets push. **Sync this device** sets it up again after you removed it from the device list. In the desktop app, this switches native notifications on or off for that computer alone. In a browser, it turns [push in the browser](#push-in-the-browser) on or off.
- **Push on this device.** Mobile app only, its own card. **Mute buttons** adds the two buttons under a camera push. On iPhone and iPad, **Sensors in the opened push** decides whether they are always usable, usable or shown only in the live picture, or off.
- **Live view on events.** Desktop app only, its own card. See [Live view on the desktop](#live-view-on-the-desktop).
- **Quiet hours.** Silence non-critical alerts during a daily window. Critical alerts still come through, and the in-app list stays current.
- **Bell.** What the bell lists and counts: **Warnings and errors**, **Cameras**, **Plugins**, **System**, **Automations** and **Sensors**, each with its own switch. Warnings and errors follow only their own switch, wherever they come from. What you switch off still reaches your devices and stays in the full list.
- **System notifications.** Alerts about camera.ui itself: server and app updates, plugin updates, an update that failed, a plugin crashing or recovering, a worker with cameras or plugins that is offline for two minutes and comes back, remote access that is down for ten minutes and comes back,[^remote] and a [scheduled backup](/admin/backup#scheduled-backups) that failed. Each one has its own switch.[^admin]
- **Plugin notifications.** Alerts that plugins send, such as a camera going offline or storage filling up. Each plugin has its own switch. Tapping a camera offline or online alert opens that camera's log, where the reason for the outage is usually shown. The NVR's storage, license and cloud sign-in alerts open **Settings → Recordings**.
- **Sensor notifications.** Which sensors notify you on their own, see [Sensor notifications](#sensor-notifications).
- **Devices.** The phones, browsers and other targets your alerts go to. Rename one, pause it with its switch, or remove it to unregister it for good. Admins also see the devices of the other accounts and the targets of the whole installation, such as the notify targets of Home Assistant. Those follow the admins' settings.

Alerts arrive in the [instance language](/admin/system#instance-language), the same for every account.

## Live view on the desktop

In the desktop app, the **Live view on events** card in **Settings → Notifications** opens a camera live in a small window in a screen corner when an alert for it arrives. The window shows over other apps, full-screen apps included, and does not take the focus. It does not open while the app's window is in front, and it closes once the camera has seen nothing for a few seconds.[^popup]

- **Position**, **Size** and **Display.** The corner, the window size, and whether the windows go on the main display or on the one the app window is on.
- **Windows.** How many cameras show side by side. Further cameras stack in the last window, their pictures sit in its lower corner, and a click on one switches to it. Closing a window brings up the next camera from the stack.
- **Sound.** Off by default. **Doorbell only** or **Every event** starts the window with sound, the speaker button in the window switches it.
- **Cameras.** Which cameras may open a window. Empty means all of them.
- **Show preview** opens the windows with your cameras, so you see where they go.

A window stays open while the mouse is over it, the pin keeps it open for good, a double-click opens the camera in the app. With several windows or a stack, **Close all** closes everything at once. The camera name fades after a few seconds and comes back on hover. The tray icon pauses the windows for one or eight hours. While the app runs, the computer also shows up in the **Play on another screen** list of the player on your other devices, and a camera sent there opens in such a window until you close it. Sending takes an admin account.

## What each camera alerts you about

Each camera has its own notification settings, in the camera's [settings](/cameras/settings) under **Notifications**:[^nvr]

- **Send notifications.** The camera's own switch. Off means this camera never pushes, while its events still land on the timeline and in the app. On by default.
- **Which objects alert you.** Set by the camera's [alert zones](/cameras/zones-and-masks#alert-zones), not here. Without an alert zone the camera alerts on everything it detects. Draw one to narrow it down by type and by area.
- **Cameras without object detection.** They push **Motion Detected** with a picture instead, once per event. Their [motion zones](/cameras/zones-and-masks#motion-zones) decide where motion counts, and the cooldown applies.
- **Which faces and plates alert you.** Also set by the [alert zones](/cameras/zones-and-masks#who-exactly-and-which-plate). A zone can name the people it pushes for, with entries for unknown faces and for anyone enrolled, and the same for plates. Nothing selected notifies for everyone.
- **Notify for sounds.** Which sounds, such as alarms or glass breaking.
- **Notify for sensors.** Which sensor triggers push, such as a doorbell, a contact, a lock or a smoke sensor. Devices such as switches, lights or fans push when they turn on, see [the cascade](/detection/motion#the-cascade) for when each sensor counts.
- **Notification speed.** How long to wait for a good picture. **Immediate** sends right away, with a picture only if one is ready. **Balanced** (the default) waits up to 2 seconds, **Best** up to 4. With **Balanced** or **Best**, a camera that detects objects itself and has an object or alert zone waits up to 5 seconds for [object assist](/cameras/zones-and-masks) to find the object. A recognized face always sends immediately, and the picture is updated quietly afterwards. With **Moment Pushes** a detection push goes out once when the moment ends, so this setting does not apply to it.
- **Cooldown (seconds).** A quiet period after an alert. 30 seconds by default, up to 600. Doorbell and alarms bypass it.
- **Video in push.** Attach a short clip of the moment to the push. On iPhone it plays right in the notification, on Android the expanded notification animates the clip frame by frame,[^androidframes] and the in-app alert opens with a player. Uses the lowest recorded quality. Off by default.
- **Sensors in the opened push.** What you can switch in [the opened push on the iPhone](#the-opened-push-on-the-iphone). **Automatic** takes the sensors of the camera and its room, **Own selection** up to six from any room, in the order you drag them into. An empty selection shows none. Applies to every account and phone.

## Pushes with an AI description

With [AI descriptions](/detection/genai-descriptions) on, the alert carries what the AI saw instead of the bare "person detected".[^ai] This is **Moment Pushes** in the camera's settings, and the alert waits for the description. Doorbell rings and alarms still arrive immediately, and when the model does not answer in time the plain detection push goes out instead.

**Push Timing** decides how often a busy event reaches you:

- **Per Moment.** Each moment pushes as its description is ready. This is the default.
- **Per Event.** The descriptions collect and one push goes out after the scene has been quiet for a while. Tapping it opens the beginning of the event.

In this mode each push goes out once and stays as it is. Without **Moment Pushes**, an alert that is already on your lock screen is updated quietly when something better arrives, a recognized name or a sharper picture, without buzzing again.

## Sensor notifications

Alarm sensors, locks and doorbells notify you without a camera. The **Sensor notifications** card in your [notification settings](#your-notification-settings) lists every sensor that can, each with its own switch.

- **On from the start.** Smoke, carbon monoxide, gas, heat and water sensors, alarm systems, locks and doorbells. Everything else, such as contacts, motion sensors or garage doors, stays off until you switch it on.
- **What notifies.** An alarm sensor that goes off, a triggered alarm system and a doorbell ring, as [critical alerts](#critical-alerts). A lock when it locks, unlocks or jams. A sensor's first report after it was added does not notify, and the same state notifies at most once a minute, alarms every time.
- **Through a camera.** A sensor that triggers a camera whose **Notify for sensors** includes its type notifies through that camera, with a picture (see [What each camera alerts you about](#what-each-camera-alerts-you-about)). Its row names the camera and has no switch. A camera's own motion detection is not listed, it alerts through the camera.
- **Conditions.** For "only at night" or "only when nobody is home", use an [automation](/automations/). **Create automation** in the sensor's settings on the [Sensors page](/sensors/setup#the-sensors-page) starts one with the sensor filled in.

The alert carries the sensor's name and room, and tapping it opens the sensor's history.

## Critical alerts

**Critical alerts**, like a doorbell ring or an alarm, are delivered immediately and ignore both the cooldown and quiet hours.

[^license]: Push notifications to the mobile apps require an active camera.ui subscription, except for [a few important alerts](#push-without-a-subscription).
[^device]: The **This device** row and the **Push on this device** and **Live view on events** cards are the exception. They only affect the phone, computer or browser you are on.
[^popup]: Only while the app runs. On Windows and Linux, closing the window quits the app unless [Close to tray](/install/desktop#the-tray-icon) is on.
[^admin]: Only admins see the system notifications section.
[^remote]: camera.ui checks its connection to the camera.ui Cloud and its own Cloudflare tunnel. A custom domain behind your own proxy is not checked.
[^nvr]: Sending the push is the NVR plugin's job, so a camera without one saves the settings and starts using them once a plugin is installed.
[^ai]: AI descriptions come from the NVR plugin. Turn them on in its settings.
[^androidframes]: Android notifications cannot play video, so the current app pulls frames from the clip and cycles them. Tapping still opens the recording.
