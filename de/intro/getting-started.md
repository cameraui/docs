# Erste Schritte

Vom laufenden Server bis zur ersten Kamera. Ist der Server noch nicht installiert, beginne mit der [Installation](/de/install/).

## 1. camera.ui öffnen

camera.ui läuft über **HTTPS**. Wie du es öffnest, hängt von der Installationsart ab:

- **Desktop-App.** Sie öffnet sich beim Start automatisch (im Server-Modus startet sie den Server für dich).
- **Server** (Docker, Proxmox, Bare-Metal). Öffne `https://<server-ip>:3443` im Browser, oder `https://localhost:3443` auf derselben Maschine.

::: warning Zertifikatswarnung beim ersten Besuch
camera.ui nutzt ein **selbstsigniertes Zertifikat**, daher warnt der Browser beim ersten Besuch. Weiter geht es mit **Erweitert → Fortfahren**. Die Warnung verschwindet, wenn du das Zertifikat unter **Einstellungen → System → Zertifikat** installierst.
:::

<Shot src="/img/getting-started/cert-warning.png" alt="Browser-Zertifikatswarnung" />

## 2. Anmelden

Melde dich beim ersten Mal mit dem Standard-Konto an:

- **Benutzername:** `admin`
- **Passwort:** `admin`

Diese ersetzt du im nächsten Schritt. Das Standard-Passwort gilt nur aus deinem eigenen Netz (ein VPN wie Tailscale zählt dazu), mach diesen Schritt also von einem Gerät zu Hause aus.

## 3. Ersteinrichtung

Die erste Anmeldung öffnet einen Einrichtungs-Assistenten:

**Willkommen → Erscheinungsbild → Konto → Plugins → Fertig**

### Willkommen

- **Neue Installation.** Einen frischen Server einrichten.
- **Aus Backup wiederherstellen.** Ein Backup-Archiv einer anderen camera.ui-Installation hochladen. camera.ui zeigt, was es enthält, und stellt es nach deiner Bestätigung wieder her, siehe [Wiederherstellen](/de/admin/backup#wiederherstellen).
- **Von anderem Server.** Den Umzugscode des alten Servers eingeben und sein Backup direkt holen, siehe [Auf einen anderen Server umziehen](/de/admin/backup#auf-einen-anderen-server-umziehen).

### Erscheinungsbild

**Design** (hell, dunkel oder dem System folgen) und **Sprache**.

### Konto

Dein eigener Benutzername, Passwort und optional ein Avatar. Dieses Konto ersetzt das Standard-`admin` / `admin`.

::: tip Wähle ein starkes Passwort
Das ist ein Administrator-Konto. Verwende ein starkes, einzigartiges Passwort, besonders wenn du camera.ui von außerhalb deines Netzwerks erreichen willst.
:::

### Plugins

- **Welche Kameras hast du?** Wähle die Marken, jede hat ihr eigenes Plugin. **Andere Marke (ONVIF)** installiert das ONVIF-Plugin, das mit den meisten IP-Kameras funktioniert. Auch eine Marke, die nicht in der Liste steht, kann funktionieren, siehe [Verbindungsprotokolle](/de/cameras/protocols).
- **Was soll camera.ui erkennen?** Bewegung, Objekte und Gesichter sind schon an, Geräusche kannst du dazunehmen. Für Objekte nimmt camera.ui das KI-Plugin, das zu deiner Hardware passt.
- **Womit willst du camera.ui verbinden?** [HomeKit](/de/plugins/homekit) zeigt deine Kameras in Apples Home-App. **Home Assistant** [holt dessen Kameras und Sensoren herüber](/de/home-assistant/import). Damit camera.ui in Home Assistant erscheint, nimm die [Integration](/de/home-assistant/integration).
- **Weitere Plugins.** **Plugins auswählen** öffnet den Plugin-Store. Was du dort auswählst, wird mit installiert.

Die Plugins werden nach dem letzten Schritt im Hintergrund installiert, den Stand siehst du in der Seitenleiste unter **Plugins**. **Überspringen** installiert keines davon, dort kannst du jederzeit Plugins hinzufügen.

### Fertig

**Viel Spaß!** speichert und meldet dich ab. Melde dich dann mit dem **gerade festgelegten Benutzernamen und Passwort** wieder an.

## 4. Deine erste Kamera hinzufügen

Nach der Anmeldung landest du auf der **Startseite**. Wähle **Jetzt starten**, oder öffne **Kameras**.

Die **Kameras**-Seite durchsucht dein Netzwerk und listet gefundene Kameras unter **Entdeckt**. Wähle eine aus, gib Benutzername und Passwort ein, und sie ist hinzugefügt. Falls deine Kamera nicht gefunden wird, gib ihre Stream-Daten über **Kamera hinzufügen** manuell ein.

<Shot src="/img/getting-started/cameras-page.png" alt="Kameras-Seite mit entdeckten Kameras" />

Die vollständige Anleitung findest du unter **[Kamera hinzufügen](/de/cameras/add-camera)**.

## Zurechtfinden

Die Seitenleiste links ist nach Zweck gruppiert. Deine täglichen Seiten liegen oben. Eine Gruppe **Verwalten** hält Kameras, Sensoren, Gesichter, Automationen, Plugins und Instanzen. Eine Gruppe **System** fasst die Diagnose-Seiten und startet eingeklappt. Auf dem Handy erscheinen dieselben Gruppen im Menü.

Der **Stift** oben in der Seitenleiste startet den Bearbeiten-Modus: zieh Seiten an eine andere Stelle oder in eine andere Gruppe, blende Einstellungsseiten mit dem **Auge** aus und bestätige mit dem **Haken**. **Auf Standard zurücksetzen** stellt die ursprüngliche Anordnung wieder her. Die Anordnung wird mit deinem Konto gespeichert und folgt dir in jeden Browser und auf jedes Gerät.

<Shot src="/img/getting-started/sidebar-edit.png" alt="Die Seitenleiste im Bearbeiten-Modus, mit Gruppen und Ziehpunkten" />

Unter **Einstellungen → Erscheinungsbild** kannst du außerdem die Einstellungsseiten als eigene Gruppe in die Seitenleiste aufnehmen und wählen, welche Gruppen sich einklappen lassen.

Am Handy zeigt die Leiste unten Startseite, Kameras, Camview, Aufnahmen und das Menü. Unter **Einstellungen → Erscheinungsbild → Navigation** wählst du andere Seiten für die ersten vier Knöpfe. Das Menü bleibt rechts und listet alle Seiten.

Listen, Raster und Tabellen funktionieren auf jeder Seite gleich. Halte einen Eintrag am Handy oder Tablet gedrückt oder klick ihn am Computer mit rechts an, dann öffnet sich sein Menü. Die Punkte eines Eintrags öffnen es ebenso, am Handy von unten. Bei einer Aufnahme- oder Episoden-Karte spielt dabei über dem Menü eine größere Vorschau, ein Gespräch mit dem Assistenten zeigt dort seine letzte Antwort, eine Benachrichtigung ihr Bild und den ganzen Text. Bei einem Sensor oder einer Kamera in einer Tabelle erscheint mit dem Menü die Kachel oder ein Snapshot, am Computer auch beim Rechtsklick, und darunter, was die Zeile enthält. Jede andere Tabelle zeigt nur diese Werte, praktisch wenn die Tabelle breiter als der Bildschirm ist. Ein Klick auf einen Spaltentitel sortiert die Tabelle, und ein Kamera- oder Plugin-Name in einer Tabelle öffnet seine Seite. **Auswählen** im Menü, ein Strg-Klick (⌘-Klick am Mac) oder die Punkte unten rechts starten eine Auswahl. Eine Leiste unten zeigt dann die Anzahl und was du mit den gewählten Einträgen tun kannst, die übrigen Knöpfe treten zurück, bis sie zu ist. Esc beendet sie, Strg+A (⌘A) wählt alle und Entf löscht. Bearbeitest du eine Seite direkt, etwa die Startseite, Camview, den Grundriss oder eine Automation, speichert der Haken (**Fertig**), das Kreuz links in der Leiste (**Verwerfen**) verwirft deine Änderungen.

## Nächste Schritte

- **[Live-Ansicht](/de/cameras/live-view)** — Kameras live ansehen
- **[Aufnahmen (NVR)](/de/recording/)** — 24/7- oder Ereignis-Aufnahme aktivieren
- **[Erkennung & KI](/de/detection/)** — Bewegungs- und Objekterkennung hinzufügen
- **[Fernzugriff](/de/remote/)** und die **[Mobile-Apps](/de/install/mobile)** — deine Kameras von überall erreichen
