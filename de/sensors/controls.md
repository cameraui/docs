---
title: Steuerung & Status
---

# Steuerung & Status

Sobald eine Kamera [eingerichtete Sensoren](/de/sensors/setup) hat, siehst du ihren Status und bedienst die, die das unterstützen.

## Wo Sensoren erscheinen

- **Die Übersicht der Kamera** (im [Einstellungs](/de/cameras/settings)-Drawer) zeigt eine Karte für jeden der Kamera zugewiesenen Sensor.
- **[Shortcuts](/de/cameras/shortcuts)** legen einen Sensor aufs Video.
- **Die [Startseite](/de/cameras/home-customize#widgets)** zeigt die Sensoren eines Raums auf seiner Seite und auf deiner eigenen Seite die, die du wählst.
- **Der [Grundriss](/de/cameras/floor-plan)** zeigt die Karte eines Sensors, wenn du auf ihn zeigst oder ihn auswählst.
- **[Home-Assistant](/de/home-assistant/card#camera-ui-sensor)-Dashboards** zeigen die Karte eines Sensors mit der camera.ui-Sensor-Karte.
- **Die [Sensoren-Seite](/de/sensors/setup#die-sensoren-seite)** listet jeden Sensor im System. Ihr Bearbeiten-Dialog zeigt die große Ansicht, auch für Sensoren ohne Kamera.

## Karten

Eine Karte zeigt den Zustand eines Sensors, und ein Tipp erledigt das Wichtigste: ein Licht schalten, eine Szene ausführen, einen Roboter starten. Das Symbol der Karte öffnet die große Ansicht mit allem, wofür die Karte keinen Platz hat, etwa Farbe, Modi, Vorlagen und den Verlauf der letzten Zeit. Read-only-Sensoren und Türklingeln öffnen die große Ansicht schon per Tipp. Auf der Startseite öffnet ein Rechtsklick auf eine Karte **Details** für die große Ansicht und **Verlauf**. Zeig in der großen Ansicht auf den Verlauf, oder tipp am Handy darauf, um den Wert zu dem Zeitpunkt zu sehen.

Wisch über eine Karte, um einen Wert einzustellen, wo das Gerät einen hat: Helligkeit, Position, Geschwindigkeit, eine Zieltemperatur oder Zielfeuchte, die Lautstärke eines Mediaplayers. Die volle Breite der Karte deckt den ganzen Bereich ab.

Zum Entriegeln, zum Öffnen eines Garagentors oder Gasventils, zum Ausschalten einer Alarmanlage und zum Auslösen einer Sirene hältst du gedrückt. Ein Tipp erledigt die andere Richtung: verriegeln, schließen, scharf schalten, ausschalten.

Eine Karte schaltet sofort um und wartet, bis das Gerät den neuen Wert meldet. Dauert das einen Moment, dreht sich ein Ring um ihr Symbol, und die große Ansicht sagt, dass sie auf das Gerät wartet. Meldet das Gerät einen Fehler oder übernimmt es den Wert nicht, springt die Karte auf den Stand des Geräts zurück und sagt kurz, warum.

Eine Karte wird blass und zeigt **Offline**, solange ihr Plugin gestoppt ist, das Gerät nicht erreichbar ist oder, bei einem eigenen Sensor einer Kamera, die Kamera offline ist. Bis der Sensor zurück ist, lässt sie sich nicht schalten, die große Ansicht öffnet sich weiter.

<Shot src="/img/sensors/sensor-cards.png" alt="Sensor-Karten in der Kamera-Übersicht" />

## Read-only-Sensoren

Diese zeigen ihren aktuellen Status, werden aber nicht bedient:

- **Kontakt.** Offen oder geschlossen, für eine Tür oder ein Fenster.
- **Temperatur** und **Luftfeuchtigkeit.** Der aktuelle Wert.
- **Belegung.** Belegt oder leer.
- **Rauchmelder** und **Wassersensor.** Klar oder ausgelöst.
- **Gasmelder, Kohlenmonoxid, Glasbruch, Hitze, Kälte, Vibration, Sabotage, Problem** und **Strom.** Klar oder ausgelöst.
- **Helligkeit** und **CO₂.** Der aktuelle Wert.
- **Luftqualität.** Eine Bewertung von ausgezeichnet bis sehr schlecht, darunter die Werte, die der Sensor hat, etwa PM2.5.
- **Anwesenheit.** Zuhause oder unterwegs, unterwegs mit der Zone.
- **Batterie.** Ladestand und Laden.
- **Taster.** Die letzten Drücke: einmal, zweimal oder lang.
- **Zutritt.** Die letzten Versuche, gewährt oder verweigert, mit Benutzer und Methode, wo der Leser sie meldet.
- **Erkennung.** Bewegung, Objekte, Gesichter, Kennzeichen und Audio: was die Kamera gerade erkennt, oder wann zuletzt. Die große Ansicht zeigt das Standbild der Kamera mit Rahmen um das Erkannte, der Play-Knopf oben rechts schaltet auf das Live-Bild. Bei einem Audio-Sensor zeigt sie den Pegel. Ist die Kamera deaktiviert, zeigt der Sensor das an.

## Steuerbares Zubehör

Dieses kannst du bedienen (nur Admin):

- **Licht.** An oder aus, und Helligkeit, Farbtemperatur und Farbe, wo unterstützt.
- **Schalter.** An oder aus.
- **Steckdose.** An oder aus, und ob ein angeschlossenes Gerät Strom zieht, wo die Steckdose das meldet.
- **Schloss.** Ver- oder entriegeln. Ein blockiertes Schloss wird als blockiert angezeigt.
- **Sirene.** An oder aus, und Lautstärke, wo unterstützt.
- **Gong.** Seinen Ton abspielen, mit Ton, Lautstärke und wie oft er sich wiederholt, wo unterstützt.
- **Display.** Einen eigenen Text oder eine Vorlage des Geräts anzeigen, und wie lange, wo unterstützt.
- **Garagentor.** Öffnen oder schließen.
- **Abdeckung.** Jalousien, Rollläden, Vorhänge, Markisen, Türen und Fenster. Öffnen, schließen oder anhalten, und auf eine Position fahren oder die Lamellen kippen, wo unterstützt. Hältst du in der großen Ansicht einer Abdeckung mit Position Öffnen oder Schließen gedrückt, zählt die Position mit, beim Loslassen fährt die Abdeckung dorthin.
- **Thermostat.** Einen Modus wählen und die Zieltemperatur einstellen, im Modus Heizen und Kühlen einen Bereich. Vorlagen, Lüftermodus und Zielfeuchte, wo unterstützt.
- **Ventilator.** An oder aus, und Geschwindigkeit, Richtung, Schwenken und Vorlagen, wo unterstützt.
- **Luftbefeuchter.** Luftbefeuchter und Luftentfeuchter. An oder aus, die Zielfeuchte und ein Modus, wo unterstützt.
- **Luftreiniger.** An oder aus, und Geschwindigkeit, Vorlagen, Automatik und Kindersicherung, wo unterstützt. Ein fälliger Filterwechsel zeigt sich auf der Karte.
- **Warmwasserbereiter.** Boiler und Warmwasserspeicher. Einen Modus wählen und die Zieltemperatur einstellen, und den Abwesenheitsmodus, wo unterstützt.
- **Saug- und Mähroboter.** Ein Knopf pro Befehl, den der Roboter anbietet, etwa Starten, Pausieren und Zur Station, bei einem Saugroboter auch Orten und Punktreinigung. Ein Saugroboter stellt außerdem seine Saugstärke ein, wo unterstützt.
- **Mediaplayer.** Fernseher, Lautsprecher, Receiver und Beamer. Abspielen, Pausieren, Stoppen und Springen, und An/Aus, Lautstärke, Stummschalten und die Quelle, wo unterstützt.
- **Ventil.** Wasser- und Gasventile und Bewässerungszonen. Öffnen oder schließen, und auf eine Position fahren oder einstellen, wie lange es läuft, wo unterstützt. Während es läuft, zählt die Karte die Restzeit herunter.
- **Szene.** Ausführen. Die Karte zeigt, wann sie zuletzt lief.
- **Türklingel.** Ein Läuten auslösen, in der großen Ansicht.
- **Alarmanlage.** Scharf schalten als Zuhause, Abwesend oder Nacht, je nachdem, was das System hat, oder **Deaktivieren** gedrückt halten. Ein ausgelöster Alarm zeigt sich auf der Karte.

PTZ-Kameras haben ihre eigene [Steuerung und Autotrack](/de/sensors/ptz).
