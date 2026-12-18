---
title: Customizing Home
---

# Customizing Home

Each page of [Home](/cameras/home) is yours to arrange. Pages belong to your account, so every user has their own.

## Widgets

Everything on Home and the room pages is a widget. The widget list groups them:

- **Overview.** **Notices** (alarms, open doors and windows, unlocked locks, low batteries, unreachable devices), **Events** and a **Clock**.
- **Cameras.** A camera card.
- **Actions.** **Pause detection**, **Pause recording**, **Mute notifications** and **Privacy mode** for all cameras or those of the room, and one card with all of them. Each offers its durations, and pausing recording takes a press and hold. Users without admin rights get only **Mute notifications**.
- **Floor plan.** One card per [floor plan](/cameras/floor-plan) level with its rooms, lights and activity. Only on Home.
- **Groups.** The devices of a room, a door sensor with its contact and temperature say. To make a group of your own, hold a sensor over another until it is marked, then let go.
- **Scenes** and **Devices.** Single sensors as [cards](/sensors/controls#cards). Users without admin rights see them without controls.

On Home, notices, events and actions ask which room they cover. On a room page they cover that room.

The name on an action or group card opens its details. On a computer a right-click opens a menu with **Details**, on an action card also with resuming while something is paused.

## Categories

**Show categories** in the **Page** tab adds the bar with lights, climate, security, locks, doors and windows, media and cameras. In a room it holds only that room's things, on Home and Cameras everything. On the Cameras page it is off until you switch it on.

## Editing a page

The pencil at the bottom right (**Edit page**) unlocks the page. Holding a widget for a moment does the same and picks it up right away, except on controls you hold or drag, like a lock or a dimmer. Holding a category in the bar unlocks the page too. Drag a widget to move it and its corner handle to resize it, each widget keeps to the sizes it supports. Drag it onto another widget to take its place. In a row the widgets in between move over, like in a list, from another row the other one moves down. Over a widget it can be grouped with, it only takes the place once you are past its middle. The plus opens **Widgets**: drag one into place or click it to add it at the end, on a phone hold it, then drag. The minus removes a widget, **Arrange** closes the gaps. **Done** in the bar at the bottom saves, the cross on its left (**Discard**) drops your changes. On the Cameras page you only reorder and remove cards, a removed camera comes back from the widget list.

The **Page** tab also has **Clear page**, which removes everything while things added later still come, and **Reset page**, which brings back what the page fills by itself.

A page keeps its arrangement for the window size you made it in. In a much narrower or wider window, a phone or an ultrawide monitor say, the widgets fill the space in reading order. A device that needs its own arrangement gets a [profile](#profiles).

<Shot src="/img/cameras/home-edit.png" alt="A room page in edit mode with the widget list open" />

## Profiles

A profile is a full set of pages. **Default** applies when no other profile fits. A new profile starts empty or as a copy, and **Show automatically** gives it a rule: portrait or landscape, a width or a height range. **Use this window** fills in the size of the current window. The profile button, on a phone at the bottom right, picks **Automatic**, which follows the rules, or keeps one profile on this device.

## Kiosk mode

The fullscreen button turns on **Kiosk mode**, on a phone it sits at the bottom right: Home without the app's menus and bars and without editing, for a tablet on the wall. The device keeps it until you end it with the button at the bottom right. Opening `https://<server>/home?kiosk=1` turns it on, `?kiosk=0` turns it off. In the iOS and Android app the status bar hides too.

## Next steps

- **[Home](/cameras/home)** — the pages, camera cards and events.
- **[Controls & states](/sensors/controls#cards)** — what the sensor cards do.
- **[Floor plan](/cameras/floor-plan)** — draw the rooms the floor plan widget shows.
