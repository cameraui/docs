---
title: Fehlerbehebung
---

# Fehlerbehebung

Die häufigsten Probleme und wo du nachsiehst. Die **[Logs](/de/admin/logs)** zeigen, was der Server tatsächlich tut.

## Eine Kamera verbindet sich nicht

- Prüfe die **[Quellen](/de/cameras/settings)** der Kamera. Der Tab **Quellen** zeigt für jeden Stream den Live-Status, die erkannten Codecs und die URL.
- Stelle sicher, dass **Stream-URL und Zugangsdaten** stimmen. Teste die RTSP-URL in einem Player wie VLC, um die Kamera selbst auszuschließen.
- Bestätige, dass die Kamera im **selben Netzwerk** wie der Server ist oder von ihm erreichbar.
- Prüfe bei Marken- oder Discovery-basierten Kameras das passende **[Protokoll](/de/cameras/protocols)** oder [Plugin](/de/plugins/).

## Live-Ansicht ist schwarz oder spielt nicht

- Ein roter Kreis oben rechts im Player heißt, die Live-Ansicht ist nicht verfügbar. Fahr mit der Maus darüber oder tippe darauf, dann siehst du den Grund, den die Streaming-Engine gemeldet hat.
- Prüfe den **Codec** der Quelle im Tab **Quellen**; sehr ungewöhnliche Codecs brauchen eventuell Transcoding.
- Probiere einen anderen **Streaming-Modus** in den [Interface-Einstellungen](/de/cameras/settings) der Kamera.
- Aktiviere **[Hot-Modus und Vorladen](/de/cameras/add-camera#quellen-optionen)** für die Quelle, für schnelleres, zuverlässigeres Öffnen.

## Erkennung löst nicht aus

- Stelle sicher, dass eine **Bewegungs-Engine** und, für Objekte, ein **[KI-Backend](/de/detection/ai-backends)** der Kamera zugewiesen sind. Siehe [Sensoren einrichten](/de/sensors/setup).
- Senke **Konfidenz** oder **Bewegungs-Empfindlichkeit** unter [Einstellungen → Erkennung](/de/cameras/settings), wenn Ereignisse verpasst werden.
- Prüfe, dass deine **[Zonen](/de/cameras/zones-and-masks)** den Bereich abdecken und dass der erwartete Typ auf einer davon steht.
- Denk an die **Kaskade**: Objekt-, Gesichts- und Kennzeichen-Erkennung laufen erst nach Bewegung oder einem anderen Trigger. Siehe [Erkennung](/de/detection/).

## OpenVINO findet die GPU auf Bare-Metal nicht

Das OpenVINO-Plugin loggt `libOpenCL.so.1: cannot open shared object file`, wenn dem Host Intels OpenCL-Runtime fehlt. Installiere sie mit `sudo apt install ocl-icd-libopencl1 intel-opencl-icd` und stelle sicher, dass der Service-User in den Gruppen `render` und `video` ist. Siehe [Linux → Hardware-Beschleunigung](/de/install/linux#hardware-beschleunigung).

## Keine Benachrichtigungen

- Prüfe die **[Benachrichtigungseinstellungen](/de/notifications/)** auf dem Gerät: Hauptschalter, Ruhezeiten und ob das Gerät registriert ist.
- Prüfe die Benachrichtigungseinstellungen der **Kamera**: welche Objekte, Geräusche und Sensoren sie meldet.
- Für **Push aufs Handy** brauchst du die native [Mobile-App](/de/install/mobile), eingerichtete [camera.ui Cloud](/de/remote/cloud), den unter **Einstellungen → Aufnahmen** angemeldeten NVR und eingeschaltete Benachrichtigungen unter **Einstellungen → Benachrichtigungen**. Ein Browser nutzt stattdessen [Push im Browser](/de/notifications/#push-im-browser). Ist Push verstummt, zeigt die App meist einen Hinweis mit einem **Beheben**-Button, der das Handy wieder einrichtet. Eine veraltete App bekommt keinen Push: aktualisiere sie und öffne sie einmal. Siehe [Push aufs Handy bekommen](/de/notifications/#push-aufs-handy-bekommen).

## Aufnahme funktioniert nicht

- Aufnahmen brauchen ein **aktives Abo**. Siehe [Aufnahmen](/de/recording/).
- Bestätige, dass der **Aufnahmemodus** der Kamera gesetzt ist, Durchgehend oder Ereignis.
- Prüfe den **[Speicher](/de/recording/storage)**: eine volle Disk mit **Strict**-Retention pausiert die Aufnahme, bis du Platz freigibst. **Overwrite** pausiert erst, wenn andere Daten die Disk füllen und keine älteren Aufnahmen mehr zu löschen sind. Die Aufnahme pausiert auch, solange der Speicherpfad nicht erreichbar ist.
- Wenn **Einstellungen → Aufnahmen** warnt, dass das Speichervolumen klein ist, rotieren die Aufnahmen schnell weg. Entweder ist die Disk wirklich so klein, oder ein erwarteter Speicher-Mount wurde nie eingehängt: prüfe den Pfad unter **[Speicher](/de/recording/storage)**.

## Server remote nicht erreichbar

- Solange die App sich nicht verbinden kann, nennt sie den Grund, wenn sie ihn kennt, unter **Server nicht erreichbar** oder in der Leiste unten. **Die camera.ui Cloud findet deinen Server gerade nicht** heißt, der Server ist aus oder hat keine Internetverbindung. **Dieser Server öffnet sich nur zu Hause oder über VPN** heißt, es ist noch kein Fernzugriff eingerichtet.
- Öffne **[Einstellungen → Fernzugriff](/de/remote/)** und wähle den Info-Button neben dem **Verbindungsstatus**. Die **Verbindungsdetails** nennen die genutzte Adresse, was der Server sieht, und jede probierte Adresse mit Dauer und Fehlergrund. **Details kopieren** kopiert alles für einen Fehlerbericht.
- Bestätige, dass der Cloud-Zugriff **aktiviert** und der Server **registriert** ist, mit verbundenem Tunnel.
- Im [Cloud-Dashboard](/de/remote/cloud#das-cloud-dashboard) heißt **Cloud-Zugriff ist am Server ausgeschaltet**, dass der Schalter **Aktiviert** in der **Cloud**-Karte des Servers aus ist. **Zuletzt online** markiert einen Server, der die Cloud seitdem nicht mehr erreicht hat. Ist das ein übrig gebliebener Eintrag einer früheren Installation, entferne ihn und öffne den aktuellen.
- Nutze bei einer direkten Verbindung **Verbindung testen**, um zu prüfen, ob die Adresse erreichbar ist.
- Die Mobile-Apps brauchen [camera.ui Cloud](/de/remote/cloud), um von außerhalb deines Netzwerks zu verbinden.
- Hinter einem Login-Proxy wie Pangolin oder Authelia braucht ein Browser, der bei **Server nicht erreichbar** hängt, einmal gelöschte Websitedaten für camera.ui, siehe [Reverse-Proxy](/de/remote/reverse-proxy#hinter-einem-login-proxy).
- Verbindet die App über das Internet, obwohl du zuhause bist, schau in die Karte **Netzwerk** auf derselben Seite: Eine bei **Server-Adressen** fehlende IP oder eine **Lokale Adresse**, die nicht antwortet, schickt die App nach draußen.

## Ich komme nicht rein

Kennst du das Konto, aber nicht das Passwort, kann ein anderer Administrator unter **Einstellungen → [Benutzer](/de/admin/users)** ein neues setzen (Benutzermenü → **Bearbeiten**).

Das **Master**-Konto ist die Ausnahme: kein anderer Administrator kann es ändern. Zum Zurücksetzen legst du eine leere Datei namens `reset-password` im `volume`-Ordner von camera.ui an und startest camera.ui neu:

- **Docker.** `/data/volume` im Container, zum Beispiel `docker exec <container> touch /data/volume/reset-password`.
- **Proxmox.** Dasselbe im LXC: `pct exec <CTID> -- docker exec cameraui touch /data/volume/reset-password`.
- **Linux.** `~/.camera.ui/volume` des Service-Users.
- **Desktop-App.** Der Ordner unter [Wo deine Daten liegen](/de/install/desktop#wo-deine-daten-liegen).
- **Home-Assistant-App.** `/data/volume` in der App. Das Seitenleisten-Panel meldet ohne Passwort an, nur die direkte Adresse auf Port 3443 fragt danach.

Danach meldet sich der Master aus deinem eigenen Netz mit seinem Benutzernamen und dem Passwort `admin` an und muss sofort ein neues Passwort setzen. Seine Sitzungen sind abgemeldet und die Zwei-Faktor-Authentifizierung ist aus. Das Log nennt das Konto, die Datei löscht sich selbst.

## Diagnose starten

**Einstellungen → System → Diagnose** prüft System, Speicherplatz, Video-Hardware, Plugins, Worker, Kameras und WebRTC. Jeder Bereich zeigt, ob er bestanden ist. Bereiche mit einem Problem klappen von selbst auf und sagen, was du tun kannst. Der Test der Video-Hardware dekodiert, beschneidet und kodiert kurze Clips auf jedem Decoder des Rechners, macht damit einen Snapshot und findet so auch Treiber, die ein falsches Bild liefern.

In Docker, auf Proxmox und in Home Assistant prüft der Bericht auch den Container. Bei Docker und Proxmox nennt er Grafikkarten und KI-Beschleuniger, die der Host hat, der Container aber nicht bekommt, eine Image-Variante, die nicht zur Grafikkarte passt, und einen Datenordner ohne Volume.

**Gerät prüfen** unter **Wiedergabe, Ton und Mikrofon** testet den Browser oder die App, die du gerade nutzt: HTTPS, den Video-Decoder für Aufnahmen und Scrubbing, die Live-Ansicht ohne WebRTC, Ton und Mikrofon.

**Live-Ansicht testen** unter **Live-Ansicht über WebRTC** öffnet eine Kamera über WebRTC von dem Gerät, das du gerade nutzt. Der Test sagt, wie weit die Verbindung kommt und was du ändern kannst, und das Ergebnis steht im kopierten Bericht. Starte ihn auf dem Gerät und in dem Netz, in dem die Live-Ansicht nicht klappt, zum Beispiel auf dem Handy im Mobilfunk.

**Bericht kopieren** und **Herunterladen** geben dir den Bericht auf Englisch für eine Frage oder einen Fehlerbericht. Kameranamen, Adressen und Konten stehen nicht darin.

Startet camera.ui nicht oder kommst du nicht hinein, starte die Prüfung direkt auf dem Rechner:

```sh
cameraui diagnose
```

- **Docker.** `docker exec <container> cameraui diagnose`
- **Proxmox.** `pct exec <CTID> -- docker exec cameraui cameraui diagnose`
- **Home Assistant.** `docker exec $(docker ps -qf name=_camera_ui$) cameraui diagnose` in der App Advanced SSH & Web Terminal, mit ausgeschaltetem Schutzmodus

Ohne Anmeldung prüft sie den Rechner und die Video-Hardware. Mit `--username <admin>` oder einem API-Token eines Admins in `--token` bekommst du den ganzen Bericht des laufenden Servers, in Docker mit `docker exec -it`. `-o report.txt` schreibt ihn in eine Datei, `--json` gibt ihn als JSON aus. Der Exit-Code ist 1, wenn die Prüfung einen Fehler findet.

## Mehr Details bekommen

- Öffne die **[Logs](/de/admin/logs)** und filtere oder suche nach dem Problem. Du kannst das Log herunterladen, um es bei einer Anfrage um Hilfe zu teilen.
- Für tiefere Inspektion gibt das **Terminal** eine Shell auf dem Server.

## Immer noch hängen geblieben?

Frag die Community auf [Discord](https://discord.gg/bBGnGcbz8N) oder im [Reddit](https://www.reddit.com/r/cameraui/), oder öffne ein Issue auf [GitHub](https://github.com/cameraui/camera.ui). Füge den [Diagnosebericht](#diagnose-starten), deine Logs und die Schritte bei, die zum Problem geführt haben.
