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

Eine Kamera mit H.264-Hauptstream kann sie ebenfalls nutzen, wenn du **HomeKit path** auf **Secure Video (HKSV3)** stellst. Ihr Hauptstream wird dann nach HEVC transkodiert, und mit [Hot Modus](/de/cameras/add-camera#quellen-optionen) und eingeschalteter Aufnahme in Home läuft diese Transkodierung durchgehend.

Die Secure-Video-Aufnahmen dieser Kameras lädt das Plugin selbst in iCloud hoch. Erkennung, Mitteilungen und Gesichtserkennung laufen weiter auf der Steuerzentrale.

### Die klassischen Dienste

Kameras mit H.264-Hauptstream starten auf den klassischen HomeKit-Kameradiensten, weil Secure Video nur HEVC annimmt. Jeder andere Codec, etwa MJPEG, nutzt sie ebenfalls, nach H.264 transkodiert. Welcher Weg genommen wird, entscheidet das Plugin beim ersten Veröffentlichen der Kamera anhand des Codecs im Hauptstream. Danach bleibt er, auch wenn der Hauptstream den Codec wechselt.

Bleibt dein Zuhause auf iOS 26 oder älter, stelle **HomeKit path** unter **Video** auf **Classic services**. Der HEVC-Stream der Kamera wird dann nach H.264 transkodiert, mit [Hot Modus](/de/cameras/add-camera#quellen-optionen) und eingeschalteter Aufnahme in Home durchgehend. Ein transkodiertes Bild bekommt die Breite, die die Home-App anfragt, nie mehr als die Kamera liefert, und behält Seitenverhältnis und Bildrate der Kamera. Die Bitrate richtet sich nach der Bildgröße.

### Fernansicht bei langsamer Verbindung

Unterwegs bietet eine Kamera mit einer zweiten [Quelle](/de/cameras/add-camera#quellen-und-rollen) in **Niedrige Auflösung** oder **Mittlere Auflösung** zusätzlich ein kleines Bild daraus an:

- **Secure Video.** Die Home-App wählt das Bild nach der Bitrate, die jede Quelle wirklich sendet und die camera.ui misst, solange die Quelle läuft, und wechselt bei langsamer Verbindung wie LTE auf das kleine Bild. Eine kleine Quelle, die kein HEVC ist, wird auf dem Server transkodiert, solange jemand zuschaut, außer ihr **Transcoding** steht auf **Never**. Ohne kleine Quelle kommt über Mobilfunk trotzdem der Hauptstream, wenn die Verbindung ihn trägt. Ist **Allow high bitrate for remote view** aus, nimmt das iPhone über Mobilfunk nie einen Hauptstream über etwa 1,7 Mbit/s.
- **Klassische Dienste.** Die Fernansicht startet auf dem kleinen Bild, bei Bedarf nach H.264 transkodiert, und wechselt ohne Unterbrechung auf den Hauptstream, sobald die Verbindung hält.

Ein transkodiertes kleines Bild bekommt das Seitenverhältnis, das in den [Kamera-Einstellungen](/de/cameras/settings) unter **Interface** eingestellt ist. Wirkt das Bild verzerrt, nachdem die Home-App zwischen kleinem Bild und Hauptstream gewechselt hat, stell **Transcoding** der kleinen Quelle auf **Always**.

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

Unter **Video**:

- **HomeKit path.** **Secure Video (HKSV3)** oder [**Classic services**](#die-klassischen-dienste). Ein Wechsel behält die Kopplung, Home liest die Kamera mit ihren neuen Diensten neu ein. Das kann bis zu einer Minute dauern. Startet die Live-Ansicht nicht, schließ die Home-App und öffne sie neu.
- **Transcoding (High Resolution)**, **(Mid Resolution)** und **(Low Resolution).** Eins für jede [Quelle](/de/cameras/add-camera#quellen-und-rollen), die die Kamera hat. **When needed** (Standard) kopiert, was HomeKit abspielen kann, und transkodiert nur den Rest. **Always** transkodiert den Stream, für einen Stream, den HomeKit schlecht abspielt. **As HomeKit asks** transkodiert auf das, was HomeKit verlangt: bei den klassischen Diensten Größe, Bildrate und Bitrate jedes Zuschauers, bei Secure Video die Bitrate, die für jedes Bild angegeben ist. Eine Quelle, die kleiner ist als angefragt, behält ihre Größe. **Never** lässt den Stream, wie er ist, und HomeKit bekommt ihn nicht, wenn es den Codec nicht abspielen kann. Das gibt es für jede Quelle außer dem Hauptstream.
- **Allow high bitrate for remote view.** Gibt den Hauptstream gegenüber Zuschauern unterwegs mit höchstens 1,8 Mbit/s an, damit das iPhone ihn auch nimmt, wenn die Kamera mehr sendet. Bei schwacher Verbindung kann das Bild hängen, das iPhone wechselt dann auf ein kleineres Bild, wo es eins gibt. Standardmäßig an, erscheint nur bei Secure Video.
- **Always transcode recordings.** Transkodiert Aufnahmen nach H.264 in der Größe, Bildrate und Bitrate, die HomeKit anfragt, auch wenn HomeKit den Stream der Kamera unverändert nehmen könnte. Standardmäßig aus.
- **Use Hardware Acceleration.** Nutzt die GPU, sofern eine vorhanden ist, wann immer etwas transkodiert werden muss. Standardmäßig an.
- **Use Hardware Acceleration for recordings.** Dasselbe für Aufnahmen. Schalte es für eine Kamera aus, deren Aufnahmen abbrechen.
- **HAP-NodeJS Debug.** Schreibt ins Log der Kamera, was HAP-NodeJS für sie tut, um einem Problem nachzugehen. Die Zeilen sind Debug-Einträge und erscheinen, sobald das [Log-Level](/de/admin/system#protokollierung) auf Debug steht. Standardmäßig aus, erscheint nur bei Secure Video.

Die beiden Optionen für Aufnahmen erscheinen nur bei den klassischen Diensten. Bei Secure Video kommen die Aufnahmen aus dem Hauptstream und folgen dessen **Transcoding** und **Use Hardware Acceleration**.

Bei Secure Video erreicht eine Änderung unter **Video** oder an den Quellen der Kamera Home, während die Kamera läuft. Eine geänderte Einstellung beendet offene Live-Ansichten, eine geänderte Quelle wartet, bis keine Ansicht und keine Aufnahme mehr offen ist. Bei den klassischen Diensten gilt eine Änderung ab der nächsten Live-Ansicht.

Unter **Connection**:

- **Override Port** und **mDNS advertiser.** Ein fester Port statt eines automatischen (0) und das Backend, das die Kamera im Netzwerk ankündigt.

### Bridge und Fernseher

Die Einstellungen des Plugins selbst halten dasselbe für die Bridge unter **Bridge**: ihren QR-Code, PIN, Port, mDNS advertiser und **Reset Bridge Pairing**. Jeder Fernseher bekommt dort einen eigenen Tab mit seinem Namen, mit QR-Code, PIN und **Reset Pairing**. Teilen sich zwei Fernseher einen Namen, trägt ein Tab zusätzlich die vier Zeichen, die die Home-App beim Koppeln hinter dem Namen dieses Fernsehers zeigt. Der mDNS advertiser der Bridge gilt auch für die Fernseher.

## Gut zu wissen

- Kameras mit Zwei-Wege-Audio kannst du aus der Home-App ansprechen.
- Eine Kamera im [Privatsphäre-Modus](/de/cameras/privacy-mode) zeigt in Home das Privatsphäre-Bild statt ihres Livebilds. Mit Secure Video ab iOS 27 schließt sich eine Live-Ansicht von ihr sofort. Secure Video nimmt weiter auf, außer **Privatsphäre-Modus pausiert Aufnahme** ist an. Dann zeigt Home die Kamera als ausgeschaltet. Eine in camera.ui deaktivierte Kamera erscheint ebenfalls als ausgeschaltet und nimmt nichts auf. Schaltest du so eine Kamera in Home ein, nimmt sie trotzdem nicht auf.
- Bei Secure Video bleiben Live-Ansichten und Aufnahmen bis zu 30 Sekunden offen, während camera.ui die Verbindung zur Kamera neu aufbaut.
- Lässt sich Secure Video für eine Kamera nicht einrichten, läuft sie bis zum nächsten Start über die klassischen Dienste, und das Log nennt den Grund.
- Ein Sensor zeigt in Home **Keine Antwort**, solange sein Plugin gestoppt ist, sein Gerät nicht erreichbar ist oder, bei einem eigenen Sensor einer Kamera, die Kamera offline ist. Das gilt auch für einen Befehl, den das Gerät ablehnt, und der Sensor behält seinen Zustand. Ein Fernseher behält seinen letzten Zustand.
- Namen, die du in Home vergibst, bleiben nach einem Neustart erhalten: Kameras mit Licht, Sirene, Bewegungssensor und Klingel, Sensoren auf der Bridge und Fernseher. Benennst du Kamera, Sensor oder Fernseher in camera.ui um, ersetzt das den Namen aus Home.
- Kameras, Fernseher und Bridge lauschen auf den **Server-Adressen** unter **Einstellungen → Remote Zugriff → Netzwerk**, bei einem Plugin auf einem Worker auf den Adressen aus **Worker bearbeiten** (siehe [Worker-Zuweisungen](/de/admin/worker-assignments#plugins)). Ist keine gesetzt, lauschen sie auf allen; stocken oder scheitern Streams, wähle die kabelgebundene LAN-Adresse. Eine Adresse, die es auf der Maschine nicht gibt, wird übersprungen, und das Log nennt sie zusammen mit den gefundenen Adressen.
- Die Kopplungen liegen in den Einstellungen des Plugins auf dem Hauptserver. Kameras, Fernseher und Bridge bleiben gekoppelt, wenn das Plugin auf einen Worker oder zurück wandert.
- Ein als **Kopie** eingespieltes Backup (siehe [Wiederherstellen](/de/admin/backup#wiederherstellen)) gibt Bridge, Kameras und Fernsehern neue Kopplungscodes, damit sie nicht für den ursprünglichen Server antworten. Füge sie auf der Kopie neu zu Home hinzu. Ein **Umzug** behält die Kopplungen.

## Nächste Schritte

**[HomeKit Secure Video mit jeder RTSP- oder ONVIF-Kamera](https://cameraui.com/de/guides/homekit-secure-video)** — Ratgeber auf cameraui.com: was Apple voraussetzt und was du prüfst, wenn Home nichts aufzeichnet.
