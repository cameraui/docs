---
title: Privatsphäre-Modus
---

# Privatsphäre-Modus

Der Privatsphäre-Modus nimmt eine Kamera aus dem Blick, ohne sie abzuschalten. Solange er an ist, bekommt niemand ihr Livebild, auch Admins nicht, und jeder Snapshot von ihr ist ein Privatsphäre-Bild. Aufnahme und Erkennung laufen weiter, außer du pausierst sie mit.

Nur Admins schalten ihn. [Automationen](/de/automations/), [MQTT](/de/admin/mqtt), die [Home-Assistant-Integration](/de/home-assistant/integration) und die [Apple-TV-App](/de/install/tv) schalten ihn ebenfalls, „Privatsphäre, solange jemand zu Hause ist“ ist also ein Geofence-Trigger mit einer Kamera-Steuerung.

## Einschalten

Im Abschnitt **Allgemein** der [Kamera-Einstellungen](/de/cameras/settings):

- **Privatsphäre-Modus.** Schaltet ihn für diese Kamera ein.
- **Privatsphäre-Modus pausiert Aufnahme.** Solange der Privatsphäre-Modus an ist, wird nichts aufgenommen oder erkannt. Die Kamera behält ihren Slot. **Aufnahme pausieren** unter Aufnahme ist davon getrennt: Es hält nur die Aufnahme an, mit oder ohne Privatsphäre-Modus.
- **Endet.** Nach 1 h, nach 8 h oder ohne Ende. Am Ende geht der Privatsphäre-Modus von selbst aus.

Ein Admin beendet ihn auch im Player, mit **Privatsphäre-Modus beenden**. In einer Automation hat die Kamera-Steuerung **Privatsphäre-Modus** und **Privatsphäre-Modus pausiert Aufnahme**.

## Solange er an ist

- **Live-Ansicht.** Player, [Freigaben](/de/cameras/shares), Cast und die Apps zeigen das Privatsphäre-Bild statt des Streams. Ein Stream, der beim Einschalten offen ist, endet.
- **Snapshots.** Karten, die API, MQTT, Home Assistant und [HomeKit](/de/plugins/homekit#gut-zu-wissen) bekommen das Privatsphäre-Bild.
- **Andere Apps.** Apps, die die Kamera über ihren RTSP-Restream, den [ONVIF](/de/cameras/onvif-export)- oder den [RTMP](/de/admin/streaming#rtmp)-Export lesen, etwa ein anderer NVR, behalten ihren Stream. Der Privatsphäre-Modus gilt für camera.ui, seine Apps und seine Plugins. Entferne die Kamera in der anderen App, wenn sie sie nicht sehen soll.
- **Benachrichtigungen.** Admins bekommen sie weiter, ohne Bild. Andere Benutzer hören nur noch von der Klingel und anderen Sensoren wie Rauch, nicht von Erkennungen.
- **Aufnahmen und Ereignisse.** Was die Kamera im Privatsphäre-Modus aufgenommen hat, sehen nur Admins. Andere Benutzer sehen aus dieser Zeit nichts in Zeitleiste, Ereignissen, Episoden, Suche und Exporten, und auch der Assistent lässt sie für sie weg. Das bleibt, wenn der Privatsphäre-Modus endet.
- **Erkennungssensoren.** Solange der Privatsphäre-Modus an ist, sehen andere Benutzer nicht, was die Bewegungs-, Objekt-, Gesichts-, Kennzeichen- und Audiosensoren der Kamera melden. Ihr Verlauf aus dieser Zeit bleibt für sie auch danach verborgen.

## Privatsphäre-Modus oder deaktiviert

Eine [deaktivierte](/de/cameras/settings#einstellungen) Kamera hört auf zu streamen, zu erkennen und aufzunehmen und startet von vorn, wenn du sie wieder aktivierst. Der Privatsphäre-Modus blendet die Kamera nur aus. Schaltest du ihn aus, ist das Livebild sofort zurück.

## Nächste Schritte

- **[Kamera-Einstellungen](/de/cameras/settings)** — alles andere pro Kamera.
- **[Automationen](/de/automations/)** — den Privatsphäre-Modus nach Zeit, Anwesenheit oder Sensor schalten.
