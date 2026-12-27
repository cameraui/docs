---
title: Virtuelle Sensoren
---

# Virtuelle Sensoren

Ein **virtueller Sensor** ist ein Sensor ohne Plugin dahinter. Du erstellst ihn selbst, camera.ui hält seinen Zustand, und du setzt diesen Zustand über die Oberfläche oder per [Automation](/de/automations/).

Typische Fälle: eine Türklingel, die du per Automation auslöst, ein Kontakt, den du bei einer MQTT-Nachricht umlegst, ein Schalter für etwas, das kein Plugin meldet. Ansonsten verhält er sich wie jeder andere [Sensor](/de/sensors/): Kameras zuweisen, als [Shortcut](/de/cameras/shortcuts) aufs Video legen, ins Smart Home freigeben, als Automations-Trigger nutzen.

Erstellen, Umbenennen und Löschen virtueller Sensoren erfordert Admin-Rechte.

## Virtuellen Sensor anlegen

**Virtuellen Sensor anlegen** auf der **Sensoren**-Seite fragt nach:

- **Typ.** Was der Sensor darstellt. Lässt sich später nicht ändern.
- **Name.** Wie der Sensor in camera.ui erscheint, zum Beispiel "Haustür". Zwei virtuelle Sensoren desselben Typs können sich keinen Namen teilen.
- **Fähigkeiten.** Was der Sensor über seinen Grundzustand hinaus anbietet, bei den Typen, die unten Fähigkeiten nennen. Licht, Sirene und Mediaplayer starten mit einer Vorauswahl, die anderen Typen ohne. Die Bedienelemente, HomeKit und Home Assistant zeigen nur, was ausgewählt ist. Du kannst sie später im Bearbeiten-Dialog des Sensors ändern, dort gilt eine Änderung sofort und die Steuerung darüber zeigt sie gleich.
- **Namen der Eingänge.** Bei einem Mediaplayer mit Eingängen: die Eingänge, zwischen denen du umschaltest, etwa HDMI 1 oder Netflix. Drück nach jedem Namen Enter. HomeKit zeigt sie als Eingänge des Fernsehers, Home Assistant als seine Quellen.
- **Art.** Bei Kontakt, Abdeckung, Ventil, Luftbefeuchter und Mediaplayer: was er genau ist, etwa eine Tür oder ein Fenster, eine Jalousie oder ein Vorhang, ein Fernseher oder ein Lautsprecher. Die Steuerung zeichnet ihn so, Home Assistant und HomeKit zeigen ihn als dieses Gerät, wo sie eines dafür haben. Du kannst sie später im Bearbeiten-Dialog des Sensors ändern.
- **Gerät.** Steckt den Sensor in ein Gerät, siehe [In ein Gerät gruppieren](#in-ein-gerät-gruppieren).
- **Raum.** Wo der Sensor ist, **Standard**, bis du einen wählst. In einem bestehenden Gerät übernimmt er den Raum des Geräts.
- **Sensor freigeben.** Ob HomeKit, Home Assistant und MQTT den Sensor bekommen. Standardmäßig an.

Der Sensor startet im Ruhezustand: aus, geschlossen, verriegelt oder deaktiviert, je nach Typ. Er gehört keiner Kamera, bis du über seine Zeile Kameras zuweist; dann taucht er in deren Übersicht auf.[^cameradelete]

<Shot src="/img/sensors/virtual-sensors-list.png" alt="Virtuelle Sensoren auf der Sensoren-Seite" />

## Verfügbare Typen

- **Türklingel.** Ein Läuten, das du auslöst. Es setzt sich zwei Sekunden später selbst zurück.
- **Schalter.** An oder aus.
- **Steckdose.** An oder aus. Fähigkeiten: In Benutzung.
- **Kontakt.** Offen oder geschlossen, für eine Tür, ein Fenster oder ein Garagentor.
- **Belegung.** Belegt oder leer.
- **Anwesenheit.** Zuhause oder abwesend. Eine Zone wie `Arbeit` meldet die Person als abwesend und steht dann statt „Unterwegs“.
- **Rauchmelder.** Klar oder ausgelöst.
- **Wassersensor.** Klar oder ausgelöst.
- **Licht.** An oder aus. Fähigkeiten: Helligkeit, Farbtemperatur, Farbe.
- **Sirene.** An oder aus. Fähigkeiten: Lautstärke.
- **Schloss.** Verriegelt oder entriegelt.
- **Garagentor.** Offen oder geschlossen.
- **Abdeckung.** Offen oder geschlossen. Fähigkeiten: Position, Neigung.
- **Ventil.** Offen oder geschlossen. Fähigkeiten: Position.
- **Alarmanlage.** Aus, Zuhause, Abwesend oder Nacht.
- **Thermostat.** Ein Modus und eine Zieltemperatur. Fähigkeiten: Temperaturbereich, Aktivität, Gemessene Luftfeuchtigkeit, Zielfeuchte.
- **Ventilator.** An oder aus. Fähigkeiten: Geschwindigkeit, Richtung, Schwenken.
- **Luftbefeuchter.** An oder aus und eine Zielfeuchte. Fähigkeiten: Gemessene Luftfeuchtigkeit, Aktivität.
- **Luftreiniger.** An oder aus. Fähigkeiten: Zustand, Geschwindigkeit, Automatik, Kindersicherung, Filterzustand.
- **Warmwasserbereiter.** Ein Modus und eine Zieltemperatur. Fähigkeiten: Abwesenheitsmodus.
- **Saugroboter.** Befehle wie Starten und Zur Station. Die Aktivität folgt dem Befehl: nach Starten saugt er, nach Zur Station steht er in der Station.
- **Mähroboter.** Befehle wie Starten und Zur Station. Die Aktivität folgt dem Befehl: nach Starten mäht er, nach Zur Station steht er in der Station.
- **Mediaplayer.** Befehle wie Abspielen und Pausieren. Fähigkeiten: An und aus, Lautstärke, Stumm, Eingänge, Aktuelle Wiedergabe. Der Zustand folgt dem Befehl: nach Abspielen spielt er, nach Pausieren ist er pausiert, nach Stoppen ist er bereit.
- **Szene.** Ein Ablauf, den du auslöst. Er endet eine Sekunde später von selbst.
- **Temperatur.** Ein Temperaturwert.
- **Luftfeuchtigkeit.** Ein Feuchtigkeitswert.
- **Gasmelder.** Klar oder ausgelöst.
- **Kohlenmonoxid.** Klar oder ausgelöst.
- **Hitze.** Klar oder ausgelöst.
- **Kälte.** Klar oder ausgelöst.
- **Vibration.** Klar oder ausgelöst.
- **Sabotage.** Klar oder ausgelöst.
- **Glasbruch.** Klar oder ausgelöst.
- **Problem.** Klar oder ausgelöst.
- **Strom.** Klar oder ausgelöst.
- **Helligkeit.** Ein Helligkeitswert in Lux.
- **CO₂.** Ein CO₂-Wert in ppm.

## Steuern

Türklingel, Schalter, Steckdose, Licht, Sirene, Schloss, Garagentor, Abdeckung, Ventil, Alarmanlage, Thermostat, Ventilator, Luftbefeuchter, Luftreiniger, Warmwasserbereiter, Saugroboter, Mähroboter, Mediaplayer und Szene bekommen dieselben Bedienelemente wie die von Plugins (siehe [Steuerung & Status](/de/sensors/controls)): im **Übersicht**-Tab einer zugewiesenen Kamera und im Bearbeiten-Dialog auf der **Sensoren**-Seite, der auch Sensoren ohne Kamera abdeckt.

Kontakt, Belegung, Anwesenheit, Rauchmelder, Wassersensor, Temperatur, Luftfeuchtigkeit, Gasmelder, Kohlenmonoxid, Hitze, Kälte, Vibration, Sabotage, Glasbruch, Problem, Strom, Helligkeit und CO₂ sind read-only. Ihr Wert kommt aus einer Automation.

Schloss, Garagentor, Abdeckung, Ventil und Alarmanlage schalten sofort, ohne Zwischenzustand wie "verriegelt gerade" oder "öffnet gerade", auch wenn eine Automation oder Home Assistant sie setzt. Eine Abdeckung oder ein Ventil mit Position fährt sofort dorthin und gilt über 0 % als offen. Wo ein Luftbefeuchter, Luftreiniger oder Thermostat seine Aktivität meldet, zeigt er im Betrieb Leerlauf und sonst aus.

Der letzte Zustand übersteht einen Neustart.

## Per Automation steuern

Im [Automations-Editor](/de/automations/) setzt eine **Sensor steuern**-Aktion einen virtuellen Sensor, und ein **Sensoränderung**-Trigger reagiert, wenn sich sein Zustand ändert. Für die read-only-Typen ist das der einzige Weg, einen Wert zu setzen: Eine Automation, die eine MQTT-Nachricht empfängt, kann diesen Wert etwa auf einen virtuellen Temperatursensor legen.

## In ein Gerät gruppieren

Virtuelle Sensoren, die zusammengehören, etwa ein Schloss und sein Türkontakt, bilden ein [Gerät](/de/sensors/#geräte). Wähl es unter **Gerät** beim Anlegen oder Bearbeiten eines Sensors, oder wähl mehrere Sensoren auf der **Sensoren**-Seite aus und nimm **Zu einem Gerät gruppieren**. Das Gerät trägt den Namen, den du ihm gibst, und HomeKit und Home Assistant zeigen es als ein Gerät. **Kein Gerät** nimmt einen Sensor wieder heraus, ein Gerät ohne Sensoren verschwindet. Ein virtuelles Gerät nimmt nur virtuelle Sensoren auf.

## Umbenennen oder löschen

Auf der **Sensoren**-Seite: Klick auf die Zeile zum Umbenennen, der Löschen-Button der Zeile zum Entfernen. Wer ein Gerät löscht, löscht seine Sensoren mit.[^delete]

Ein neuer Name gilt überall (Übersicht, Shortcuts, Automationen), und Automationen, die den Sensor nutzen, laufen weiter.

[^cameradelete]: Wenn du eine Kamera löschst, wird nur die Zuweisung entfernt. Der Sensor selbst bleibt und lässt sich anderen Kameras zuweisen.

[^delete]: Wenn du einen virtuellen Sensor löschst, funktionieren Automationen, die ihn verwenden, nicht mehr. Ein neuer Sensor mit gleichem Typ und Namen stellt die Verknüpfung nicht wieder her, denn er ist ein neuer Sensor. Richte die Automation neu auf ihn aus.
