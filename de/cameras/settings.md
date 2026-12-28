---
title: Kamera-Einstellungen
---

# Kamera-Einstellungen

Admins öffnen den Einstellungs-Drawer einer Kamera mit der **Einstellungen**-Schaltfläche (Zahnrad) an der Kamera.

<Shot src="/img/cameras/settings-drawer.png" alt="Kamera-Einstellungs-Drawer" />

## Übersicht

Oben das letzte Standbild der Kamera, der Play-Knopf in seiner Ecke schaltet auf das Livebild um. Darunter Status und Geräteinfo der Kamera, **Kamera öffnen** für ihre Seite, und eine [Karte](/de/sensors/controls#karten) für jeden ihrer Sensoren und jedes Zubehör, die Erkennung zuerst. Unter Erkennung markiert ein Tag **Quelle** den Sensor, der die Ereignisse der Kamera auslöst. Read-only-Sensoren (Kontakt, Temperatur, Bewegung usw.) zeigen ihren aktuellen Status, und die steuerbaren bedienst du direkt hier, etwa ein Licht einschalten, eine Tür verriegeln oder eine Alarmanlage scharf schalten.

## Quellen

Hier verwaltest du die Stream-[Quellen](/de/cameras/add-camera#quellen-und-rollen) der Kamera wie beim [Kamera hinzufügen](/de/cameras/add-camera): Name jeder Quelle, Rolle (Hohe, Mittlere, Niedrige Auflösung oder Snapshot), Stream-URLs und Optionen wie Hot-Modus, Vorladen und die Audiospur. Jede Quelle zeigt außerdem ihren Live-Status und die Codecs, die die Kamera selbst sendet, mit Profil, Level und Abtastrate, soweit die Kamera sie meldet, und die Video-Bitrate, gemessen solange die Quelle läuft, etwa „H.265 · Main · 5 @ 1.4 Mbit/s" oder „AAC · 16 kHz".

## Einstellungen

Das Haupt-Konfigurationsformular, gegliedert in Bereiche:

- **Allgemein.** Name, Raum, Kameratyp, ob die Kamera deaktiviert ist, und der [Privatsphäre-Modus](/de/cameras/privacy-mode) (hier entfernst du auch eine Kamera). Der Raum bringt die Kamera auf die Seite dieses Raums auf der [Startseite](/de/cameras/home#seiten) und ist der Raum, in dem die Kamera im [Grundriss](/de/cameras/floor-plan) steht. Wähle einen deiner Räume oder leg hier einen an. Der Löschen-Knopf daneben entfernt den gewählten Raum: seine Kameras wechseln nach **Standard**, und der Raum verschwindet aus dem Grundriss. Wechselt eine Kamera in einen anderen Raum, fällt sie aus dem Grundriss, bis du sie dort in den neuen Raum ziehst.
- **Branding.** Hersteller, Modell und weitere Gerätedetails.
- **Interface.** Alles dazu, wie diese Kamera angezeigt und abgespielt wird: [Streaming-Modus und -Quelle](/de/cameras/live-view#streaming-modi), die [Wiedergabe-Quelle](/de/recording/timeline-playback#wiedergabequalität) für Aufnahmen, der [Aktivitätsmodus](/de/cameras/live-view#aktivitätsmodus-immer-an-und-standby) und das Anzeige-Seitenverhältnis. Fürs Verhältnis wähle einen Preset (16:9, 4:3, 1:1 und mehr) oder gib ein eigenes `Breite:Höhe` wie `21:9` ein. **Playerformat** gibt dem Player auf der Kameraseite und in den Ereignis- und Episoden-Fenstern eine eigene Form, 16:9 oder 4:3, und füllt den Rest mit schwarzen Balken. Das hilft bei sehr breiten Kameras: Der Player wird höher, und beim Zoomen ist mehr Platz.
- **Streaming.** Wie andere Apps diese Kamera erreichen: die RTSP-URL jedes Streams, ein [eigenes ONVIF-Gerät](/de/cameras/onvif-export#ein-gerät-pro-kamera) mit seinem Port und ob ihre Streams auf dem [RTMP-Server](/de/admin/streaming#rtmp) sind.
- **Erkennung.** Feinabstimmung pro Kamera für Bewegungs-, Objekt-, Audio-, Gesichts-, Kennzeichen- und Sensor-Erkennung: Empfindlichkeit, Konfidenz, Timeouts, Trigger, die Geräusche, die zählen, und Umgang mit stehenden Objekten, plus ein Snooze-Schalter. Jeder Abschnitt hat neben seiner Überschrift einen Button, der ihn auf die Standardwerte zurücksetzt. Die Konfidenzwerte, die die KI-Backends nutzen, kommen von hier, eine Änderung greift also sofort. Welche Objekttypen die Kamera meldet, legst du unter **Zonen** fest. Siehe [Erkennung & KI](/de/detection/).
- **Aufnahme.** Ob und wie diese Kamera aufgezeichnet wird: Modus, Vorpuffer und welche Streams auf die Disk gehen. **Aufnahme pausieren** hält sie vorerst an, die Kamera behält ihren Slot. Die Aufnahme übernimmt ein installiertes NVR-Plugin. Siehe [Aufnahmen](/de/recording/).
- **Benachrichtigungen.** Was diese Kamera aufs Handy schickt: der eigene An/Aus-Schalter der Kamera, Video in der Benachrichtigung, die Sensoren im geöffneten Push, welche Geräusche und Sensoren melden, die Sperrzeit und die Geschwindigkeit. Welche Erkennungen dich benachrichtigen, legst du unter **Zonen** an den Alarmzonen fest. Siehe [Benachrichtigungen](/de/notifications/).
- **Autotrack.** Eine PTZ-Kamera erkannten Objekten automatisch folgen lassen. Siehe [PTZ & Autotrack](/de/sensors/ptz).
- **Snapshot.** Wann die Kamera ein neues Standbild macht: regelmäßig, beim Ansehen oder nur auf Anfrage. Siehe [Snapshots und wie sie sich aktualisieren](/de/cameras/home#snapshots-und-wie-sie-sich-aktualisieren).
- **Zonen.** Bewegungs-, Objekt-, Alarm- und Privatzonen sowie Überquerungslinien zeichnen. Siehe [Zonen & Privatsphäre](/de/cameras/zones-and-masks).
- **Frame Worker.** Legt Decoder-Hardware (CUDA, VAAPI, Quick Sync und mehr) und Gerät für diese Kamera fest. Auto wählt die beste verfügbare. Eine zweite Decoder-Auswahl gilt, während die Kamera auf einem zugewiesenen [Worker](/de/admin/workers) dekodiert, so können Host und Worker verschiedene GPUs nutzen; bei Wie Server verwendet der Worker die erste Auswahl. Ist ein Worker zugewiesen, zeigt die Zeile **Decoder**, wo die Kamera gerade dekodiert. **Hauptstream ohne GPU** erzwingt die Erkennung auf dem hochauflösenden Stream auf Systemen ohne GPU, wo sie echte Rechenleistung kostet; mit einem Hardware-Decoder wird der hochauflösende Stream ohnehin analysiert, sobald etwas erkannt wird, lass ihn also aus.

## Plugins

Aktiviere Plugins für diese Kamera, wähle die [Sensoren und das Zubehör](/de/sensors/), die sie nutzt, und pass die Einstellungen an, die ein Plugin pro Kamera anbietet. Die vollständige Anleitung findest du unter [Sensoren einrichten](/de/sensors/setup).
