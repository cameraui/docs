---
title: ONVIF-Export
---

# ONVIF-Export

camera.ui kann seine Kameras als ONVIF-Geräte an andere Apps weitergeben: an ein anderes NVR, einen ONVIF-Client oder die ONVIF-Integration von Home Assistant.[^h265] Der ONVIF-Server hält alle Kameras in einem Gerät, und jede Kamera kann zusätzlich ein eigenes Gerät bekommen. Snapshot-Quellen und deaktivierte Kameras bleiben außen vor.

## ONVIF-Server

Der ONVIF-Server ist standardmäßig aus. Schalte **ONVIF-Server** unter **Einstellungen → [Streaming](/de/admin/streaming)** ein und speichere. Füge in der anderen App eine ONVIF-Kamera mit der Adresse des camera.ui-Servers und Port 2005 hinzu. Will eine App die vollständige Adresse, nimmt sie die aus **Adresse**, `http://<server>:2005/onvif/device_service`.

Jede Kamera ist eine Videoquelle dieses Geräts, ihre Streams in hoher, mittlerer und niedriger Auflösung sind die Profile. Die Liste hält camera.ui selbst aktuell: Hinzufügen, Umbenennen, Deaktivieren oder Entfernen einer Kamera ändert sie ohne Neustart.

## Ein Gerät pro Kamera

Manche Apps nehmen ein ONVIF-Gerät als eine einzige Kamera und fügen vom Gerät mit allen Kameras nur eine hinzu. Gib einer solchen App jede Kamera als eigenes Gerät: Öffne in den Einstellungen der Kamera **Streaming**, schalte **ONVIF-Export** ein, trage einen freien **ONVIF-Port** ein und speichere. Füge die Kamera in der anderen App mit der **Adresse** unter dem Port hinzu, `<server>:<port>`.

Das Gerät einer Kamera hat nur deren Streams und läuft unabhängig davon, ob der ONVIF-Server an ist. Eine deaktivierte Kamera behält ihren Port und bekommt ihr Gerät zurück, sobald du sie wieder aktivierst.

## Suche

Solange ein Gerät läuft, antwortet camera.ui auf die ONVIF-Suche anderer Apps im Netz.[^docker] Manche Apps listen nur eine Kamera pro Server: Füge die übrigen mit ihrer Adresse hinzu.

## Anmeldung

Der ONVIF-Server fragt keine Anmeldung ab: Wer den Port erreicht, sieht die Namen aller Kameras. Lass die Ports deshalb nur im eigenen Netz erreichbar.

Das Video selbst läuft über RTSP und braucht **Benutzername** und **Passwort** aus der Karte **RTSP** unter **Einstellungen → Streaming**. Trage sie in der anderen App als Zugangsdaten der Kamera ein. Stehen dort noch `admin` und `admin`, ändere sie, bevor du den Export einschaltest. Was ein RTSP-Client ohne eigene Query bekommt, legt **Standard-Query** fest, Video und Ton, solange du es nicht änderst.

[^h265]: Die ONVIF-Integration von Home Assistant nimmt nur H.264-Streams und lässt die H.265-Profile einer Kamera weg.

[^docker]: In Docker braucht die Suche Host-Networking.
