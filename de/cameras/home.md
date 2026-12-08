---
title: Startseite
---

# Startseite

Mit der Startseite öffnet camera.ui. Die Leiste oben enthält ihre Seiten: **Kameras**, **Zuhause** und eine Seite pro Raum. Was darauf kommt und wie, steht unter [Startseite anpassen](/de/cameras/home-customize).

<Shot src="/img/cameras/home-cameras.png" alt="Die Seite Kameras der Startseite mit Ereignisleiste und Kamerakarten" />

## Seiten

- **Kameras.** Jede Kamera als Karte, darüber die neuesten Ereignisse. Eine neue Kamera kommt von selbst ans Ende. Ohne Kameras bringt **Jetzt starten** Admins dazu, [eine hinzuzufügen](/de/cameras/add-camera).
- **Zuhause.** Deine eigene Seite. Sie ist anfangs leer, und du legst darauf, was du willst, aus jedem Raum.
- **Räume.** Die Seite eines Raums füllt sich selbst mit seinen Kameras und Sensoren, und neue erscheinen von selbst, solange **Neue Geräte zeigen** an ist. Ein Sensor ohne Raum erscheint auf keiner Seite von selbst, die [Kategorien](/de/cameras/home-customize#kategorien) erreichen ihn trotzdem.

**Startseite öffnet mit** unter **Einstellungen → Erscheinungsbild** legt die erste Seite pro Gerät fest, so kann ein Tablet in der Küche mit der Küche öffnen. Admins legen mit dem Plus neben den Seiten einen Raum an. Beim Bearbeiten blendet das Auge an einem Raum ihn aus, und Ziehen ändert die Reihenfolge. Am Handy geht das über **Räume anordnen** im Raum-Menü.

## Kamerakarten

Ein Tipp auf das Bild öffnet die Kamera. Play startet den Livestream auf der Karte, die dann Lautsprecher, Sprechen und Vollbild dazunimmt. Eine deaktivierte Kamera oder eine im [Privatsphäre-Modus](/de/cameras/privacy-mode) zeigt das statt ihres Bildes.

Für Admins öffnen die drei Punkte oder am Computer ein Rechtsklick die Aktionen der Kamera: Einstellungen, Protokoll, Erkennung pausieren, Privatsphäre-Modus, Aufnahme pausieren (mit NVR-Plugin und eingeschalteter Aufnahme) und die Kamera deaktivieren. Pausen von hier haben kein Ende, die [Aktions-Widgets](/de/cameras/home-customize#widgets) bieten Dauern an.

Eine Karte kann mehrere Kameras zeigen, ausgewählt beim Bearbeiten unter **Kamera-Optionen**. Wische oder ziehe zur Seite, um zu wechseln. **Kameras wechseln** wechselt nach Zeit, **Zu einer Kamera springen** holt die mit Bewegung oder einer Erkennung nach vorn.

### Ereignisse

Die Leiste über den Kamerakarten zeigt die neuesten Momente, seitlich scrollbar. Ein Besuch mit mehreren Phasen zeigt eine Karte pro Moment, wie die Timeline, und ein Klick auf eine Karte öffnet sie an diesem Moment. Karten mit einem erkannten Gesicht oder einem gelesenen Kennzeichen bekommen Pfeile, um durch die Bilder zu blättern, und wenn du den Finger auf einer Karte ruhen lässt (oder am Computer darüberfährst), läuft eine kurze Vorschau. [Episoden](/de/detection/episodes) erscheinen als Mosaik-Karte, die zeigt, wie viele Kameras beteiligt waren.

Ihr Filter sitzt beim Bearbeiten der Seite Kameras im Tab **Seite** und auf jedem **Ereignisse**-Widget. Er legt fest, welche Kameras welche Ereignisse zeigen, jede Art mit eigener Kameraliste. Person, Fahrzeug, Tier, Gesicht, Kennzeichen, Sensor und Alarmgeräusch erscheinen auf jeder Kamera, bis du eine herausnimmst. **Anderes Geräusch** erscheint auf keiner Kamera, bis du welche auswählst. **Bewegung** erscheint auf Kameras ohne Objekterkennung, auf den anderen, sobald du sie auswählst. Ein Ereignis verschwindet erst, wenn alles darin ausgeblendet ist. Siehe [Was die Ansichten zeigen](/de/detection/events-and-detections#was-die-ansichten-zeigen). Ausgeblendete Ereignisse werden weiter erkannt, aufgezeichnet und unter [Aufnahmen](/de/recording/browsing) gefunden.

## Snapshots und wie sie sich aktualisieren

Das Kartenbild ist ein gespeichertes Standbild, das die ganze App wiederverwendet. Von welcher Quelle es kommt, legst du mit [Für Snapshot verwenden](/de/cameras/add-camera#quellen-optionen) fest. Wann eine Kamera ein neues macht, legst du unter **Neues Bild** im Abschnitt **Snapshot** der [Kamera-Einstellungen](/de/cameras/settings) fest:

- **Regelmäßig.** Ein Timer macht alle 10 Sekunden bis 1 Stunde ein Bild (Standard 60 Sekunden). Das Ansehen der Kamera weckt sie nie.
- **Beim Ansehen.** Ein neues Bild nur, wenn jemand die Kamera ansieht und das gespeicherte älter ist als das eingestellte Alter.
- **Nur auf Anfrage.** Die Kamera bleibt in Ruhe, bis eine Automation oder die API fragt. Gemacht für Akkukameras.

Ein Bild, das eine Automation geholt hat, erscheint in jedem Modus sofort auf den Karten. Deaktivierte Kameras werden nie nach einem neuen Bild gefragt.

Ist eine Kamera offline oder antwortet langsam, behält die Karte das letzte Bild, statt leer zu werden.

## Das Snapshot-Alter

Das Abzeichen oben rechts auf einer Karte zeigt, wie alt ihr Bild ist, und zählt sekündlich hoch.

Es steht `now` in der ersten Sekunde, danach Sekunden (`14s`), Minuten (`3min`), Stunden (`2h`), Tage (`5d`), Monate (`2m`) und Jahre (`1y`).

Der Wert springt bei jedem neuen Bild zurück, ein kleiner Spinner neben dem Alter zeigt die Aktualisierung. Solange eine Karte offen ist, bleibt er bei **Regelmäßig** etwa im Bereich des Intervalls und bei **Beim Ansehen** im Bereich des eingestellten Alters. Klettert er deutlich darüber, liefert die Kamera nicht, meist weil sie nicht erreichbar ist. Bei **Nur auf Anfrage** ist ein hoher Wert bis zum nächsten Bild normal.[^badge]

## Nächste Schritte

- **[Startseite anpassen](/de/cameras/home-customize)** — Widgets, Profile und Kioskmodus.
- **[Live-Ansicht](/de/cameras/live-view)** — eine Kamera ansehen, mit den Player-Bedienelementen.
- **[Camview](/de/cameras/camview)** — mehrere Kameras gleichzeitig in einem Raster.
- **[Kamera-Einstellungen](/de/cameras/settings)** — Quellen, Raum, Erkennung und alles pro Kamera.

[^badge]: Das Abzeichen gibt es nur auf den Karten der Startseite, nicht im Player und nicht in Camview.
