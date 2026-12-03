---
title: Camview
---

# Camview

Camview zeigt mehrere Kameras gleichzeitig in einem Raster.

<Shot src="/img/cameras/camview-grid.png" alt="Camview Multi-Kamera-Raster" />

## Ein Layout erstellen

1. Öffne **Camview** und wähle das Plus (**Neue Ansicht**).
2. Gib der Ansicht einen Namen und wähle eine Rastergröße, von einer einzelnen Kamera bis zu 64 in einem 8x8-Raster.
3. Wähle **Weiter** und fülle die Felder: Zieh Kameras aus der Liste rechts hinein, oder tippe auf einem schmalen Bildschirm auf das Plus in einem Feld.

Beim Anlegen oder Bearbeiten einer Ansicht füllt **Alle Kameras hinzufügen** unter der Liste die leeren Felder mit allen Kameras, die noch nicht in der Ansicht sind. Gibt es nichts mehr hinzuzufügen, heißt derselbe Knopf **Alle Kameras entfernen** und leert die Ansicht. Auf einem schmalen Bildschirm schwebt er unten rechts. Um eine platzierte Kamera zu verschieben, zieh sie auf ein anderes Feld, auf dem Handy nachdem du sie kurz gehalten hast: Auf ein leeres Feld zieht sie um, auf eine andere Kamera tauschen die beiden den Platz. Das Minus oben links nimmt die Kamera aus der Ansicht.

## Jede Kachel einstellen

Beim Bearbeiten einer Ansicht stellt der Optionen-Knopf oben rechts an einer Kamera zwei Dinge für ihre Kachel ein:

- **Aktivitätsmodus.** Wie die Ansicht, oder ein eigener [Aktivitätsmodus](/de/cameras/live-view#aktivitätsmodus-immer-an-und-standby), der Vorrang vor dem in der Leiste hat.
- **Bild.** **Live**, oder ein Snapshot alle 2 Sekunden bis einmal pro Minute. Eine Snapshot-Kachel zeigt ein Standbild, das sich in diesem Takt erneuert, ihre Zeit steht neben dem Optionen-Knopf. Ein Klick zeigt die Kamera live, mit dem Modus **Aktivität** auch, wenn etwas passiert.

Snapshot-Kacheln nutzen die [Snapshots](/de/cameras/home#snapshots-und-wie-sie-sich-aktualisieren) der Kamera und fragen erst nach einem neuen, wenn der letzte älter als ihre Zeit ist. Eine Kamera auf **Nur auf Anfrage** behält ihr Bild.

Um viele Kacheln auf einmal einzustellen, wähle unten rechts **Kameras auswählen**, tippe die Kameras an und wähle für alle einen Aktivitätsmodus oder ein Bild, oder nimm sie aus der Ansicht.

## Das Raster anordnen

Aktiviere **Anordnen**, um Kacheln zu verschieben. Am Computer kannst du eine Kachel zusätzlich an der unteren rechten Ecke in der Größe ändern, mit zwei Helfern:

- **Automatisch anordnen** packt die Kacheln lückenlos zusammen.
- **Seitenverhältnisse anpassen** bringt jede Kachel auf das konfigurierte Seitenverhältnis ihrer Kamera.

Auf dem Handy liegen die Kameras in einer Spalte, dort ändert **Anordnen** nur die Reihenfolge; Größe ändern und die Anordnen-Helfer gibt es dort nicht. Die Ansicht selbst wird in deinem Konto gespeichert. Die Anordnung bleibt in dem Browser, in dem du sie erstellt hast, und Handy und Computer behalten jeweils ihre eigene.

## Das Bild an die Karte anpassen

Im Modus **Anordnen** bietet der Button **Bild in der Karte** vier Möglichkeiten:

- **Seitenverhältnis behalten** (Standard) und **Einpassen** zeigen das ganze Bild, mit schwarzen Balken, wo die Formen nicht passen.
- **Zuschneiden** füllt die Karte und schneidet die Ränder ab.
- **Verzerren** füllt die Karte und verzerrt das Bild.

Die Wahl wird mit der Ansicht gespeichert, folgt also deinem Konto auf jedes Gerät, und sie gilt für Live und Wiedergabe. Eine vergrößerte Kachel, Vollbild und Zoom zeigen immer wieder das ganze Bild. Den Button gibt es nur am Computer, eine Ansicht behält die dort gewählte Anpassung aber, wenn du sie auf dem Handy öffnest.

## Alle Kameras auf einmal steuern

Eine Leiste unten im Raster steuert alle Kameras der Ansicht gemeinsam. Mit dem Mikrofon in ihrer Mitte sprichst du gleichzeitig mit allen Kameras, die Gegensprechen können, ein zweiter Klick beendet es. Daneben kannst du:

- Die Auflösung für alle wählen.
- Den Streaming-Modus für alle wählen (Auto, WebRTC, MSE).
- Alle stumm- oder lautschalten.
- Die Erkennungs-Marker ein- oder ausschalten.
- Einen Aktivitätsmodus für alle wählen (Immer An, Standby, Aktivität) oder mit **Pro Kamera** jeder Kamera ihren eigenen [Aktivitätsmodus](/de/cameras/live-view#aktivitätsmodus-immer-an-und-standby) lassen. Pro Kamera ist die Vorgabe. Jede Ansicht merkt sich ihren Modus, eine Kachel mit eigenem Modus behält ihn.
- Das ganze Raster im Vollbild zeigen.

Bei einer vergrößerten Kachel gelten Auflösung, Streaming-Modus, Ton und Mikrofon nur für diese Kamera.

Der Pfeil am rechten Ende klappt die Leiste zu einem Button in der Ecke zusammen. Ein Klick auf den Button holt die Leiste zurück. Im Vollbild ist die Leiste zunächst ausgeblendet, der Button neben dem Beenden-Button blendet sie ein und aus. Der Timeline-Button daneben holt die Timeline unter das Raster.

## Was eine Kamera gerade sieht

Sieht eine Kamera etwas, leuchtet ihre Kachel, und kleine Symbole benennen, was im Bild ist: Bewegung, Person, Fahrzeug, Gesicht, Kennzeichen und so weiter. Das Symbol eines Objekts bleibt, solange camera.ui es noch verfolgt, Bewegung, solange der Bewegungssensor sie meldet. **Erkennungen** in der Leiste unten schaltet beides für die ganze Ansicht ab. Die Wahl bleibt an deinem Konto gespeichert.

## Eine Kamera in den Fokus holen

Klicke auf eine Kachel, um sie auf die ganze Ansicht zu vergrößern, und klicke erneut, um zurück zum Raster zu kommen. Eine schlafende Kachel (Mond-Symbol) wacht bei diesem Klick nur auf, erst der nächste vergrößert oder verkleinert sie. Eine Ansicht mit nur einer Kachel bleibt, wie sie ist.

Der Vollbild-Button in der Steuerleiste einer Kachel zeigt diese Kamera allein. Dort bieten die Punkte in der Steuerleiste zusätzlich **Shortcuts** und eine **Zeitleiste** für diese Kamera. Spielst du dort Aufnahmen ab, übernehmen die anderen Kameras beim Verlassen des Vollbilds denselben Zeitpunkt.

## Wiedergabe über das ganze Raster

Öffne die Timeline, um die Aufnahmen der ganzen Ansicht gleichzeitig zu durchsuchen, mit über alle Kameras synchroner Wiedergabe. Siehe [Timeline & Wiedergabe](/de/recording/timeline-playback).

Mit nur einer Kamera in der Ansicht oder einer vergrößerten Kachel hat die Timeline auch **Export** für diese Kamera, wie auf der Kameraseite. Der Clip wird in der höchsten aufgezeichneten Qualität gespeichert. Siehe [Export & Download](/de/recording/export).

## Objekte im Raster suchen

Stell die Zeitleiste des Rasters auf **Suche** oder drück <kbd>F</kbd>. Dann lässt sich auf jeder Kachel wählen, jede wird für sich festgehalten, während die anderen weiterlaufen, und die Treffer aller Auswahlen bilden eine Liste. Die Kachel einer Kamera ohne Objekterkennung zeigt **Keine Objekterkennung**. Scrubben holt jede festgehaltene Kachel an den neuen Moment. Eine Kachel im Vollbild hat **Suche** in ihrer eigenen Zeitleiste, ein Treffer einer anderen Kamera öffnet diese Kamera. Siehe [Objekt suchen](/de/detection/find-object#ein-objekt-wählen).

## Leistung

Camview startet jede Kamera in **niedriger Auflösung**, damit ein volles Raster flüssig bleibt. Die Auflösung in der Leiste gilt für das Live-Bild und für Aufnahmen, beim Scrubben durch Aufnahmen bleibt es bei niedriger Auflösung. Eine einzelne Ansicht fasst bis zu **64** Kameras. Gib deinen Kameras dafür eine niedrig aufgelöste [Quelle](/de/cameras/add-camera#quellen-und-rollen). Bei vielen Kameras in einer Ansicht stell den Aktivitätsmodus in der Leiste auf **Aktivität** oder **Standby**: Die meisten Kacheln zeigen dann ein Standbild, bis etwas passiert oder du sie anklickst. Kacheln auf [Snapshots](#jede-kachel-einstellen) halten dieses Bild ohne Stream aktuell.
