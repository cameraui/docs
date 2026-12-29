---
title: Ereignisse & Erkennungen
---

# Ereignisse & Erkennungen

Wenn Erkennung auslöst, gruppiert camera.ui das Gefundene zu einem **Ereignis**.

<Shot src="/img/detection/event-detections.png" alt="Ein Ereignis mit seinen Erkennungen" />

## Die Bausteine

- **Ereignis.** Alles, was während eines zusammenhängenden Aktivitäts-Schubs an einer Kamera passiert. Ein Ereignis hat Anfang und Ende und kann sich währenddessen aktualisieren.
- **Segment.** Ein Abschnitt eines Ereignisses, in dem die KI durchgehend Objekte gesehen hat, mit eigenem Thumbnail. Verschwinden Objekte und kommen zurück, beginnt ein neues Segment. Ein Ereignis, in dem die KI nie ein Objekt sieht, etwa ein Klingeldruck ohne jemanden im Bild, hat keine Segmente.
- **Erkennung.** Etwas, das die KI in einem Segment gefunden hat, etwa eine Person oder ein Fahrzeug, mit einem Confidence-Wert.
- **Attribut.** Zusatzdetail einer Erkennung, etwa ein erkanntes Gesicht, ein Kennzeichen oder ein semantisches (CLIP-)Embedding für die Suche.

## Trigger vs. Erkennungen

- Ein **Trigger** ist ein Signal, dass etwas passiert ist: Bewegung, eine Türklingel, ein Kontaktsensor, ein Alarmgeräusch. Ein Trigger kann ein Ereignis allein starten.
- Eine **Erkennung** ist das, was die KI tatsächlich im Video erkannt hat, etwa ein Objekt, ein Gesicht oder ein Kennzeichen.

Du kannst auf einen Türklingel-Druck (Trigger) filtern und alarmieren oder nur, wenn eine Person gesehen wird (Erkennung).

## Was die Ansichten zeigen

Die [Startseite](/de/cameras/home) und [Aufnahmen](/de/recording/browsing) zeigen ein Ereignis, wenn es ein Objekt, einen Sensor-Trigger oder ein Alarmgeräusch enthält: Glasbruch, einen Schrei, einen Schuss, einen Alarm, eine Sirene, einen Rauch- oder Autoalarm oder eine Türklingel. Ereignisse mit nur Bewegung oder anderen Geräuschen, etwa Sprache oder Hundebellen, bleiben draußen, bis du nach ihnen filterst. Eine Kamera ohne Objekterkennung zeigt auch ihre Ereignisse mit nur Bewegung. Auf der [Zeitleiste](/de/recording/timeline-playback) behalten sie ihre schmale Leiste.

## Das Bild eines Ereignisses

Jede Karte, jeder Push und jede KI-Beschreibung zeigt ein Bild für den Moment, und camera.ui wählt Frame und Ausschnitt dafür. Es rahmt das Motiv, eine Person kommt also als ganze Person an und nicht als Nahaufnahme einer Schulter. Was sich zur selben Zeit im Bild bewegt, kommt mit in den Rahmen, was still steht, nicht. Wird später im selben Ereignis ein Gesicht erkannt, fällt der „Unknown"-Ausschnitt weg, statt neben dem Namen stehen zu bleiben.

Eine Kamera, die Erkennungen meldet, ohne zu sagen, wo im Bild sie waren, etwa viele Reolink- und ONVIF-Kameras, liefert nichts zum Rahmen. Wertet camera.ui das Bild der Kamera selbst auf Bewegung aus, wird stattdessen der bewegte Teil gerahmt, was ungenauer ist. Sonst zeigt das Bild die ganze Szene. Ein [Objekt-Assistenz](/de/detection/ai-backends#objekt-assistenz)-Plugin gibt diesen Kameras echte Boxen.

## Unbewegte Objekte

**Stehende Objekte ignorieren** ist in den [Einstellungen → Erkennung](/de/cameras/settings) einer Kamera standardmäßig an: Bleibt ein Objekt (ein geparktes Auto, eine Tonne) eine Weile unbewegt, zählt camera.ui es nicht mehr als Erkennung, auch über spätere Ereignisse hinweg. Die Box siehst du in der Live-Ansicht weiterhin. Sobald sich das Objekt von der Stelle bewegt oder die Kamera schwenkt oder neigt, zählt es wieder. Eine Person, die ihren Platz immer wieder verlässt und zurückkommt, zählt weiter. Kleinere Bewegungen im Sitzen oder Stehen reichen dafür nicht.

## Der Erkennungsverlauf

Zu jedem Ereignis wird festgehalten, was der Detektor tatsächlich gesehen hat. Admins öffnen ihn über das Punkte-Menü auf einer Karte unter [Aufnahmen](/de/recording/browsing) oder das Verlaufs-Symbol im Ereignis-Dialog. Von einer Karte aus beginnt er beim Moment, den die Karte zeigt, aus der Kameraansicht beim Moment auf dem Bildschirm. Bei einem Ereignis, das stundenlang lief, springst du über die Uhr neben der Bildanzahl unter dem Bild zu einer Uhrzeit; **Frühere Bilder** lädt, was davor kam.

Er geht das Ereignis Bild für Bild mit Bildern aus der Aufnahme durch, behält nur einige Bilder rund um jede Aktivität und zeigt zu jedem Bild die Objekte und die Tracks, zu denen sie gehören, die Bewegungsboxen, die rohen Erkennungen ab 25 % Konfidenz, die Meldungen der kamera-eigenen Erkennung sowie die Zonen, wie sie damals standen. Wo etwas gesehen wurde, aber kein Ereignis daraus wurde, nennt der Verlauf den Grund: unter der Konfidenzschwelle, in einer Privatsphären-Zone, außerhalb der Objektzonen, ein Label, das die Zone nicht annimmt, am Rand eines [gezoomten Bewegungsfensters](/de/detection/ai-backends#wohin-die-erkennung-schaut) angeschnitten oder ein Track, der noch zu jung für eine Bestätigung ist. Bei einer Meldung der Kamera sind die rohen Erkennungen das, was die [Objekt-Assistenz](/de/detection/ai-backends#objekt-assistenz) auf diesem Bild gefunden hat. Was sie gefunden hat, trägt **Objekt-Assistenz**, was nur die Kamera gemeldet hat, **Kamera-KI**. Hat sie ein gemeldetes Objekt nicht gefunden, sagt der Verlauf das, und das Ereignis behält die Meldung der Kamera. Gesichter und Kennzeichen, die an den Einstellungen der Kamera gescheitert sind, erscheinen gestrichelt, mit der Einstellung, die sie verfehlt haben. Hat eine unsicherere Sichtung einen Track weitergetragen, zeigt der Track die Konfidenz dieses Bildes neben der letzten sicheren. Jedes gelesene Gesicht zeigt, wen es getroffen hat oder wer am nächsten kam, wenn niemand passte (beide Personen, wenn zwei etwa gleich nahe kamen), und wie viele Lesungen sich auf den Namen einigen. Jeder Track trägt seinen Zustand, von vorläufig über aktiv, stehend und verloren bis abgegangen.

Für das ganze Ereignis listet **Trigger**, was es gestartet und am Laufen gehalten hat (Bewegung, Geräusche, Sensoren und Linienüberquerungen), jeweils mit den Zeitpunkten, gezählt ab dem Start des Ereignisses.

Gezoomt wird wie in der Live-Ansicht (Mausrad, Pinch, Doppeltipp). Auf dem Handy schließt ein Wisch nach unten auf dem Titel oder dem Bild den Verlauf. Ein Ereignis ohne Aufnahme zeigt seine Erkennungsdaten ohne Bilder. Kann der Browser den Haupt-Stream nicht dekodieren, stammen die Bilder aus dem kleineren und werden über die Zeit zugeordnet statt exakt.

**Paket herunterladen** packt den ganzen Verlauf in eine Datei für einen Fehlerbericht. Das Video darin zeigt das ganze Ereignis, bei längeren Ereignissen die 10 Minuten um das ausgewählte Bild.

## Wo Ereignisse erscheinen

Ereignisse treiben den Rest von camera.ui an:

- **[Aufnahmen](/de/recording/browsing)** — vergangene Ereignisse durchsuchen und filtern.
- **[Benachrichtigungen](/de/notifications/)** — über die wichtigen alarmiert werden.
- **[Semantische Suche](/de/detection/semantic-search)** — Ereignisse durch Beschreibung finden.
