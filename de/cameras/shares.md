---
title: Freigaben
---

# Freigaben

Eine Freigabe lässt jemanden den Live-Stream einer einzelnen Kamera ohne camera.ui-Konto ansehen, über einen Link und einen Zugangscode. Freigaben zu erstellen und zu verwalten ist Admins vorbehalten.

## Eine Freigabe erstellen

Wähle an einer Kamera **Kamera teilen** im Punkte-Menü der Player-Werkzeugleiste und lege fest:

- **Quelle.** Welche Stream-Qualität geteilt wird (hohe, mittlere oder niedrige Auflösung).
- **Gültig für.** Wie lange der Link gültig bleibt.
- **Max. Zuschauer.** Wie viele Personen gleichzeitig zusehen können. **Unbegrenzt** endet bei 50.
- **Bezeichnung.** Ein optionaler Name, um die Freigabe später wiederzuerkennen.
- **TURN-Server mitgeben.** Erscheint mit eingerichtetem [TURN-Server](/de/remote/#webrtc). Der Browser des Zuschauers nutzt ihn dann ebenfalls, das hilft in Netzen, die direkte Verbindungen blockieren. Zuschauer erhalten sein Passwort und behalten es, auch wenn die Freigabe endet.

Wähle **Erstellen**. camera.ui gibt dir einen **Share-Link** und einen **Zugangscode**. Der Zugangscode wird nur einmal angezeigt, kopiere ihn also vor dem Schließen.

Die Zuschauer-Seite startet ohne Ton. Die Person kann ihn einschalten und bei Kameras mit Gegensprechen über den Mikrofon-Button zurücksprechen.

Im Hintergrund stoppt die Zuschauer-Seite den Stream und startet ihn bei der Rückkehr neu, außer er läuft im Bild-in-Bild. Nach einem Verbindungsabbruch verbindet sie sich von selbst neu. Wer über dem Limit von **Max. Zuschauer** liegt, sieht **Maximale Anzahl an Zuschauern erreicht**, und die Seite versucht es weiter, bis ein Platz frei wird.

::: tip Erfordert camera.ui Cloud
Teilen setzt voraus, dass dein Server mit **camera.ui Cloud** verbunden ([Einstellungen → Fernzugriff](/de/remote/cloud)) und online ist. Die Cloud hostet den Link und hilft dem Zuschauer, deinen Server zu finden. Das Video läuft **Ende-zu-Ende-verschlüsselt** zwischen Zuschauer und deinem Server, direkt oder, mit eingeschaltetem [Relay](/de/remote/#webrtc) und ohne direkten Weg, über das Relay.
:::

<Shot src="/img/cameras/share-dialog.png" alt="Freigabe-Dialog mit Link und Zugangscode" />

## Freigaben verwalten

Der **Freigaben**-Tab einer Kamera listet ihre aktiven Share-Links: Bezeichnung, geteilte Quelle, Erstellzeitpunkt, Ablauf und wie viele Zuschauer gerade zusehen, gemessen am Limit. Der Link lässt sich erneut kopieren, der Zugangscode nicht mehr abrufen. Wähle **Widerrufen**, um eine Freigabe sofort zu beenden: Wer gerade zusieht, wird getrennt und sieht **Dieser Share-Link ist abgelaufen**. Eine abgelaufene Freigabe endet genauso.
