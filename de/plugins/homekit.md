---
title: HomeKit und HomeKit Secure Video
---

# HomeKit und HomeKit Secure Video

Das HomeKit-Plugin fügt deine Kameras und Sensoren zu **Apple Home** hinzu. Kameras streamen und zeichnen über die Home-App auf deinen Apple-Geräten auf; Sensoren erscheinen als Zubehör, das du dort sehen und steuern kannst.

<Shot src="/img/plugins/homekit-pairing.png" alt="HomeKit-Kamera-Einstellungen mit Kopplungs-QR-Code" />

## Was du brauchst

- **Eine Steuerzentrale.** Eine Apple-[Steuerzentrale](https://support.apple.com/de-de/102557) in deinem Zuhause. Ohne sie gibt es keinen Zugriff von unterwegs und kein HomeKit Secure Video.
- **Ein iCloud+-Abo für HomeKit Secure Video.** Das Abo legt fest, wie viele Kameras aufzeichnen: eine mit 50 GB, bis zu fünf mit 200 GB, beliebig viele ab 2 TB. Die Aufnahmen zählen nicht zu deinem iCloud-Speicher.
- **Ein iPhone oder iPad zum Hinzufügen der Kameras.** Anschauen geht auch auf Mac und Apple TV.

## Einrichtung

1. Installiere und aktiviere das **HomeKit**-Plugin.
2. Weise es den Kameras zu, die du in Home willst, im **Cameras**-Tab des Plugins oder über den [Plugins-Tab einer Kamera](/de/sensors/setup).
3. Öffne die **HomeKit-Einstellungen** einer Kamera. Jede Kamera wird einzeln zu Home hinzugefügt, mit eigenem **QR-Code** und **PIN**.
4. Wähle in der Apple-**Home**-App **Gerät hinzufügen** und scanne den QR-Code der Kamera, oder gib ihren PIN ein.

Sensoren teilen sich eine [Bridge](#die-bridge), und jeder [Fernseher](#fernseher-und-beamer) ist eigenes Zubehör. Sie werden genauso gekoppelt, mit den QR-Codes aus den [Einstellungen des Plugins](#bridge-und-fernseher).

Koppelst du auf dem Gerät, auf dem camera.ui offen ist, nimm in der Home-App **Weitere Optionen** und tippe den PIN ein.

**HomeKit Secure Video**-Aufnahmen funktionieren, sobald du sie in Home eingerichtet hast.

## Secure Video ab iOS 27

Kameras mit HEVC-Hauptstream (H.265) nutzen Apples neuere Secure-Video-Dienste. Live-Ansicht zu Hause und unterwegs, Aufnahme und Gegensprechen laufen direkt auf dem HEVC-Stream der Kamera, ohne Transkodierung, eine 4K-Kamera kostet also keinen CPU-Kern. Dafür braucht es iOS 27 oder tvOS 27 auf den Geräten, mit denen du zuschaust, und auf der Steuerzentrale.

Secure-Video-Aufnahmen lädt die Steuerzentrale in iCloud hoch. Mit **Upload recordings directly** unter **Secure Video** lädt das Plugin sie selbst hoch. Erkennung, Mitteilungen und Gesichtserkennung laufen weiter auf der Steuerzentrale. Eine Kamera, die schon in Home ist, koppelst du nach jedem Umschalten neu, beim Einschalten wie beim Ausschalten: aus Home entfernen, **Reset Pairing**, neu hinzufügen.

### Die klassischen Dienste

Kameras mit H.264-Hauptstream bleiben auf den klassischen HomeKit-Kameradiensten, weil Apples neue Fernansicht nur HEVC annimmt. Jeder andere Codec, etwa MJPEG, nutzt sie ebenfalls, nach H.264 transkodiert. Welcher Weg genommen wird, entscheidet das Plugin beim Veröffentlichen der Kamera anhand des Codecs im Hauptstream.

Bleibt dein Zuhause auf iOS 26 oder älter, schalte **Force legacy path** unter **Secure Video** ein. Die Kamera nutzt dann die klassischen Dienste, und ihr HEVC-Stream wird nach H.264 transkodiert. Ein transkodiertes Bild bekommt die Breite, die die Home-App anfragt, nie mehr als die Kamera liefert, und behält Seitenverhältnis und Bildrate der Kamera. Die Bitrate richtet sich nach der Bildgröße.

### Fernansicht bei langsamer Verbindung

Unterwegs bietet eine Kamera mit einer zweiten [Quelle](/de/cameras/add-camera#quellen-und-rollen) in **Niedrige Auflösung** oder **Mittlere Auflösung** zusätzlich ein kleines Bild daraus an:

- **Secure Video.** Die Home-App wechselt bei langsamer Verbindung wie LTE auf das kleine Bild. Es wird auf dem Server transkodiert, sofern die Quelle nicht schon HEVC ist. Ohne eine solche Quelle zeigt die Live-Ansicht über LTE kein Bild.
- **Klassische Dienste.** Die Fernansicht startet auf dem kleinen Bild, bei Bedarf nach H.264 transkodiert, und wechselt ohne Unterbrechung auf den Hauptstream, sobald die Verbindung hält.

Ein transkodiertes kleines Bild bekommt das Seitenverhältnis, das in den [Kamera-Einstellungen](/de/cameras/settings) unter **Interface** eingestellt ist.

## Was wo landet

Ob ein Sensor überhaupt rüberkommt, entscheidet der Schalter **Sensor freigeben** auf der [Sensoren-Seite](/de/sensors/setup#die-sensoren-seite). Wo ein Sensor landet, hängt an seiner [Kamera-Zuweisung](/de/sensors/setup).

### Kameras

Eine Kamera ist immer ihr eigenes Zubehör, mit einem Bewegungssensor darauf. Diesen Bewegungssensor speist die Erkennung von camera.ui, er funktioniert also auch ohne zugewiesenen Bewegungssensor. Ein Sensor, der der Kamera zugewiesen ist, wird Teil ihres Zubehörs:

- **Bewegung** speist den Bewegungssensor der Kamera und bekommt kein eigenes Zubehör.
- **Klingel** ergänzt die Klingeltaste an der Kamera.
- **Batterie** ergänzt Ladestand und Warnung bei niedrigem Akku.
- **Spotlight und Sirene** werden zu Bedienelementen an der Kamera, wenn es die eigene Hardware der Kamera ist. Ein eigenständiges Licht oder eine eigenständige Sirene bleibt auf der Bridge, auch wenn du sie einer Kamera zuweist.

Klingel, Batterie, Spotlight und Sirene gehören nur dazu, solange die Kamera sie nutzt, eingestellt in ihrem [Plugins-Tab](/de/sensors/setup#sensoren-für-die-kamera-wählen).

### Die Bridge

Jeder andere Sensor wird sein eigenes Zubehör hinter einer einzigen Bridge, auch Bewegungssensoren, Klingeln, Lichter und Sirenen, die zu keiner Kamera gehören. In Home heißt die Bridge **camera ui Bridge**, ohne Punkt. Sie läuft, sobald das Plugin läuft, mit oder ohne Sensoren. Kopple sie einmal, und jeder später freigegebene Sensor kommt automatisch dazu.

Die Sensoren eines [Geräts](/de/sensors/#geräte) werden ein Zubehör mit Name, Hersteller, Modell und Firmware des Geräts, samt seiner Batterie.

Kontakt-, Belegungs-, Rauch-, Wasser-, Kohlenmonoxid-, CO₂-, Temperatur-, Feuchtigkeits-, Helligkeits- und Luftqualitätssensoren, Schlösser, Garagentore, Schalter, Bewegungssensoren und Klingeln erscheinen als Home-Zubehör derselben Art. Die anderen:

| Sensor | In Home |
|---|---|
| Anwesenheit | Belegungssensor, belegt, solange die Person zuhause ist |
| Vibration | Bewegungssensor |
| Glasbruch, Zutritt | Kontaktsensor, der bei einem Bruch oder einem gewährten Versuch öffnet |
| Taster | Programmierbarer Schalter mit den Druckarten, die der Taster anbietet |
| Licht | Licht, das in seinem Bereich dimmt, mit Farbtemperatur und Farbe, wenn es sie hat |
| Steckdose | Steckdose, die zeigt, ob ein angeschlossenes Gerät Strom zieht, wenn sie das meldet |
| Sirene | Schalter |
| Gong | Schalter, der seinen Ton abspielt |
| Display | Ein Schalter pro Vorlage, ohne Vorlagen bleibt es draußen |
| Szene | Schalter, der die Szene ausführt und sich selbst wieder ausschaltet |
| Saugroboter, Mähroboter | Schalter, der an ist, solange er saugt oder mäht. Ausschalten schickt ihn zurück in seine Station oder stoppt oder pausiert ihn, wenn er keine hat |
| Abdeckung | Tür oder Fenster, wenn sie eins ist, sonst eine Jalousie, mit Position und Neigung, wenn sie sie hat |
| Ventilator | Ventilator mit Geschwindigkeit, Drehrichtung und Schwenken, wenn er sie hat |
| Luftbefeuchter | Luftbefeuchter oder Luftentfeuchter mit seiner Zielfeuchte |
| Luftreiniger | Luftreiniger mit Geschwindigkeit, Automatik, Kindersicherung und Filterzustand, wenn er sie hat |
| Thermostat | Thermostat mit seinen Modi und einer Zielfeuchte, wenn er eine hat |
| Warmwasserbereiter | Heizgerät, das nur heizt, mit seiner Zieltemperatur |
| Ventil, Bewässerungszone | Ventil oder Sprinkler, mit Laufzeit und Restzeit, wenn es sie hat |
| Alarmanlage | Alarmanlage mit nur ihren eigenen Modi |

Die Bewässerungszonen eines Geräts werden ein einziger Sprinkler mit einem Ventil pro Zone, in der Reihenfolge, in der das Gerät sie nummeriert, und Zonen ohne Nummer zuletzt nach Namen. Eine Zone, die du in Home ausblendest, bleibt ausgeblendet.

Home zeigt Temperaturen in der Einheit, die auf dem iPhone oder iPad unter **Einstellungen → Allgemein → Sprache & Region → Temperatur** eingestellt ist. Die Einheiten in camera.ui ändern daran nichts.

### Fernseher und Beamer

Fernseher und Beamer sind eigenes Zubehör, außerhalb der Bridge und unabhängig von ihrer Kamera-Zuweisung. Jeder schaltet an und aus, wechselt zwischen seinen Eingängen, stellt die Lautstärke ein und schaltet stumm, wo das Gerät es kann, und nimmt Abspielen und Pause von der Fernbedienung im Kontrollzentrum. Eingänge, die du in Home ausblendest oder umbenennst, bleiben so, auch wenn sich die Quellenliste des Geräts ändert.

Ein Mediaplayer, der nicht sagt, was er ist, wird ebenfalls ein Fernseher, etwa ein Fernseher oder Nest Hub aus der Cast-Integration von Home Assistant. Mediaplayer, die sich als Lautsprecher oder Receiver melden, bleiben aus Home draußen, das Log des Plugins nennt sie.

## Schnelles Streaming

Eine Kamera in Home zu öffnen dauert wenige Millisekunden, mit H.264 oder H.265, solange die Quelle bereitgehalten wird: Aktiviere [Hot Modus und Vorladen](/de/cameras/add-camera#quellen-optionen) an den Kameras, die du bridgest.

Der Hot Modus des Hauptstreams entscheidet auch, ob Aufnahmen von HomeKit Secure Video die Sekunden vor einem Ereignis enthalten. Ohne ihn bleibt die Kamera nicht verbunden, eine Aufnahme öffnet den Stream erst mit dem Ereignis und hat nichts davor. Plugins schalten den Hot Modus bei Akku-Kameras ab, damit sie schlafen können.

Das Bild in Home folgt der [Snapshot-Einstellung](/de/cameras/home#snapshots-und-wie-sie-sich-aktualisieren) der Kamera. Solange ein Ereignis läuft oder die Klingel läutet, holt HomeKit ein frisches.

## Einstellungen

### Kamera-Einstellungen

**Pairing** enthält QR-Code und PIN der Kamera. **Reset Pairing** erzeugt einen neuen Code, falls die Kopplung bricht; füge die Kamera danach neu zu Home hinzu.

Unter **Secure Video**:

- **Force legacy path.** Hält die Kamera auf den [klassischen Diensten](#die-klassischen-dienste). Standardmäßig aus.
- **Upload recordings directly.** Das Plugin lädt die Aufnahmen statt der Steuerzentrale in iCloud hoch. Nur für HEVC-Kameras. Standardmäßig aus.
- **Allow transcoding for mobile data.** Erlaubt camera.ui, eine Quelle in niedriger oder mittlerer Auflösung zu transkodieren, die kein HEVC ist, damit die Fernansicht über LTE funktioniert. Eine HEVC-Quelle geht unverändert raus, außer **Always transcode** ist an. Standardmäßig an; ist es aus, zeigt so eine Kamera über LTE eventuell kein Bild. Das Log sagt bei jedem Start unterwegs, welche Quelle rausgeht und ob sie transkodiert wird.

Die letzten beiden sind ausgeblendet, solange **Force legacy path** an ist.

Unter **Advanced**:

- **Always transcode.** Transkodiert die Live-Ansicht auch dann, wenn HomeKit den Stream der Kamera unverändert abspielen könnte, auf beiden Wegen. Standardmäßig aus.
- **Stream as requested.** Sendet die Live-Ansicht in der Größe, Bildrate und Bitrate, die HomeKit anfragt, jeder Live-Stream wird also transkodiert. Eine Quelle, die kleiner ist als angefragt, behält ihre Größe. Standardmäßig aus.
- **Always transcode for HKSV.** Transkodiert Secure-Video-Aufnahmen nach H.264 in der Größe, Bildrate und Bitrate, die HomeKit anfragt, auch wenn HomeKit den Stream der Kamera unverändert nehmen könnte. Standardmäßig aus.
- **Use Hardware Acceleration** und **Use Hardware Acceleration for HKSV.** Nutzen die GPU, sofern eine vorhanden ist, wenn Live-Ansicht oder eine Aufnahme transkodiert werden muss. Standardmäßig an. Schalte den HKSV-Schalter für eine Kamera aus, deren Aufnahmen abbrechen.
- **Override Port** und **mDNS advertiser.** Ein fester Port statt eines automatischen (0) und das Backend, das die Kamera im Netzwerk ankündigt.

### Bridge und Fernseher

Die Einstellungen des Plugins selbst halten dasselbe für die Bridge unter **Bridge**: ihren QR-Code, PIN, Port, mDNS advertiser und **Reset Bridge Pairing**. Jeder Fernseher bekommt dort einen eigenen Tab mit seinem Namen, mit QR-Code, PIN und **Reset Pairing**. Teilen sich zwei Fernseher einen Namen, trägt ein Tab zusätzlich die vier Zeichen, die die Home-App beim Koppeln hinter dem Namen dieses Fernsehers zeigt. Der mDNS advertiser der Bridge gilt auch für die Fernseher.

## Gut zu wissen

- Kameras mit Zwei-Wege-Audio kannst du aus der Home-App ansprechen.
- Eine Kamera im [Privatsphäre-Modus](/de/cameras/privacy-mode) zeigt in Home das Privatsphäre-Bild statt ihres Livebilds. Secure Video nimmt weiter auf, außer **Privatsphäre-Modus pausiert Aufnahme** ist an. Dann zeigt Home die Kamera als ausgeschaltet. Eine in camera.ui deaktivierte Kamera erscheint ebenfalls als ausgeschaltet und nimmt nichts auf.
- Ein Sensor zeigt in Home **Keine Antwort**, solange sein Plugin gestoppt ist, sein Gerät nicht erreichbar ist oder, bei einem eigenen Sensor einer Kamera, die Kamera offline ist. Das gilt auch für einen Befehl, den das Gerät ablehnt, und der Sensor behält seinen Zustand. Ein Fernseher behält seinen letzten Zustand.
- Namen, die du in Home vergibst, bleiben nach einem Neustart erhalten: Kameras mit Licht, Sirene, Bewegungssensor und Klingel, Sensoren auf der Bridge und Fernseher. Benennst du Kamera, Sensor oder Fernseher in camera.ui um, ersetzt das den Namen aus Home.
- Kameras, Fernseher und Bridge lauschen auf den **Server-Adressen** unter **Einstellungen → Remote Zugriff → Netzwerk**, bei einem Plugin auf einem Worker auf den Adressen aus **Worker bearbeiten** (siehe [Worker-Zuweisungen](/de/admin/worker-assignments#plugins)). Ist keine gesetzt, lauschen sie auf allen; stocken oder scheitern Streams, wähle die kabelgebundene LAN-Adresse. Eine Adresse, die es auf der Maschine nicht gibt, wird übersprungen, und das Log nennt sie zusammen mit den gefundenen Adressen.
- Die Kopplungen liegen in den Einstellungen des Plugins auf dem Hauptserver. Kameras, Fernseher und Bridge bleiben gekoppelt, wenn das Plugin auf einen Worker oder zurück wandert.
- Ein als **Kopie** eingespieltes Backup (siehe [Wiederherstellen](/de/admin/backup#wiederherstellen)) gibt Bridge, Kameras und Fernsehern neue Kopplungscodes, damit sie nicht für den ursprünglichen Server antworten. Füge sie auf der Kopie neu zu Home hinzu. Ein **Umzug** behält die Kopplungen.

## Nächste Schritte

**[HomeKit Secure Video mit jeder RTSP- oder ONVIF-Kamera](https://cameraui.com/de/guides/homekit-secure-video)** — Ratgeber auf cameraui.com: was Apple voraussetzt und was du prüfst, wenn Home nichts aufzeichnet.
