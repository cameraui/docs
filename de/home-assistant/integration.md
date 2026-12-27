---
title: Integration
---

# Home Assistant Integration

Die **camera.ui Integration** verbindet einen bestehenden camera.ui Server mit Home Assistant. Deine Kameras, ihre Sensoren, Bewegungs- und Objekterkennung, PTZ-Steuerung und die komplette camera.ui Oberfläche erscheinen direkt in Home Assistant.

Sie spricht den Server direkt über dein lokales Netzwerk an, Ereignisse kommen per Push, ohne MQTT-Broker. Die Domain der Integration ist `cameraui`. Um camera.ui selbst in Home Assistant OS laufen zu lassen, siehe die Seite [App](/de/home-assistant/app).

## Installation

Die Integration braucht Home Assistant 2026.3 oder neuer. [Dieser Link](https://my.home-assistant.io/redirect/hacs_repository/?owner=cameraui&repository=homeassistant-integration&category=integration) öffnet sie in deinem Home Assistant. Ohne den Link suchst du unter **Einstellungen → Marketplace** nach **camera.ui** und installierst sie.

Ohne Marketplace (Home Assistant vor 2026.11) findest du **camera.ui** in [HACS](https://hacs.xyz). Lade die Integration dort herunter und starte Home Assistant neu.

## Verbinden

### Erkennung

camera.ui kündigt sich im lokalen Netz über mDNS an (`_camera-ui._tcp.local.`), außer **Im Netzwerk auffindbar** ist unter **Einstellungen → [System](/de/admin/system#server)** aus. Sobald Home Assistant den Server sieht, erscheint unter **Einstellungen → Geräte & Dienste** eine **camera.ui gefunden**-Karte. Öffne sie und gib deinen API-Token ein, Host und Port kommen aus der Erkennung.

<Shot src="/img/home-assistant/discovery-card.png" alt="Die gefundene camera.ui-Karte in Home Assistant" />

### Manuelle Einrichtung

Wenn die Erkennung den Server nicht erreicht (zum Beispiel in einem anderen Subnetz), füge ihn von Hand hinzu:

1. Gehe zu **Einstellungen → Geräte & Dienste → Integration hinzufügen** und suche nach **camera.ui**.
2. Gib **Host**, **Port** (Standard `3443`) und deinen **API-Token** ein.

### API-Token

Beide Wege brauchen einen [API-Token](/de/admin/security#api-tokens). Erstelle einen in camera.ui unter **Einstellungen → Konto → API-Tokens**.

Nimm den Token eines **Admin-Kontos**: Sensoren und PTZ aus Home Assistant zu steuern braucht Admin-Rechte. Mit einem Viewer-Token erscheinen die Entitäten zwar, ihre Befehle werden aber abgelehnt.

Die Einrichtung prüft den Token gegen den Server: ein abgelehnter Token ergibt einen Authentifizierungsfehler, ein unerreichbarer Server einen Verbindungsfehler.[^ssl]

[^ssl]: Der Server wird über HTTPS erreicht. Die Integration prüft das Zertifikat nicht, ein selbstsigniertes camera.ui Zertifikat funktioniert also ohne zusätzliche Einrichtung.

## Was du bekommst

Die Integration legt **ein Home Assistant Gerät pro Kamera** an und hält die Liste aktuell. Sie liest die Kameraliste alle 60 Sekunden neu, und eine Kamera, die du in camera.ui entfernst, wird automatisch aus Home Assistant entfernt.

Legt Home Assistant das Gerät einer Kamera oder eines Sensors mit Raum an, kommt es in den Bereich mit diesem Namen, den Home Assistant bei Bedarf anlegt. Geräte, die es schon gibt, behalten ihren Bereich oder bleiben ohne. Der Raum **Standard** bleibt außen vor.

### Kameras

Jedes Kameragerät trägt eine **Kamera-Entität**, die live streamt und Snapshots liefert. Das Gerät ist mit dem Hersteller `camera.ui` gekennzeichnet und verlinkt zurück auf die Weboberfläche des Servers.

Mit einem Admin-Token bekommt das Gerät zusätzlich einen Schalter **Privatsphäre-Modus** für den [Privatsphäre-Modus](/de/cameras/privacy-mode) der Kamera. Solange er an ist, zeigt die Kamera-Entität das Privatsphäre-Bild und bietet keinen Stream an. Eine deaktivierte Kamera bietet ebenfalls keinen Stream an.

<Shot src="/img/home-assistant/device-page.png" alt="Ein camera.ui-Gerät in Home Assistant mit seinen Sensoren" />

### Sensoren

Jeder Sensor, den du mit dem Schalter **Sensor freigeben** auf der [Sensoren-Seite](/de/sensors/setup#die-sensoren-seite) freigibst, wird in Home Assistant gespiegelt, egal ob er zu einer Kamera gehört oder nicht. Kamera-Hardware (das eigene Spotlight, die Sirene oder die Batterie einer Kamera) hat keinen Schalter: Sie folgt immer ihrer Kamera und landet am Gerät der Kamera. Die Sensoren eines [Geräts](/de/sensors/#geräte) teilen sich ein Home-Assistant-Gerät mit dessen Name, Hersteller, Modell und Firmware. Jeder andere Sensor wird ein eigenes Gerät und hängt unter seiner Kamera, wenn er genau einer zugewiesen ist.

| camera.ui Sensor | Plattform | Aus Home Assistant |
|---|---|---|
| Binär / Kontakt | `binary_sensor` | Nur lesen |
| Messwert | `sensor` | Nur lesen |
| Schalter | `switch` | An, aus |
| Licht | `light` | An, aus; Helligkeit, Weißton und Farbe, wenn es sie hat |
| Sirene, Gong | `siren` | An, aus |
| Schloss | `lock` | Ver- und entriegeln |
| Garagentor, Abdeckung | `cover` | Öffnen, schließen; anhalten, Position und Neigung, wo es das kann |
| Thermostat | `climate` | Modus, Zieltemperatur oder Bereich; Zielfeuchte, wenn er eine hat |
| Ventilator, Luftreiniger | `fan` | An, aus; Geschwindigkeit, Richtung und Oszillation, wo er das kann |
| Luftbefeuchter | `humidifier` | An, aus, Zielfeuchte, Modi |
| Warmwasserbereiter | `water_heater` | Modus, Zieltemperatur |
| Saugroboter | `vacuum` | Starten, pausieren, stoppen, in die Station fahren, piepen zum Finden, Punktreinigung, Saugstärke |
| Mähroboter | `lawn_mower` | Starten, pausieren, in die Station fahren |
| Mediaplayer | `media_player` | Abspielen, pausieren, stoppen, springen, an, aus, Lautstärke, stumm, Quelle |
| Ventil | `valve` | Öffnen, schließen; Position, wo es das kann |
| Szene | `scene` | Ausführen |
| Alarmanlage | `alarm_control_panel` | Home, Away oder Night aktivieren, deaktivieren |
| Taster, Zutritt | `event` | Feuert bei jedem Tastendruck (single, double oder long) und jedem Zutrittsversuch (granted oder denied), mit Methode und Person als Attribute |
| Display | `text` | Zeigt seine Nachricht auf dem Display |

Roboter, Mediaplayer und Alarmanlagen bieten nur die Befehle und Modi, die das Gerät hat.

Die Einstellungen eines Sensors liegen neben seiner Haupt-Entität. Lautstärke, der Ton eines Gongs, die Vorlagen eines Displays und die Kindersicherung eines Luftreinigers stehen auf der Geräteseite unter **Konfiguration**.

| Einstellung | Entität |
|---|---|
| Lautstärke einer Sirene oder eines Gongs | `number` |
| Ton eines Gongs, Vorlagen eines Displays, Ventilators oder Luftreinigers, Vorlagen und Lüftermodus eines Thermostats | `select` |
| Automatik und Kindersicherung eines Luftreinigers, Abwesenheitsmodus eines Warmwasserbereiters | `switch` |
| Jeder Messwert eines Luftqualitätssensors, Filterlebensdauer eines Luftreinigers | `sensor` |
| Fälliger Filterwechsel | `binary_sensor` |

Fügst du in camera.ui einen Sensor hinzu, benennst ihn um, weist ihn neu zu, gibst ihn frei oder löschst ihn, folgt die passende Home Assistant Entität live, ohne Neustart. Ein Sensor zeigt sich als nicht verfügbar, solange sein Plugin gestoppt ist, sein Gerät nicht erreichbar ist oder, bei einem eigenen Sensor einer Kamera, die Kamera offline ist.

### Bewegungs- und Objekterkennung

Jede Kamera bekommt einen **motion**-Binärsensor. Er ist an, solange camera.ui Bewegung im Bild erkennt, wie der Bewegungssensor der Kamera.

Kameras mit Objekterkennung bekommen zusätzlich je einen Binärsensor für **person**, **vehicle** und **animal**. Jeder ist an, solange camera.ui das Objekt im Bild verfolgt, und geht aus, sobald es das Bild verlassen hat. Mit [Stehende Objekte ignorieren](/de/detection/events-and-detections#unbewegte-objekte) gilt ein Objekt, das eine Weile stillhält, ebenfalls als weg. Bei einer Kamera, die Objekte selbst erkennt, bleibt der Sensor an, solange die Kamera sie meldet.[^objectclass]

Mit camera.ui vor 2.6.1 bleiben Bewegungs- und Objektsensoren an, bis die ganze Erkennung endet.

Bricht die Verbindung zu camera.ui ab, werden die Entitäten nicht verfügbar. Steht sie wieder, läuft eine noch aktive Erkennung ohne zweites `start` weiter. Eine, die in der Zwischenzeit geendet hat, endet dann: Bewegungs- und Objektsensoren gehen aus, Erkennungssensoren leeren sich und `cameraui_event` feuert `end`.

[^objectclass]: Der Bewegungssensor hat die Geräteklasse `motion`, die Objektsensoren haben `occupancy`. Eine eigene Geräteklasse pro Objekt gibt es nicht.

### Erkennungssensoren

Kameras mit dem passenden Detektor bekommen Wert-Sensoren für **face**, **license plate** und **classification**. Der Wert des Sensors sind die erkannten Labels, die rohen Erkennungen liegen in seinen Attributen.

### Updates

Home Assistant bekommt außerdem **Update-Entitäten** für den camera.ui-Server und seine Plugins, die sich aus der Updates-Liste von Home Assistant installieren lassen. Mit der Sicherungs-Option im Update-Dialog schreibt camera.ui zuerst ein [Backup](/de/admin/backup) und bricht das Update ab, wenn das schiefgeht. Ein Server-Update, nach dem sich ein [Worker](/de/admin/workers) nicht mehr verbinden würde, bricht mit dem Namen des Workers ab: Aktualisiere zuerst diesen Worker oder starte das Update auf der Updates-Seite von camera.ui und bestätige es dort ([Aktualisieren](/de/install/updating)). Ist **Updates aus Home Assistant erlauben** in den Optionen der Integration aus, bleiben die Updates sichtbar, aber ohne Installieren-Knopf.

### Assistent-Verbrauch

Mit einem Admin-Token bekommt das Gerät **camera.ui** außerdem **Assistent-Kosten diesen Monat** und **Assistent-Tokens diesen Monat**: den [Verbrauch des Assistenten](/de/admin/assistant-setup#nachdenken-kosten-und-grenzen) aller Benutzer und Plugins, die Kosten als Schätzung von camera.ui in US-Dollar. Beide beginnen am Monatsanfang (UTC) und nach **Zurücksetzen** in camera.ui wieder bei 0. Die Statistik von Home Assistant führt die laufende Summe weiter, eine Statistik-Karte zeigt also die Kosten für jeden Zeitraum, zum Beispiel seit deiner letzten Aufladung. Ist der Assistent aus, wenn die Sensoren angelegt werden, sind sie deaktiviert: Aktiviere sie auf der Geräteseite.

## PTZ

Schwenken, Neigen und Zoomen wird als **Dienst** bereitgestellt, `cameraui.ptz`, nicht als Entität. Wähle eine oder mehrere Kamera-Entitäten als Ziel und eine Aktion:

- **continuous.** Mit fester Geschwindigkeit bewegen, bis gestoppt wird, `pan`, `tilt` und `zoom` sind dabei Geschwindigkeiten.
- **stop.** Eine laufende Bewegung stoppen.
- **move.** Um einen relativen Schritt bewegen.
- **absolute.** Zu einer absoluten Position fahren.
- **home.** Zur Home-Position zurückkehren.
- **preset.** Ein gespeichertes Preset per Name aufrufen.

Die Felder `pan`, `tilt` und `zoom` reichen von `-1` bis `1`. Die Aktion `preset` braucht einen Preset-Namen. Hat keine der Zielkameras PTZ, meldet der Dienst einen Fehler.

```yaml
action:
  - service: cameraui.ptz
    target:
      entity_id: camera.driveway
    data:
      action: preset
      preset: gate
```

## Automatisierungen

### Geräte-Trigger

Jedes Kameragerät bietet drei Trigger im Automatisierungs-Editor, passend zu den Zuständen `start`, `end` und `recognized` des [Event-Bus](#der-event-bus):

- **Erkennung gestartet.** Eine Erkennung hat an der Kamera begonnen.
- **Erkennung beendet.** Die Erkennung ist beendet.
- **Erkennung (Gesicht/Kennzeichen).** Ein Gesicht, Kennzeichen oder eine Klassifizierung wurde während einer Erkennung erkannt.

Für ein neues Objekt-Label während einer Erkennung (`object`) gibt es keinen Geräte-Trigger, nutze dafür den Event-Bus.

### Der Event-Bus

Die Integration feuert außerdem ein `cameraui_event` auf dem Home Assistant Event-Bus, mehrmals über den Verlauf einer Erkennung:

| `state` | Wann |
|---|---|
| `start` | Eine Erkennung beginnt. |
| `object` | Ein neues Objekt-Label taucht während der Erkennung auf. |
| `recognized` | Ein Gesicht, Kennzeichen oder eine Klassifizierung wird während der Erkennung erkannt. |
| `end` | Die Erkennung endet. |

Jedes Ereignis trägt diese Felder:

| Feld | Inhalt |
|---|---|
| `camera_id` | Die id der Kamera. |
| `camera_name` | Der Name der Kamera. |
| `state` | Einer der Werte oben. |
| `detection_types` | Die beteiligten Erkennungstypen. |
| `event_id` | Die id, die alle Ereignisse einer Erkennung teilen. |
| `labels` | Gesehene Objekt-Labels. |
| `faces` | Erkannte Gesichter. |
| `plates` | Erkannte Kennzeichen. |
| `classifications` | Weitere erkannte Attribute. |
| `attributes` | Die vollständige rohe Attributliste. |

Filtere auf `state`, um auf einen bestimmten Punkt im Verlauf zu reagieren:

```yaml
automation:
  - alias: Notify on recognized face
    trigger:
      - platform: event
        event_type: cameraui_event
        event_data:
          state: recognized
    action:
      - service: notify.mobile_app
        data:
          message: >-
            {{ trigger.event.data.faces | join(', ') }}
            seen at {{ trigger.event.data.camera_name }}
```

```yaml
automation:
  - alias: Turn on light when a person appears
    trigger:
      - platform: event
        event_type: cameraui_event
        event_data:
          state: object
    condition:
      - "{{ 'person' in trigger.event.data.labels }}"
    action:
      - service: light.turn_on
        target:
          entity_id: light.driveway
```

## Sidebar-Panel

Die Einrichtung fügt der Home Assistant Seitenleiste einen **camera.ui**-Eintrag hinzu, der die komplette camera.ui Oberfläche einbettet. Administratoren sehen ihn immer, angemeldet mit dem Token der Integration. Alle anderen sehen ihn nur, wenn in den Optionen der Integration **Karten und Panel** auf **Alle Home-Assistant-Benutzer** steht und dort ein **Viewer-Token** hinterlegt ist. Sie sind dann als camera.ui-Benutzer dieses Tokens angemeldet und teilen sich sein Konto, alles, was camera.ui pro Benutzer speichert, ist also für alle gleich.

## Dashboard-Karten

Vier Karten kommen mit der Integration und melden sich selbst an: eine Kamera, eine Camview-Ansicht, ein Streifen mit den letzten Ereignissen und ein Sensor. Ihre Optionen stehen unter [Dashboard-Karten](/de/home-assistant/card).

### Kartenzugriff

Die Option **Karten und Panel** der Integration legt fest, wer sie nutzen darf: standardmäßig **Nur Administratoren**, wahlweise **Alle Home-Assistant-Benutzer**. Die Karten erreichen camera.ui über Home Assistant mit dem Token der Integration, wer sie freigibt, gibt also jedem Home-Assistant-Benutzer das, was dieses Token sehen darf. **Viewer-Token** nimmt ein zweites camera.ui-Token für alle ohne Home-Assistant-Adminrechte, damit sie ein eingeschränktes camera.ui-Konto bekommen.

Alle Dashboards, die dasselbe Token nutzen, teilen sich dessen [Verbindungslimit](/de/admin/users#verbindungslimit). Bei vielen Wanddisplays gibt ein **Viewer-Token** den Benutzern ohne Adminrechte ein eigenes Limit.

## Aufnahmen im Medien-Browser

Ereignisse mit Aufnahme erscheinen im **Medien**-Browser von Home Assistant unter camera.ui: erst die Kameras, dazu ein Eintrag **Alle Kameras**, dann die Tage, dann die Ereignisse selbst, jedes mit Vorschaubild und benannt nach Uhrzeit und Erkanntem. Ein Klick spielt den Clip ab, und zwar schon während der Export noch läuft. Jeder Eintrag lässt sich per `media_player.play_media` auf einen Fernseher oder Lautsprecher schicken.

<Shot src="/img/home-assistant/media-browser.png" alt="Der Medien-Browser mit den Ereignissen eines Tages und Vorschaubildern" />

**Clip-Qualität** in den Optionen bestimmt, was diese Clips nutzen: den Sub-Stream, klein und schnell, oder den Haupt-Stream in voller Qualität.

## Nächste Schritte

- **[App](/de/home-assistant/app)** — camera.ui selbst als Home Assistant OS App betreiben.
- **[Dashboard-Karten](/de/home-assistant/card)** — die Karten auf einem Dashboard konfigurieren.
- **[Sensoren](/de/sensors/setup)** — einer Kamera Sensoren zuweisen, damit sie Home Assistant erreichen.
