---
title: Streaming
---

# Streaming

**Einstellungen → Streaming** (nur Admins) legt fest, was die Streaming-Engine anderen Apps anbietet: die API, die Kamerastreams über RTSP, den ONVIF-Server, den RTMP-Server, WebRTC für die Live-Ansicht und den HomeKit-Port. Die meisten Änderungen gelten, während alles weiterläuft. Ein neuer RTSP- oder WebRTC-Port und jede Änderung an der API starten die Streaming-Engine neu, die Seite fragt vorher, und Live-Ansichten und Aufnahmen setzen ein paar Sekunden aus. Läuft Docker ohne Host-Netzwerk, gib einen geänderten Port auch dort frei.

## API

Andere Apps holen die Kamerastreams direkt über die API der Streaming-Engine, etwa als HLS, standardmäßig auf Port 2000.[^desktop]

- **Im Netzwerk erreichbar.** Öffnet die API für andere Geräte. Sonst erreicht nur camera.ui selbst sie. Läuft Docker ohne Host-Netzwerk, gib den Port auch dort frei.
- **Adresse.** Womit die URLs der Apps beginnen. Für HLS hängen sie `/api/stream.m3u8?src=` und den Namen eines Streams an, wie in dessen RTSP-URL.
- **Benutzername** und **Passwort.** Die Anmeldung, mit der Apps auf die API zugreifen.

Über die API lassen sich auch die Einstellungen der Streaming-Engine ändern. Solange sie erreichbar ist, kann jeder in deinem Netzwerk sie nutzen, der die Anmeldung kennt, und ohne Anmeldung jeder.

## RTSP

Andere Apps holen sich jeden Kamerastream über RTSP, standardmäßig auf Port 2001. Die Einstellungen einer Kamera zeigen unter **Streaming** die RTSP-URL jedes ihrer Streams.

- **Benutzername** und **Passwort.** Die Anmeldung, mit der andere Apps die Streams holen. Eine neue Installation startet mit dem Benutzernamen `cameraui` und einem zufälligen Passwort. Eine Installation, die noch `admin` und `admin` nutzte, bekommt beim Update ein zufälliges Passwort und behält den Benutzernamen. Apps mit der alten Anmeldung brauchen die neue.
- **Standard-Query.** Was eine App bekommt, wenn ihre RTSP-URL nichts anderes verlangt: standardmäßig **Video und Ton**. Die übrigen Optionen beschränken das auf das Video oder auf MP4-Codecs oder erweitern es auf alle Tonspuren oder alle Spuren. **Eigene Query** nimmt jede Query, die die Streaming-Engine versteht.

## ONVIF

**ONVIF-Server** startet das ONVIF-Gerät mit allen Kameras, standardmäßig auf Port 2005, und **Adresse** zeigt, was andere Apps eintragen. Ein eigenes Gerät bekommt eine Kamera in ihren Einstellungen unter **Streaming**. Siehe [ONVIF-Export](/de/cameras/onvif-export).

## RTMP

**RTMP-Server** startet den RTMP-Server, standardmäßig auf Port 2003. Apps senden RTMP-Streams an camera.ui oder holen Kamerastreams von dort ab, mit der **Adresse** und dahinter dem Namen eines Streams, wie in dessen RTSP-URL. Der RTMP-Server hat keine Anmeldung: Solange er läuft, kann jeder in deinem Netzwerk die Kamerastreams abholen und eigene senden. Die Einstellungen einer Kamera zeigen unter **Streaming** die Adressen ihrer Streams, und ihre Streams bleiben dem RTMP-Server fern, wenn du dort **RTMP** ausschaltest.

## WebRTC

**Port** ist der Port, über den die Live-Ansicht per WebRTC verbindet, standardmäßig 2004. **Adressen** ergänzt Adressen mit Port, die die Apps zusätzlich probieren, etwa einen Hostnamen oder eine zweite IP. `stun:2004` ergänzt die öffentliche Adresse des Servers. **Relay über cameraui.com** und die **STUN-Server** und **TURN-Server** derselben Karte erklärt [Remote-Zugriff](/de/remote/#webrtc).

## Weitere Ports

**SRTP (HomeKit)** trägt das Video des [HomeKit](/de/plugins/homekit)-Plugins, standardmäßig Port 2002. Der Port muss auf dem Rechner frei sein.

## Erweitert

**go2rtc.yaml bearbeiten** öffnet die Datei der Streaming-Engine für alles, was die Seite nicht abdeckt. Das Speichern fragt vorher und startet die Streaming-Engine neu, wenn eine Änderung es braucht. camera.ui schreibt die Kamerastreams und die ONVIF-Kameraliste selbst in die Datei, Änderungen dort bleiben nicht.

[^desktop]: Die Desktop-App zählt zu jedem Standardport 100 dazu, RTSP liegt dort also auf 2101, WebRTC auf 2104 und so weiter.
