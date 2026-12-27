---
title: MQTT
---

# MQTT

Die Seite **Einstellungen → MQTT** (nur Admins) verbindet camera.ui mit einem MQTT-Broker. Sobald die Verbindung steht, veröffentlicht camera.ui Server-Ereignisse, Kamerazustände, Erkennungen, Snapshots und Sensorwerte als MQTT-Topics und nimmt Befehle für deine Sensoren entgegen. Standardmäßig ist das aus.

<Shot src="/img/admin/mqtt.png" alt="Die MQTT-Einstellungen" />

## Aktivieren

Schalte **Aktiviert** ein und trage die Verbindung ein. Jedes Speichern startet die Verbindung neu, ein falscher Wert zeigt sich also sofort in der Statuskarte oben.

## Modus

**Modus** legt fest, wo der Broker läuft: ein **Externer Broker**, den du bereits betreibst (Mosquitto, das Mosquitto-Add-on von Home Assistant und so weiter), oder der **Eingebaute Broker**, den camera.ui selbst startet.

### Eingebauter Broker

camera.ui startet den Broker auf **Port** (Standard `1883`). Die **Broker-Adresse** zeigt, wohin sich Geräte verbinden, `mqtt://<Server-Host>:<Port>`, und sie melden sich an mit:

- **Benutzername.** Standard ist `cameraui`.
- **Passwort.** Wird beim ersten Start zufällig erzeugt und lässt sich durch ein eigenes ersetzen.[^anon]

#### Verschlüsselte Verbindungen

Schalte **TLS** ein, dann nimmt der Broker zusätzlich verschlüsselte Verbindungen auf dem **TLS-Port** an (Standard `8883`), unter `mqtts://<Server-Host>:<TLS-Port>`. Er zeigt dabei das Zertifikat des Servers: das [eingebaute](/de/remote/certificate), wenn sich ein Gerät per IP-Adresse verbindet, [dein eigenes](/de/remote/certificate#eigenes-zertifikat-hochladen), wenn es sich über einen Namen darauf verbindet. Damit ein Gerät dem eingebauten vertraut, braucht es das [heruntergeladene Zertifikat](/de/admin/system#zertifikate) als CA.

**Unverschlüsselt aus dem Netzwerk** lässt Port `1883` offen für Geräte, die noch kein TLS nutzen. Schalte das aus, sobald alle TLS nutzen, der Port antwortet dann nur noch auf dem Server selbst.

- **Home Assistant.** Stell in der MQTT-Integration die **Broker certificate validation** auf *Custom* und lade das heruntergeladene Zertifikat hoch. Mit einem eigenen Zertifikat einer öffentlichen CA reicht *Auto*.
- **Zigbee2MQTT.** Unter `mqtt:` `server: mqtts://<Server-Host>:8883` und `ca: /pfad/zu/cert.pem` setzen.

### Externer Broker

- **Host.** Hostname oder IP des Brokers, zum Beispiel `192.168.1.10`.
- **Port.** Standard ist `1883`.
- **Protokoll.** `mqtt:// (TCP)` oder `mqtts:// (TLS)`. Standard ist `mqtt://`.
- **Benutzername** und **Passwort.** Für einen anonymen Broker beides leer lassen. Ein leeres Passwortfeld nach dem Speichern behält das gespeicherte Passwort.

## Client-ID und Topic-Präfix

- **Client-ID.** Der Name, mit dem sich camera.ui am Broker anmeldet. Standard ist `cameraui`. Ändere ihn, wenn etwas anderes im Netz diese ID bereits nutzt.
- **Topic-Präfix.** Alles, was camera.ui veröffentlicht, liegt unterhalb dieses Präfixes. Standard ist `cameraui`. Erlaubt sind nur Buchstaben, Zahlen, `_`, `-` und `/` als Trenner.

## TLS

Die TLS-Felder erscheinen bei einem externen Broker mit `mqtts://`.

- **Serverzertifikat prüfen.** Standardmäßig an. Schalte es nur für einen Broker mit selbstsigniertem Zertifikat aus.
- **CA-Zertifikat (PEM).** Die Zertifizierungsstelle, die das Zertifikat des Brokers signiert hat.
- **Client-Zertifikat (PEM)** und **Client-Schlüssel (PEM).** Für Broker, die Client-Zertifikate verlangen.

## Test und Status

**Verbindung testen** öffnet mit den aktuellen Werten aus dem Formular eine kurze, separate Verbindung, ohne zu speichern. Beim eingebauten Broker zuerst speichern: Der Test verbindet sich mit dem laufenden Broker.[^test]

Die Statuskarte oben zeigt den Live-Zustand der Verbindung. **Deaktiviert** heißt auch, dass bei einem externen Broker der Host fehlt, und bei **Fehler** zeigt die Karte die Meldung des Brokers. Läuft der eingebaute Broker, zeigt die Karte seine Ports, und warum sich der TLS-Port nicht öffnen ließ, wenn er belegt ist.

## Topic-Referenz

`<prefix>` unten ist dein Topic-Präfix, `<id>` die ID der Kamera, `<sensorId>` die ID eines Sensors. In Topic-Segmenten werden `#`, `+`, `/` und Leerzeichen durch `-` ersetzt.

Sensoren veröffentlichen unter ihrem eigenen Baum, nicht unter einer Kamera, weil ein [Sensor](/de/sensors/) mehreren Kameras gehören kann oder keiner. Veröffentlicht werden nur [freigegebene](/de/sensors/) Sensoren; wird die Freigabe ausgeschaltet, räumt camera.ui die retained Topics des Sensors ab.

### Was camera.ui veröffentlicht

| Topic | Payload | Retained |
|---|---|---|
| `<prefix>/status` | `online` · `offline` | ja |
| `<prefix>/server/state` | JSON mit Serverversion und Zeitstempel | ja |
| `<prefix>/server/event` | JSON, `started` oder `shutdown` mit Zeitstempel | nein |
| `<prefix>/server/notification` | JSON, Systembenachrichtigungen | nein |
| `<prefix>/plugin/<name>/status` | `started` · `stopped` · `error` · `crashed` | ja |
| `<prefix>/camera/<id>/status` | `online` · `offline` | ja |
| `<prefix>/camera/<id>/frameworker` | `online` · `offline` | ja |
| `<prefix>/camera/<id>/meta` | JSON: ID, Name, Raum, Typ, deaktiviert, Kamera-Infos | ja |
| `<prefix>/camera/<id>/event` | JSON-Erkennungsereignis, von Start bis Ende | nein |
| `<prefix>/camera/<id>/motion` | `ON` · `OFF` | ja |
| `<prefix>/camera/<id>/detection/<label>` | `ON` · `OFF`, ein Topic pro erkanntem Label | ja |
| `<prefix>/camera/<id>/privacy` | `ON` · `OFF`, der [Privatsphäre-Modus](/de/cameras/privacy-mode) der Kamera | ja |
| `<prefix>/camera/<id>/snapshot` | JPEG des Kamera-Snapshots, mit jedem neuen Bild | ja |
| `<prefix>/sensor/<sensorId>/meta` | JSON: ID, Typ, Name, Anzeigename, Kurzname, Gerät, Plugin, zugewiesene Kameras | ja |
| `<prefix>/sensor/<sensorId>/availability` | `online` · `offline`, offline, solange Gerät oder Kamera des Sensors nicht erreichbar sind | ja |
| `<prefix>/sensor/<sensorId>/<property>` | Wert der Eigenschaft als JSON | ja |
| `<prefix>/sensor/<sensorId>/vacuum_state` | bei einem Saugroboter: JSON mit Aktivität und Saugstufe, der Zustand, den Home Assistant liest | ja |
| `<prefix>/sensor/<sensorId>/lock_state` | bei einem Schloss: `locked` · `unlocked` · `locking` · `unlocking` · `jammed` · `unknown`, der Zustand, den Home Assistant liest | ja |

`<prefix>/status` ist auch das Last Will: Verschwindet camera.ui ohne Abmeldung, veröffentlicht der Broker dafür `offline`.

Das Motion-Topic geht auf `ON`, wenn ein Ereignis Bewegung enthält, ein Label-Topic, sobald dieses Label zum ersten Mal erkannt wird. Mit dem Ende des Ereignisses gehen beide zurück auf `OFF`. Der Payload des Ereignisses enthält die Details der Erkennung ohne Bilddaten.

### Was camera.ui abonniert

| Topic | Zweck |
|---|---|
| `<prefix>/camera/<id>/privacy/set` | `ON` oder `OFF` schaltet den Privatsphäre-Modus ein oder aus |
| `<prefix>/sensor/<sensorId>/<property>/set` | Eine Sensor-Eigenschaft setzen |

Veröffentliche auf einem `/set`-Topic, um einen Sensor zu steuern: `ON` und `OFF` werden zu true und false, alles andere wird als JSON gelesen und fällt sonst auf reinen Text zurück. Erkennungssensoren ignorieren Befehle, ihre Werte kommen von der Kamera.

Automationen mit einem MQTT-Trigger abonnieren zusätzlich ihre eigenen Topics.

## Home Assistant Discovery

**Home Assistant Discovery** lässt Home Assistant die Geräte und Entitäten selbst anlegen, ohne YAML. Standardmäßig ist das aus.

::: warning Nimm einen Weg, nicht beide
MQTT Discovery ist einer von zwei Wegen, camera.ui-Entitäten nach Home Assistant zu bringen. Der andere ist die [Home-Assistant-Integration](/de/home-assistant/integration), die keinen Broker braucht. Die beiden führen nicht zusammen: nutzt du beide, taucht jedes Gerät doppelt auf. Nimm MQTT Discovery, wenn du ohnehin einen Broker betreibst, sonst die Integration.
:::

Schalte es ein und prüfe das **Discovery-Präfix**. Es muss dem in Home Assistant konfigurierten Discovery-Präfix entsprechen, das ist `homeassistant`, sofern du es nicht geändert hast.

### Kameras

Home Assistant baut daraus ein Gerät pro Kamera, mit dem Namen der Kamera sowie Modell und Firmware-Version, sofern camera.ui sie kennt. Jedes Gerät bekommt:

- **Status.** Ein Konnektivitätssensor, unter Diagnose gelistet.
- **Motion.** Ein Bewegungssensor.
- **Snapshot.** Eine Kamera-Entität, gespeist aus dem Snapshot-Topic.
- **Privatsphäre-Modus.** Ein Schalter für den Privatsphäre-Modus der Kamera.
- **Person, Vehicle, Animal.** Erkennungssensoren, nur für Kameras mit Objekterkennung.

### Sensoren

Jeder [freigegebene Sensor](/de/sensors/) wird ein eigenes Gerät, wenn sein Typ einem Home-Assistant-Typ entspricht.[^detsensors] Ein Sensor, der genau einer Kamera zugewiesen ist, hängt unter deren Gerät. Die Sensoren eines [Geräts](/de/sensors/#geräte) teilen sich stattdessen ein Home-Assistant-Gerät mit Name, Hersteller, Modell und Firmware des Geräts.

| camera.ui Sensor | In Home Assistant |
|---|---|
| Kontakt, Belegung, Anwesenheit, Rauch, Wasser, Glasbruch, Gas, Kohlenmonoxid, Hitze, Kälte, Vibration, Sabotage, Problem, Strom, Türklingel | `binary_sensor` |
| Temperatur, Luftfeuchte, Batterie, CO₂, Helligkeit, Luftqualität | `sensor` |
| Taster, Zutrittsleser | `event` |
| Schalter, Steckdose | `switch` |
| Licht | `light`, mit Helligkeit, Farbtemperatur und Farbe, wenn das Licht sie unterstützt |
| Sirene, Gong | `siren` |
| Display | `text` |
| Schloss | `lock` |
| Garagentor, Abdeckung | `cover`, mit Position, Neigung und Anhalten, wenn sie sie hat |
| Ventil | `valve`, mit Position, wenn es eine hat |
| Ventilator | `fan`, mit Geschwindigkeit, Richtung und Schwenken, wenn er sie hat |
| Luftreiniger | `fan`, mit Geschwindigkeit, Filterlebensdauer und Filterwechsel, wenn er sie hat |
| Luftbefeuchter | `humidifier`, mit seinen Modi und der gemessenen Luftfeuchte, wenn er sie hat |
| Warmwasserbereiter | `water_heater`, mit seinen Modi |
| Saugroboter | `vacuum`, mit seinen Saugstufen, wenn er welche hat |
| Mähroboter | `lawn_mower` |
| Szene | `scene` |
| Thermostat | `climate`, mit Zielfeuchte, wenn er eine hat |
| Alarmanlage | `alarm_control_panel` |

Alle außer den `binary_sensor`-, `sensor`- und `event`-Entitäten lassen sich aus Home Assistant steuern, eine Alarmanlage und ein Thermostat in den Modi, die sie haben. Lautstärke, Töne, Display-Vorlagen, die Vorlagen eines Ventilators oder Luftreinigers sowie Vorlagen und Lüftermodus eines Thermostats kommen als eigene Number- und Select-Entitäten daneben, Automatik und Kindersicherung eines Luftreinigers und der Abwesenheitsmodus eines Warmwasserbereiters als Switches. Lautstärke, Töne, Display-Vorlagen und die Kindersicherung stehen auf der Geräteseite unter **Konfiguration**.

### Bereiche und Verfügbarkeit

Legt Home Assistant das Gerät einer Kamera oder eines Sensors mit Raum an, kommt es in den Bereich mit diesem Namen. Geräte, die es schon gibt, behalten ihren Bereich oder bleiben ohne. Der Raum **Standard** bleibt außen vor.

Entitäten sind nur verfügbar, solange sowohl camera.ui als auch die Kamera online sind. Die Entitäten eines Sensors brauchen camera.ui und das Gerät des Sensors, und die eigenen Sensoren einer Kamera gehen mit ihrer Kamera offline. Status und Privatsphäre-Modus sind die Ausnahmen: Sie folgen allein camera.ui, Status kann die Kamera so weiterhin als offline melden.

Schaltest du Discovery aus, MQTT aus oder änderst das Discovery- oder Topic-Präfix, entfernt camera.ui die angelegten Entitäten.

## Nächste Schritte

- **[Automationen](/de/automations/)** — auf eine eingehende MQTT-Nachricht reagieren oder als Aktion eine senden.
- **[Sensoren](/de/sensors/)** — die Sensoren, die auf den Sensor-Topics und in Home Assistant auftauchen, und die Freigabe, die das steuert.

[^detsensors]: Erkennungssensoren (Bewegung, Objekt, Audio, Gesicht, Kennzeichen und so weiter) bekommen keine eigene Entität. Sie speisen die Motion- und Erkennungs-Entitäten oben. Mediaplayer bekommen auch keine, Home Assistant hat keinen MQTT-Mediaplayer. Die [camera.ui-Integration](/de/home-assistant/integration) bringt sie hinein.
[^anon]: Wird Benutzername oder Passwort geleert, nimmt der eingebaute Broker jeden Client ohne Zugangsdaten an.
[^test]: Ein Test des eingebauten Brokers vor dem ersten Speichern meldet, dass der Broker nicht läuft.
