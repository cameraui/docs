---
title: Zeitleiste & Wiedergabe
---

# Zeitleiste & Wiedergabe

Mit der **Zeitleiste** einer Kamera scrubbst du durch ihr aufgenommenes Material, Markierungen zeigen, wo Ereignisse waren.

<Shot src="/img/recording/timeline.png" alt="Aufnahme-Zeitleiste und Scrubber" />

## Material durchsehen

- **Scrubbe** entlang der Zeitleiste. Zum Scrubben dient der niedrig aufgelöste Stream.
- **Wiedergabe und Pause**, 30 Sekunden zurück oder vor springen und die **Geschwindigkeit** zwischen 0.25x und 8x ändern. Schafft die Verbindung oder das Gerät eine hohe Geschwindigkeit nicht, wechselt die Wiedergabe auf die Aufnahme in niedriger Auflösung, bis du wieder langsamer stellst.
- **Objekt suchen.** Nur für Admins. **Suche** öffnen, im Bild auf eine Person oder ein Fahrzeug tippen und die Momente sehen, die es zeigen. Siehe [Objekt suchen](/de/detection/find-object).
- **Ereignis-Markierungen** zeigen ein Vorschaubild. Ein Klick darauf oder auf eine volle Ereignis-Leiste spielt ab ihrem Beginn. Am Computer spielt beim Darüberfahren eine größere Vorschau daneben, mit der Zeitspanne. Am Handy oder Tablet hältst du es gedrückt: Die Vorschau läuft über einem Menü. Am Computer öffnet es ein Rechtsklick: **Zum Ereignis springen** und [was das Menü einer Karte enthält](/de/recording/browsing#eine-karte-lesen).
- **Bewegung, Geräusche, Sensoren und Linienüberquerungen** innerhalb eines Ereignisses erscheinen als kleine Punkte, jeder dort, wo er begann. Liegen Punkte für die Zoomstufe zu dicht, werden sie zu einem mit der Anzahl neben seinem Icon. Fahr über einen Punkt, um zu sehen, was es war und wann, ein Klick springt dorthin.
- **Klingeln und Alarme.** Ein Türklingel-Druck, eine Sirene, eine Alarmanlage, ein Kontakt-Ereignis oder ein Alarmgeräusch erscheint als volle Ereignis-Leiste mit eigenem Icon und Vorschaubild, auch wenn die Kamera nichts gesehen hat. Ein Klingeln während eines laufenden Bewegungs-Ereignisses erscheint sofort, nicht erst wenn die Bewegung endet.
- **Filter, Aufnahmen exportieren, Aufnahmen sperren und Aufnahmen löschen** liegen hinter dem Pfeil-Button in einer Ecke der Zeitleiste. Ein Punkt am Pfeil zeigt, dass ein Filter aktiv ist, **Filter zurücksetzen** oben im Filter stellt die Standardwerte wieder her.
- **Nach Ereignistyp filtern.** Der Filter-Button wählt, welche Ereignistypen auf der Zeitleiste ein Vorschaubild oder einen Punkt und in der Erkennungsliste eine Karte bekommen, die Leisten bleiben. **Anderes Geräusch** ist standardmäßig aus, **Bewegung** bei Kameras mit Objekterkennung. Wo sich zwei Bilder überdecken würden, gewinnt ein Objekt vor einem Sensor, dann ein Alarmgeräusch, ein anderes Geräusch und Bewegung. Jede Kamera behält ihren eigenen Filter, auf ihrer Zeitleiste und in ihren Ereignis-Dialogen. Die Camview-Zeitleiste über mehrere Kameras hat einen eigenen. Beide bleiben an deinem Konto.
- **Nach Zone filtern.** Aktiviere im Filter **Nach Zone filtern** und markiere Bereiche im Kamerabild, um nur dort erkannte Ereignisse zu behalten.
- **Zoome** vom Überblick bis auf Sekunden: Zieh die Zeitleiste mit zwei Fingern auf oder zu oder scrolle mit gedrückter Strg-Taste. Auf größeren Bildschirmen gibt es dazu einen Zoom-Regler oder Buttons. In der tiefsten Stufe ist das Scrubben bildgenau in der Wiedergabequalität und die Zeitleiste zeigt ein **Feinsteuerung**-Badge. Dauert ein volles Bild zu lange, kommt beim Ziehen der niedrig aufgelöste Stream und das Bild wird scharf, sobald du loslässt.
- **Springe zu einem Tag** über den Kalender. Tage mit Material sind hervorgehoben.

## Wiedergabequalität

Jede Kamera hat in ihren [Einstellungen](/de/cameras/settings) unter **Interface** eine **Wiedergabequelle**: **Auto**, **Hohe Auflösung**, **Mittlere Auflösung** oder **Niedrige Auflösung**. Auto ist der Standard und die Einstellung, bei der du bleiben solltest.

Eine Aufnahme kann in einer Qualität ein Loch haben und in einer anderen nicht, etwa wenn der High-Stream wegbrach, während der Low-Stream weiterlief. Bei Auto nimmt die Wiedergabe die beste Qualität, für die an dieser Stelle Material da ist, ein Badge nennt sie, solange es nicht die oberste ist, und sobald die High-Aufnahme wieder da ist, wechselt sie zurück. Eine fest gewählte Qualität bleibt, Loch inklusive.

In [Camview](/de/cameras/camview) gilt stattdessen die Auflösung aus ihrer Leiste, Hohe Auflösung wirkt dort wie Auto. Beim Scrubben nutzt Camview immer die niedrige Auflösung.

## Wenn eine Kamera nicht aufgenommen hat

Icons neben dem Balken sagen, was los war. Zeig darauf oder tipp sie an, dann siehst du Details und genaue Zeiten. Eine kleine Zahl heißt, dass mehreres dicht beieinander liegt, die Details zählen alles auf.

- **Rote Fläche, „Keine Aufnahme“.** Die Kamera hat nichts aufgenommen, weil sie offline oder camera.ui nicht erreichbar war. **Aufnahme pausiert** heißt, der Speicher ist voll, **Aufnahme verloren**, dass die Disk selbst für die niedrigste Qualität zu langsam war. Eine Disk, die mithält, steht unter [Speicher & Aufbewahrung](/de/recording/storage#wo-aufnahmen-liegen).
- **Lila Balken.** Die Kamera war im [Privatsphäre-Modus](/de/cameras/privacy-mode) und hat nichts aufgenommen.
- **Blauer Balken.** Das NVR-Plugin lief auf einem anderen Host. Diese Aufnahmen liegen dort und sind hier nicht zu sehen.
- **Orange Linie neben dem Balken.** Eine Qualität fehlt, weil ihr Stream weg war oder die Disk dafür zu langsam war. Es gibt trotzdem Material, und Auto spielt es ab.
- **Blaue oder lila Linie neben dem Balken.** Eine Aufnahme auf Anfrage, oder Privatsphäre-Modus bei laufender Aufnahme.
- **Kurzer Strich quer über dem Balken.** Ein einzelner Moment, zum Beispiel ein Start des NVR-Plugins oder eine Aufnahme, die nicht starten konnte.

Alles reicht genau vom Anfang bis zum Ende. Aussetzer unter 15 Sekunden erscheinen nicht.

Hat ein Ausfall Phasen (erst geht der High-Stream, dann der Rest, dann kommt einer vor dem anderen zurück), ist jede Phase als das gezeichnet, was sie war, und ein Text nennt die Gesamtdauer.

In einer Zeitleiste für mehrere Kameras ist der Privatsphäre-Modus einer Kamera immer eine Linie neben dem Balken, und die Details nennen die Kamera.

## Zeitleiste, Erkennungen und Suche

Das Panel wechselt zwischen seinen Ansichten: **Zeitleiste**, **Erkennungen** und, für Admins mit dem NVR-Plugin, **Suche** für die [Objektsuche](/de/detection/find-object), mit der Zahl der Treffer daneben. **Erkennungen** listet, was erkannt wurde: Tag, Uhrzeit, Dauer, ein Vorschaubild und Icons für die erkannten Typen. Ein Klick auf einen Eintrag springt dorthin, beim Darüberfahren spielt seine Vorschau direkt im Eintrag, am Handy oder Tablet hältst du ihn gedrückt wie ein Vorschaubild der Zeitleiste. Die Wiedergabe läuft von Eintrag zu Eintrag, eine Erkennung unter 5 Sekunden läuft 5 Sekunden lang.

Über der senkrechten Zeitleiste sind die Ansichten ein Umschalter, im Streifen unter dem Bild Icons in seiner oberen Zeile. Ein schmaler Streifen zeigt nur das Icon der aktuellen Ansicht, ein Tipp darauf zeigt die anderen. Auf dem Handy zeigen Punkte unten in der Zeitleiste die Ansicht, tippe auf einen oder wische seitwärts.

## Mehrere Kameras gleichzeitig

In [Camview](/de/cameras/camview) folgt die Zeitleiste der Kamera, die du öffnest, und zeigt ihre Aufnahmen und Ereignisse. Nur diese Kamera dekodiert, das Scrubben bleibt also auch in einem vollen Layout schnell. Der Ereignisfilter kann auch die Ereignisse der anderen Kameras einblenden, ein Klick auf eines springt dorthin.

## Zuschneiden

**Aufnahmen exportieren** auf der Zeitleiste schaltet das Zuschneiden ein: Zieh die Griffe auf Start und Ende und exportiere die Auswahl. Siehe [Export & Download](/de/recording/export).

## Bereich sperren

Admins können einen Abschnitt über die [Aufbewahrung](/de/recording/storage#wie-lange-sie-behalten-werden) hinaus behalten: **Aufnahmen sperren**, die Griffe über den Zeitraum ziehen, mit dem Timer-Button neben dem Haken wählen, wie lange (Standard **Für immer**), dann mit dem Haken bestätigen. Eine Sperre gilt für alle Qualitäten der Kamera in diesem Zeitraum und für die Ereignisse darin, auch wenn die Disk voll läuft. Die Zeit zählt ab dem Sperren. Danach gilt wieder die normale Aufbewahrung, und älteres Material geht mit der nächsten Bereinigung.

Gesperrte Abschnitte sind auf dem Aufnahmebalken gelb, mit einem Schloss an ihrem Ende. Klick auf das Schloss, um die Dauer zu ändern oder zu entsperren. **Gesperrte Aufnahmen** oben in **Erkennungen** listet alle Sperren der Kamera mit ihrem Speicherplatz, ein Klick springt dorthin.

## Bereich löschen

Admins können Material aus der Zeitleiste löschen: **Aufnahmen löschen**, die Griffe über den Zeitraum ziehen, dann **Auswahl löschen**. Das Material und alle Ereignisse darin werden endgültig entfernt, minutenweise, auf jedem offenen Gerät. Die letzten Minuten werden gerade noch geschrieben und lassen sich noch nicht löschen. Liegt gesperrtes Material im Zeitraum, listet die Bestätigung es auf: Mit **Gesperrte Aufnahmen mit löschen** aus bleibt es stehen, und der Rest geht.

