---
title: Building automations
---

# Building automations

Automations connect what happens at your cameras to actions: drag **nodes** onto a canvas and wire them into a flow. Automations are an admin feature.

<Shot src="/img/automations/editor-canvas.png" alt="Automation editor canvas" />

## How a flow works

A flow runs from left to right: a **trigger** starts it, optional **conditions** decide whether it continues, and **actions** do something. **Utilities** help pass data between steps.

A new flow (**+** on the **Automations** page) starts empty and disabled. A saved one opens for viewing: the pencil starts editing, **Save** keeps the changes and the cross drops them. **Enabled**, **Run** and **Export blueprint** work without editing.

**Duplicate** in a node's settings copies it. On a computer, Ctrl+C (⌘C on a Mac) copies the selected nodes with their connections, Ctrl+X cuts them, and Ctrl+V pastes them at the pointer, into another automation too. Hold Shift and drag to select several. Undo, redo and **Clear** sit at the top right of the canvas, Ctrl+Z (⌘Z) undoes as well.

With the [assistant](/assistant/) set up, **Describe it** (the sparkles button while editing) builds the steps from a sentence such as "when the garage door is open for 10 minutes after sunset, send me a push". The steps replace what is on the canvas, Undo brings the old ones back, and nothing is saved until you save.

## Triggers

A flow can have more than one trigger.

- **Detection event.** Something detected at a camera: motion, a person, vehicle, or animal, an audio event like a doorbell or glass breaking, a recognized face, a license plate, or the result of a classifier plugin. Pick one or more cameras, or leave **Cameras** empty for all of them, cameras you add later included. Under **Detect** one of the picked kinds is enough, and a face, plate, audio or classifier filter narrows its kind. Face, License plate, Audio and Classifier only show up when one of the cameras has that detection. **As soon as detected** fires once per event, **When the event is over** once at its end, and **More phases** shows the single phases.
- **Sensor change.** A sensor's state changes, like a contact sensor opening, a button press or an access attempt. This also covers your cameras' detection sensors: motion, objects, faces, license plates, and classifiers. Face, plate, and classifier sensors carry what was recognized, so a flow can react to a specific person, car, plate, or result, for example a bird classifier that reports the species.[^detvssensor] **Only for a certain value** fires on one value only. **For at least** waits until the value has held that long, a door open for ten minutes for example, and a change in between starts the wait again. **At most every** thins out values that change many times a second, such as a position.
- **Schedule.** A recurring time, set with a cron expression.
- **Sunrise & sunset.** Dawn, sunrise, sunset or dusk, with an **Offset** in minutes, negative for before. The times come from the [location of the installation](/admin/system#location).
- **System event.** Something in camera.ui itself, such as a camera connecting or disconnecting, a plugin starting or stopping, or a plugin sending a notification. The last one turns every plugin push into a trigger, a text alert of the NVR plugin for example: its title and data fields become [variables](/automations/variables#system-event), so an **If / else** condition can pick the one you mean.
- **Webhook.** An external service calls a URL to start the flow.
- **MQTT message.** A message arrives on an MQTT topic. Set the topic (`+` and `#` wildcards work) and choose how to match: any message, an exact payload, or a value at a JSON path like `params.switch:0.output`. Needs the MQTT connection set up in Settings.
- **Geofence.** A user enters or leaves a location you define.
- **Manual.** Started with the **Run** button, for testing.

[Virtual sensors](/sensors/virtual) are set with a **Control sensor** action and trigger through **Sensor change**.

## Conditions

- **If / else.** Branch on a comparison.
- **Switch.** Branch on several possible values.
- **Sensor state.** Check one or more sensors, combined with AND or OR. Each value can be a fixed value or a variable from an earlier step. For a detection sensor you can check a specific value, like a recognized name, a plate, or a classifier label. When a sensor holds several values at once, the check passes if any one matches, and matching ignores upper and lower case.
- **Time.** Only continue within a time-of-day range and on chosen days. Start and end can also be a sun time with an offset, "from sunset to 23:00" for example.
- **Wait for.** Pause the flow until a sensor reaches a value or a new detection comes, at most 24 hours. The green output continues when it happened, the red one when the time ran out. A detection only counts when it is not the one that started the flow.
- **At most every.** Let the flow through once per period, every further run in that period takes the red output. **Separate per** with a variable such as <span v-pre>`{{event.cameraId}}`</span> gives each camera its own period.

## Actions

- **Send notification.** Push an alert with a title, message, and severity.
- **Notifications on/off.** Mute or unmute push. Under **Applies to** pick **Everyone**, **One camera**, or **One user**. Muting one camera leaves the others notifying. Muted alerts still land in the in-app bell and the events still show up on the timeline. Critical alerts always come through.
- **Capture snapshot.** Take a fresh image from a camera. **Camera of the event** takes it from the camera that fired the detection event.
- **Control sensor.** Set an accessory, such as turning on a light, locking a door or showing a message on a display. Values can be fixed or taken from a variable. Fixed values offer only what the device accepts, an alarm system only its own modes. A value with several parts, a light's color or a camera's PTZ position, gets one field per part. If the device turns the value down or doesn't answer, the step fails and the steps after it don't run.
- **Camera control.** Change one or more of a camera's settings in one step: snooze detections, disable the camera, [privacy mode](/cameras/privacy-mode), recording (on/off, mode, pre-buffer, and which streams it records), detection thresholds and timeouts, the sounds that count, PTZ autotrack (on/off, which object types it tracks, return to home, minimum confidence), and snapshot refresh.
- **Record.** Make a camera record chosen qualities for some minutes, optionally locked past the retention. See [Recording on request](/recording/#recording-on-request).
- **HTTP request.** Call an external service.
- **MQTT publish.** Send a message to an MQTT topic. Set the topic and the payload, and turn on **Retain** if the broker should keep the message for anyone subscribing later. Wildcards aren't allowed in the topic. Needs the MQTT connection set up in Settings.
- **Plugin call.** Run a detection or analysis plugin on an image.
- **Ask the assistant.** Hand the situation to the [assistant](/assistant/) and use its answer: pick the user it answers for, write the question with the flow's variables, optionally pass a picture, and deliver it as push, as a conversation, or only as a variable for the next steps.
- **Automation.** Run another automation, or turn it on or off. A run starts at the other automation's **Manual** trigger. **Input** hands it values, and with **Wait until done** its **Output** comes back as <span v-pre>`{{automation.output.<label>}}`</span>. Automations that call each other in a loop, or more than five levels deep, stop with an error.
- **Set variable** and **delay.** Hold a value, or wait before the next step.

## Utilities

- **Image input.** Load an image for an action to use: from a URL you enter in the field, from picture data in a variable, or from an upload. A URL that only arrives in a variable is not loaded.
- **Output.** Collect results to view after the flow runs.

## Passing values between steps

Steps hand values on through **variables**. A node that produces something offers **Add output variable** in its settings: name it, and every step wired after it can use the value. **Variables** on a step lists what is available; if it is empty, the source node isn't connected yet.

Write a variable as <span v-pre>`{{name}}`</span> in any text field. Fields that only take one value, like a sensor value or a condition, let you pick the variable from a list instead of typing it. What each trigger and action provides, and which values it can take, is listed under [Variables](/automations/variables).

**Set variable** stores a value, **Keep** decides for how long. **For this run** is gone when the run ends. **Between runs** keeps it for this automation as <span v-pre>`{{state.name}}`</span>, **For all automations** shares it as <span v-pre>`{{global.name}}`</span>. Kept values survive a restart, **Forget after** drops them after a while, and **Add** with the value `1` counts. **Stored values** on the Automations page lists the kept values and forgets single ones. **Alias** on a node prefixes its output variables, so `result` from two different plugins becomes `cam1.result` and `cam2.result` instead of clashing.

A misspelled name is caught on save, with **Unknown variable** naming the one it could not resolve.

## Options and running

While editing, the toolbar holds the name, **Enabled**, and three behaviors:

- **Ignore repeated events**, so a burst of triggers runs the flow once.
- **Wait for completion**, so a trigger that arrives while a run is still going is dropped.
- **Restart on new trigger**, so such a trigger stops the run and starts it from the top. A flow that turns a light on and off after a **Delay** keeps it on while triggers keep coming.

**History** (the clock at the top, or a right-click or long press on an automation on the **Automations** page) lists the last runs with every step, a run that is still waiting shows as **Running**. **Show in editor** marks the run on the canvas: the steps that ran get a colored frame, green for done and red for an error, and the others fade. After **Run** the editor shows that run right away, the next edit hides it.

camera.ui disables an automation automatically if it points at a camera, sensor or automation you've removed, with a notice to fix it. The list shows each automation's last run and lets you enable, disable or delete several at once.

To share automations, see [Blueprints & store](/automations/blueprints).

[^detvssensor]: A Detection event fires on each raw event as it happens. A Sensor change reacts to the sensor's own state, which keeps the recognized names, plates, or labels for as long as the subject stays in view.
