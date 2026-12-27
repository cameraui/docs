---
title: Dashboard-Karten
---

# Dashboard-Karten

Vier Karten bringen camera.ui auf ein Home-Assistant-Dashboard: eine Kamera, eine gespeicherte [Camview](/de/cameras/camview)-Ansicht, einen Streifen mit den letzten Ereignissen und einen Sensor. Ein Klick auf eine Kamera oder ein Ereignis öffnet den camera.ui-Dialog mit Livebild und Zeitleiste, direkt in Home Assistant.

Die Karten liefert dein camera.ui-Server aus, sie passen also immer zu der Version, die du fährst. Home Assistant hält eine Kopie vor, ein Dashboard baut sich also auch auf, während der Server weg ist.

<Shot src="/img/home-assistant/cards.png" alt="Ein Home-Assistant-Dashboard mit Ereignis-Streifen, drei Kamera-Karten und einer Camview-Ansicht" />

## Bevor du anfängst

Richte zuerst die [Integration](/de/home-assistant/integration) ein. Sie meldet die Karten an, sie erscheinen also in der Kartenauswahl, ohne dass du eine Ressource von Hand einträgst.

Wer sie nutzen darf, ist eine Option der Integration: standardmäßig **nur Administratoren**, wahlweise alle Home-Assistant-Benutzer. Siehe [Kartenzugriff](/de/home-assistant/integration#kartenzugriff).

## camera.ui Kamera

Eine Kamera, entweder als Snapshot-Kachel wie auf der Startseite oder als vollständiger Live-Player.

```yaml
type: custom:cameraui-card
entity: camera.front_door
mode: snapshot
click: popup
```

- **entity.** Pflicht. Eine camera.ui-Kamera-Entität.
- **mode.** `snapshot` (Standard) zeigt die Kachel mit ihrem sich auffrischenden Bild, `live` startet den Player im [Aktivitätsmodus](/de/cameras/live-view#aktivitätsmodus-immer-an-und-standby) der Kamera.
- **click.** Was ein Klick tut: `popup` (Standard) öffnet den camera.ui-Dialog, `ha` springt zur Kamera im Seitenleisten-Panel, `none` tut nichts. Auf einem Touchscreen zeigt bei `popup` und `ha` der erste Tipp die Steuerung, erst der nächste öffnet den Dialog oder das Panel.
- **title.** Überschreibt den Namen auf der Karte.
- **fit.** `contain` (Standard) zeigt das ganze Bild, `cover` füllt die Karte und schneidet ab.
- **controls** und **toolbar.** Schalten die Player-Steuerung oder die Leiste darüber ab.
- **detection_indicator.** Schaltet die Markierung ab, die aufleuchtet, während die Kamera etwas erkennt.

## camera.ui Ansicht

Eine Camview-Ansicht als Widget: die dort angeordneten Kameras, im selben Layout.

```yaml
type: custom:cameraui-view-card
view: Garten
```

- **view.** Der Name der Ansicht. Ohne ihn bittet die Karte dich, eine auszuwählen.
- **rearrange.** Auf `false` setzen, um den Anordnen-Button auszublenden, damit sich das Layout vom Dashboard aus nicht ändern lässt.
- **activity_mode.** `per-camera` (Standard) übernimmt den Modus, den die Ansicht in Camview hat, oder ohne den den eigenen [Aktivitätsmodus](/de/cameras/live-view#aktivitätsmodus-immer-an-und-standby) jeder Kamera. `always-on`, `activity` oder `standby` setzt einen Modus für die ganze Ansicht. Eine Kachel mit eigenem Modus oder auf Snapshots in der Ansicht behält das.

## camera.ui Ereignisse

Der Streifen mit den letzten Ereignissen und Vorschaubildern. Ein Klick öffnet das Ereignis.

```yaml
type: custom:cameraui-events-card
entities:
  - camera.front_door
  - camera.driveway
```

- **entities.** Begrenzt den Streifen auf diese Kameras. Ohne die Angabe zeigt er alle.

## camera.ui Sensor

Ein Sensor als seine [Karte](/de/sensors/controls#karten) von der Startseite, mit denselben Bedienelementen.

```yaml
type: custom:cameraui-sensor-card
sensor: 3f2b8c1e-7a4d-4e2f-9b6a-1c5d8e0f2a7b
size: auto
```

- **sensor.** Pflicht. Der Editor listet die Sensoren des Servers mit Name und Raum.
- **size.** `auto` (Standard) wählt die Darstellung nach der Größe der Karte in der Abschnittsansicht: eine Zeile ist eine kompakte Zeile, eine schmale Spalte ein Icon, ein Quadrat eine Kachel, breitere oder höhere Felder bekommen das Widget und ein großes Feld die große Ansicht. `mini`, `small`, `medium`, `widget` oder `large` behält eine Darstellung bei jeder Größe. In einer Masonry-Ansicht bleibt `auto` eine Zeile.

Benutzer ohne Admin-Rechte in camera.ui sehen die Karte ohne Bedienelemente.

## Glas-Look

Jede Karte hat im Editor die Option **Aussehen**. **Glas** macht die Karte durchscheinend, zeichnet den Hintergrund dahinter weich und gibt ihr einen leichten Schatten, im hellen wie im dunklen Theme.

```yaml
type: custom:cameraui-sensor-card
sensor: 3f2b8c1e-7a4d-4e2f-9b6a-1c5d8e0f2a7b
appearance: glass
```

- **appearance.** `default` behält die deckende Karte, `glass` schaltet den Look für diese Karte ein.

Am besten wirkt er auf einem Dashboard mit Bild oder Farbverlauf als Hintergrund. Den stellst du in Home Assistant in den Einstellungen der Ansicht oder über ein Theme ein.

## Nächste Schritte

- **[Home-Assistant-Integration](/de/home-assistant/integration)** — Entitäten, Automationen, Kartenzugriff und der Medien-Browser.
- **[Camview](/de/cameras/camview)** — die Ansichten bauen, die die Ansichtskarte zeigt.
- **[Steuerung & Status](/de/sensors/controls#karten)** — was die Sensorkarten tun.
