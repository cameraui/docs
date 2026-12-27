# Kamera hinzufügen

Es gibt zwei Wege, eine Kamera hinzuzufügen: camera.ui sie **entdecken** lassen, oder sie **manuell** mit ihrer Stream-URL hinzufügen. Beides startet auf der **Kameras**-Seite.

## Bevor du startest

- Die Kamera ist im selben Netzwerk wie dein Server.
- Aktiviere für die Netzwerk-Suche **ONVIF** in den Einstellungen der Kamera.
- Halte **Benutzername und Passwort** der Kamera bereit. Für das manuelle Hinzufügen außerdem ihre **RTSP-URL** (aus dem Handbuch oder der App der Kamera).

## Eine Kamera entdecken

Die Kameras-Seite listet Geräte, die **entdeckt** wurden und bereit zum Hinzufügen sind. Eine Kamera erscheint hier, wenn camera.uis eingebaute Suche sie in deinem Netzwerk findet (ONVIF und weitere Protokolle), oder wenn ein [Plugin](/de/plugins/), das Kameras verwaltet, eine meldet. Bereits hinzugefügte Kameras erscheinen unter **Verbundene Kameras**. Entdeckung und Hinzufügen sind Admin-Sache; andere Benutzer öffnen dieselbe **Kameras**-Seite als schlichte Liste und tippen sich zu jeder Kamera durch.

1. Öffne **Kameras**. Die Suche läuft automatisch. Erscheint eine Kamera nicht, wähle **Neu scannen**.
2. Wähle eine Kamera unter **Entdeckt**. Gib bei Bedarf **Benutzername** und **Passwort** ein (einige Kameras nutzen eine PIN) und wähle **Verbinden**.
3. **Kamera bestätigen** zeigt Schritt für Schritt, was camera.ui aus der Kamera gelesen hat: **Kamera** mit Name und Raum, [Betrieb](#betrieb), **Quellen** und [Plugins](#plugins). Passe sie bei Bedarf an, **Weiter** geht zum nächsten Schritt.
4. Wähle im letzten Schritt **Kamera hinzufügen**. Die Kamera wandert zu **Verbundene Kameras** und ihre Einstellungen öffnen sich.

Ein Plugin teilt camera.ui außerdem mit, ob eine Kamera mit Akku läuft, über eine Cloud streamt oder eine Klingel ist, und der Dialog startet damit.

**Ausblenden** im Menü eines Geräts blendet es aus, **… ausgeblendete Geräte anzeigen** holt es zurück. Die Punkte unten rechts wählen in beiden Listen aus, um mehrere hinzugefügte Kameras auf einmal zu entfernen oder mehrere entdeckte Geräte auszublenden.

<Shot src="/img/cameras/discovered-devices.png" alt="Kameras-Seite mit entdeckten Geräten" />
<Shot src="/img/cameras/connect-dialog.png" alt="Verbinden-Dialog mit Benutzername und Passwort" />

## Eine Kamera manuell hinzufügen

Für Kameras, die nicht entdeckt werden, oder um Streams selbst einzurichten, wähle **Kamera hinzufügen** auf der Kameras-Seite.

1. Gib der Kamera einen **Namen**, ändere bei Bedarf den **Raum** und wähle **Weiter**.
2. Prüfe [Betrieb](#betrieb) und wähle **Weiter**.
3. Richte unter **Quellen** mindestens einen Stream ein:
   - Wähle eine **Quellenrolle**: **Hohe Auflösung**, **Mittlere Auflösung** oder **Niedrige Auflösung** fürs Streaming, oder **Snapshot** für Standbilder. Mindestens eine Streaming-Rolle ist erforderlich.
   - Der **Quellenname** folgt der Rolle, zum Beispiel `main` für Hohe Auflösung und `sub` für Niedrige Auflösung. Du kannst ihn ändern.
   - Füge die vollständige Stream-**URL** samt Protokoll ein, zum Beispiel `rtsp://user:pass@192.168.1.50:554/stream`. camera.ui erkennt das Protokoll aus der URL und zeigt unter dem Feld **Erkanntes Protokoll** an. Über die **(i)**-Schaltfläche neben dem Feld bekommst du protokollspezifische Hilfe, mit **Kameraquelle testen** ein Vorschaubild.
4. Das **+** neben der URL gibt derselben Quelle eine weitere URL. Für eine zweite Quelle, zum Beispiel ein niedrig aufgelöster Stream fürs schnelle Scrubben, wähle **Weitere Quelle** unter den Quellen. Sie startet mit der nächsten freien Rolle.
5. Wähle **Weiter**, such die [Plugins](#plugins) aus und wähle **Kamera hinzufügen**. Die Einstellungen der Kamera öffnen sich.

Mit **Zurück** kommst du zum vorherigen Schritt.

::: tip
Das **NVR**-Plugin wird, sofern installiert und aktiviert, für jede neue Kamera automatisch aktiviert, egal ob du sie manuell hinzugefügt oder aus **Entdeckt** übernommen hast. Die Aufnahme startet dann von selbst, solange dein Abo noch einen freien Kamera-Platz hat. Modus und Aufnahme kannst du pro Kamera ändern oder abschalten, siehe [Aufnahme](/de/recording/).
:::

<Shot src="/img/cameras/add-camera-dialog.png" alt="Kamera-hinzufügen-Dialog mit Quellen und Rollen" />

### Quellen und Rollen

Eine Kamera kann mehrere **Quellen** haben, jede mit einer **Rolle**:

- **Hohe / Mittlere / Niedrige Auflösung** sind Streaming-Stufen. camera.ui nutzt die passende für die jeweilige Situation, etwa einen niedrig aufgelösten Stream im Multi-Kamera-Raster und einen hoch aufgelösten im Vollbild.
- **Snapshot** liefert Standbilder.

Eine Quelle genügt; ein niedriger aufgelöster Stream entlastet Raster und Wiedergabe. Jede Quelle braucht innerhalb der Kamera einen eigenen Namen; ein bereits vergebener wird mit einem Hinweis unter dem Feld abgelehnt. Ist eine Quelle gespeichert, steht ihr Name fest.

### Quellen-Optionen

Der Dialog zeigt pro Quelle **Audiospur** und bei mehreren Quellen **Für Snapshot verwenden**. **Streams bereithalten** unter [Betrieb](#betrieb) schaltet Hot-Modus und Vorladen für alle Quellen. Die übrigen Optionen findest du in den Einstellungen der Kamera unter **Quellen**.

- **Für Snapshot verwenden.** Die Snapshots der Kamera kommen von dieser Quelle: die Karten, Home Assistant, HomeKit, Automationen und die API. Eine Quelle mit der Rolle **Snapshot** geht immer vor. Ohne beides kommen sie vom Stream mit der niedrigsten Auflösung, schalte es also für den Hauptstream ein, wenn du schärfere willst.
- **Hot-Modus.** Hält die Verbindung zur Kamera dauerhaft aktiv, sodass es beim Öffnen eines Streams keine Reconnect-Verzögerung gibt.
- **Vorladen.** Lädt den Stream vor, sodass die Kamera-Ansicht mit minimaler Verzögerung öffnet.
- **Audiospur.** Ausgeschaltet wird die Audiospur dieser Quelle entfernt. Standardmäßig an.
- **Gegensprechen.** Ausgeschaltet wird der Rücksprechkanal dieser Quelle entfernt, camera.ui fordert ihn bei der Kamera gar nicht erst an. Standardmäßig an.
- **Stream-Timeout.** Sekunden ohne Video, bevor der Stream neu verbunden wird. Leer sind es 5 Sekunden bei einer selbst eingetragenen Kamera und 60 bei einer Quelle aus einem Plugin, weil das Plugin seine Kamera ohnehin überwacht.
- **Verbindungs-Timeout.** Sekunden, die die Kamera für jeden Verbindungsschritt bekommt. Für langsam aufwachende Kameras erhöhen, etwa ein Batteriemodell. Leer bedeutet 5.

Mit aktivem Hot-Modus und Vorladen öffnet ein Stream nahezu sofort, egal ob die Kamera H.264 oder H.265 nutzt.

## Betrieb

**Stromversorgung** (**Netz** oder **Akku**) und **Verbindung** (**Lokal** oder **Cloud**) legen fest, wie die Kamera läuft. Eine Stream-URL eines Cloud-Dienstes stellt **Verbindung** auf **Cloud**.

| | Netz, lokal | Akku | Cloud |
|---|---|---|---|
| Aktivitätsmodus | Immer an | Standby | Standby |
| Neues Bild | Regelmäßig | Nur auf Anfrage | Beim Ansehen |
| Aufnahmemodus | Durchgehend | Ad-hoc | Ad-hoc |
| Streams bereithalten | an | aus | aus |

Eine Akku-Kamera, die über eine Cloud streamt, bekommt die Akku-Werte. Jeder Wert lässt sich im Dialog und später in den Einstellungen der Kamera ändern. **Streams bereithalten** schaltet Hot-Modus und Vorladen für alle Quellen.

## Plugins

Der letzte Schritt listet die aktivierten Plugins, die mit der Kamera arbeiten können. Gibt es keine, entfällt er.

- **Erkennung** ist vorausgewählt, je ein Plugin für Bewegung, Objekte und Geräusche. Sind mehrere für dieselbe Aufgabe installiert, ist es das, das die meisten deiner Kameras nutzen. Was das Plugin der Kamera schon selbst erkennt, bleibt aus.
- **ONVIF**, **Home Assistant** und Hubs wie **HomeKit** bleiben aus, bis du sie einschaltest. ONVIF braucht danach in seinen Einstellungen noch Adresse und Zugangsdaten der Kamera.

Ändern kannst du die Auswahl später in den Einstellungen der Kamera unter **Plugins → Mehr**, siehe [Sensoren einrichten](/de/sensors/setup).

## Verbindungs-Protokolle

**RTSP** funktioniert mit nahezu jeder IP-Kamera und ist die übliche Wahl, während **ONVIF** die Suche antreibt. Die Protokoll-Liste deckt außerdem bestimmte Marken und Systeme ab, von denen sich einige direkt verbinden und andere über ein [Plugin](/de/plugins/). Die vollständige Liste findest du unter [Verbindungs-Protokolle](/de/cameras/protocols).[^cloud]

[^cloud]: Kameras, die von einer Hersteller-Cloud abhängen (etwa Ring oder Nest), lassen sich verbinden, entweder direkt oder über ein Plugin, sind aber **nicht empfehlenswert** und **nicht durch den Support abgedeckt**. Nutze lokale RTSP-/ONVIF-Kameras für ein zuverlässiges Erlebnis.
