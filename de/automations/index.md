---
title: Automationen erstellen
---

# Automationen erstellen

Automationen verbinden, was an deinen Kameras passiert, mit Aktionen: Ziehe **Nodes** auf eine Arbeitsfläche und verbinde sie zu einem Ablauf. Automationen sind eine Admin-Funktion.

<Shot src="/img/automations/editor-canvas.png" alt="Automations-Editor-Canvas" />

## Wie ein Ablauf funktioniert

Ein Ablauf läuft von links nach rechts: Ein **Trigger** startet ihn, optionale **Bedingungen** entscheiden, ob es weitergeht, und **Aktionen** tun etwas. **Hilfsmittel** helfen, Daten zwischen den Schritten weiterzugeben.

Ein neuer Ablauf (**+** auf der Seite **Automatisierungen**) startet leer und deaktiviert. Ein gespeicherter öffnet sich zum Ansehen: der Stift startet das Bearbeiten, **Speichern** übernimmt die Änderungen und das Kreuz verwirft sie. **Aktiviert**, **Ausführen** und **Blueprint exportieren** gehen ohne Bearbeiten.

**Duplizieren** in den Einstellungen eines Nodes kopiert ihn. Am Computer kopiert Strg+C (⌘C am Mac) die ausgewählten Nodes samt Verbindungen, Strg+X schneidet sie aus, und Strg+V fügt sie am Mauszeiger ein, auch in eine andere Automation. Mit gedrückter Umschalttaste ziehst du einen Rahmen um mehrere. Rückgängig, Wiederholen und **Leeren** sitzen oben rechts auf der Arbeitsfläche, Strg+Z (⌘Z) macht ebenfalls rückgängig.

Ist der [Assistent](/de/assistant/) eingerichtet, baut **Beschreiben** (der Funkel-Knopf beim Bearbeiten) die Schritte aus einem Satz wie "wenn das Garagentor nach Sonnenuntergang 10 Minuten offen ist, schick mir eine Push". Die Schritte ersetzen, was auf der Arbeitsfläche liegt, Rückgängig holt die alten zurück, und gespeichert wird erst mit **Speichern**.

## Trigger

Ein Ablauf kann mehrere Trigger haben.

- **Erkennungsereignis.** Etwas an einer Kamera erkannt: Bewegung, eine Person, ein Fahrzeug oder Tier, ein Audio-Ereignis wie eine Türklingel oder Glasbruch, ein erkanntes Gesicht, ein Kennzeichen oder das Ergebnis eines Klassifizierer-Plugins. Wähle eine oder mehrere Kameras, oder lass **Kameras** leer für alle, auch später hinzugefügte. Unter **Erkennen** reicht eine der gewählten Arten, ein Filter für Gesichter, Kennzeichen, Audio oder Klassifizierer grenzt seine Art ein. Gesicht, Kennzeichen, Audio und Klassifizierer stehen nur zur Wahl, wenn eine der Kameras diese Erkennung hat. **Sobald erkannt** löst einmal pro Ereignis aus, **Wenn das Ereignis vorbei ist** einmal am Ende, und **Mehr Phasen** zeigt die einzelnen Phasen.
- **Sensoränderung.** Der Zustand eines Sensors ändert sich, etwa ein sich öffnender Kontaktsensor, ein Tastendruck oder ein Zutrittsversuch. Das umfasst auch die Erkennungssensoren deiner Kameras: Bewegung, Objekte, Gesichter, Kennzeichen und Klassifizierer. Gesichts-, Kennzeichen- und Klassifizierer-Sensoren tragen das Erkannte, ein Ablauf kann also auf eine bestimmte Person, ein bestimmtes Auto, ein Kennzeichen oder ein Ergebnis reagieren, etwa einen Vogel-Klassifizierer, der die Art meldet.[^detvssensor] **Nur bei einem bestimmten Wert** löst nur bei einem Wert aus. **Seit mindestens** wartet, bis der Wert so lange anliegt, etwa eine Tür, die seit zehn Minuten offen ist, und eine Änderung dazwischen startet das Warten neu. **Höchstens alle** dünnt Werte aus, die sich oft pro Sekunde ändern, etwa eine Position.
- **Zeitplan.** Eine wiederkehrende Zeit, per Cron-Ausdruck.
- **Sonnenauf- & -untergang.** Morgendämmerung, Sonnenaufgang, Sonnenuntergang oder Abenddämmerung, mit einem **Versatz** in Minuten, negativ für davor. Die Zeiten kommen aus dem [Standort der Installation](/de/admin/system#standort).
- **Systemereignis.** Etwas in camera.ui selbst, etwa eine Kamera, die sich verbindet oder trennt, ein Plugin, das startet oder stoppt, oder ein Plugin, das eine Benachrichtigung sendet. Letzteres macht jeden Plugin-Push zum Auslöser, zum Beispiel einen Textalarm des NVR-Plugins: Titel und Datenfelder der Benachrichtigung werden zu [Variablen](/de/automations/variables#systemereignis), eine **Wenn/Sonst**-Bedingung wählt den gemeinten aus.
- **Webhook.** Ein externer Dienst ruft eine URL auf, um den Ablauf zu starten.
- **MQTT-Nachricht.** Eine Nachricht geht auf einem MQTT-Topic ein. Setze das Topic (die Wildcards `+` und `#` funktionieren) und wähle den Abgleich: jede Nachricht, ein exakter Payload oder ein Wert an einem JSON-Pfad wie `params.switch:0.output`. Benötigt die MQTT-Verbindung in den Einstellungen.
- **Geofence.** Ein Benutzer betritt oder verlässt einen von dir definierten Ort.
- **Manuell.** Startet über **Ausführen**, zum Testen.

[Virtuelle Sensoren](/de/sensors/virtual) setzt du mit einer **Sensor steuern**-Aktion, reagieren lässt sich auf sie mit **Sensoränderung**.

## Bedingungen

- **Wenn / Sonst.** Verzweigen anhand eines Vergleichs.
- **Verzweigung.** Verzweigen anhand mehrerer möglicher Werte.
- **Sensorstatus.** Einen oder mehrere Sensoren prüfen, mit UND oder ODER kombiniert. Jeder Wert kann ein fester Wert sein oder eine Variable aus einem früheren Schritt. Bei einem Erkennungssensor kannst du einen bestimmten Wert prüfen, etwa einen erkannten Namen, ein Kennzeichen oder ein Klassifizierer-Label. Hält ein Sensor mehrere Werte gleichzeitig, passt die Prüfung, wenn einer davon passt, und der Abgleich ignoriert Groß- und Kleinschreibung.
- **Zeitbereich.** Nur innerhalb einer Tageszeit-Spanne und an gewählten Tagen weiterlaufen. Anfang und Ende können auch eine Sonnenzeit mit Versatz sein, etwa "von Sonnenuntergang bis 23:00".
- **Warten auf.** Den Ablauf anhalten, bis ein Sensor einen Wert erreicht oder eine neue Erkennung kommt, höchstens 24 Stunden. Der grüne Ausgang läuft weiter, wenn es eingetreten ist, der rote, wenn die Zeit abgelaufen ist. Eine Erkennung zählt nur, wenn sie nicht die ist, die den Ablauf gestartet hat.
- **Höchstens alle.** Den Ablauf einmal pro Zeitraum durchlassen, jeder weitere Lauf im Zeitraum nimmt den roten Ausgang. **Getrennt nach** mit einer Variable wie <span v-pre>`{{event.cameraId}}`</span> gibt jeder Kamera ihren eigenen Zeitraum.

## Aktionen

- **Benachrichtigung senden.** Einen Alarm mit Titel, Nachricht und Schweregrad senden.
- **Benachrichtigungen an/aus.** Push stummschalten oder wieder freigeben. Unter **Gilt für** wählst du **Alle**, **Eine Kamera** oder **Einen Nutzer**. Eine stummgeschaltete Kamera betrifft die anderen nicht. Stummgeschaltete Alarme landen weiterhin in der In-App-Glocke, und die Ereignisse erscheinen weiter auf der Timeline. Kritische Alarme kommen immer durch.
- **Schnappschuss.** Ein frisches Bild einer Kamera aufnehmen. **Kamera des Ereignisses** nimmt es von der Kamera, die das Erkennungsereignis ausgelöst hat.
- **Sensor steuern.** Ein Zubehör setzen, etwa ein Licht einschalten, eine Tür verriegeln oder eine Nachricht auf einem Display zeigen. Werte können fest sein oder aus einer Variable kommen. Feste Werte bieten nur an, was das Gerät annimmt, eine Alarmanlage nur ihre eigenen Modi. Ein Wert aus mehreren Teilen, die Farbe eines Lichts oder die PTZ-Position einer Kamera, bekommt ein Feld pro Teil. Lehnt das Gerät den Wert ab oder antwortet nicht, schlägt der Schritt fehl und die Schritte danach laufen nicht.
- **Kamera-Steuerung.** Eine oder mehrere Einstellungen einer Kamera in einem Schritt ändern: Erkennung pausieren, Kamera deaktivieren, [Privatsphäre-Modus](/de/cameras/privacy-mode), Aufnahme (an/aus, Modus, Vorpuffer und welche Streams aufgezeichnet werden), Erkennungs-Schwellwerte und Timeouts, die Geräusche, die zählen, PTZ-Autotrack (an/aus, verfolgte Objekttypen, Rückkehr zur Ausgangsposition, Mindest-Konfidenz) und die Snapshot-Aktualisierung.
- **Aufnehmen.** Eine Kamera gewählte Qualitäten für einige Minuten aufnehmen lassen, auf Wunsch über die Aufbewahrung hinaus gesperrt. Siehe [Aufnahme auf Anfrage](/de/recording/#aufnahme-auf-anfrage).
- **HTTP-Anfrage.** Einen externen Dienst aufrufen.
- **MQTT Publish.** Eine Nachricht auf ein MQTT-Topic senden. Setze Topic und Payload, und schalte **Retain** ein, wenn der Broker die Nachricht für später hinzukommende Abonnenten behalten soll. Wildcards sind im Topic nicht erlaubt. Benötigt die MQTT-Verbindung in den Einstellungen.
- **Plugin-Aufruf.** Ein Erkennungs- oder Analyse-Plugin auf ein Bild anwenden.
- **Assistenten fragen.** Die Lage an den [Assistenten](/de/assistant/) geben und seine Antwort nutzen: Nutzer wählen, für den er antwortet, die Frage mit den Variablen des Flows schreiben, optional ein Bild mitgeben und als Push, als Gespräch oder nur als Variable für die nächsten Schritte zustellen.
- **Automatisierung.** Eine andere Automation ausführen oder sie ein- oder ausschalten. Ein Lauf startet am **Manuell**-Trigger der anderen Automation. **Eingabe** gibt ihr Werte mit, und mit **Warten, bis fertig** kommt ihre **Ausgabe** als <span v-pre>`{{automation.output.<label>}}`</span> zurück. Automationen, die sich im Kreis aufrufen oder mehr als fünf Ebenen tief, brechen mit einem Fehler ab.
- **Variable setzen** und **Verzögerung.** Einen Wert halten oder vor dem nächsten Schritt warten.

## Hilfsmittel

- **Bild-Eingabe.** Ein Bild laden, das eine Aktion nutzen kann: aus einer URL, die du ins Feld einträgst, aus Bilddaten in einer Variable oder aus einem Upload. Eine URL, die nur in einer Variable ankommt, wird nicht geladen.
- **Ausgabe.** Ergebnisse sammeln, um sie nach dem Lauf anzusehen.

## Werte zwischen Schritten weitergeben

Schritte reichen Werte über **Variablen** weiter. Ein Knoten, der etwas produziert, bietet in seinen Einstellungen **Ausgabevariable hinzufügen** an: Gib ihr einen Namen, und jeder dahinter verdrahtete Schritt kann den Wert nutzen. **Variablen** an einem Schritt listet, was verfügbar ist; ist die Liste leer, ist der Quell-Knoten noch nicht verbunden.

Geschrieben wird eine Variable als <span v-pre>`{{name}}`</span>, in jedem Textfeld. Felder, die nur einen Wert annehmen, etwa ein Sensorwert oder eine Bedingung, lassen dich die Variable stattdessen aus einer Liste wählen. Was jeder Trigger und jede Aktion bereitstellt und welche Werte möglich sind, steht unter [Variablen](/de/automations/variables).

**Variable setzen** speichert einen Wert, **Gültig** legt fest, wie lange. **Für diesen Lauf** ist mit dem Ende des Laufs weg. **Zwischen Läufen** behält ihn für diese Automation als <span v-pre>`{{state.name}}`</span>, **Für alle Automatisierungen** teilt ihn als <span v-pre>`{{global.name}}`</span>. Behaltene Werte überstehen einen Neustart, **Vergessen nach** verwirft sie nach einer Weile, und **Addieren** mit dem Wert `1` zählt. **Gespeicherte Werte** auf der Seite **Automatisierungen** listet die behaltenen Werte und vergisst einzelne. **Alias** an einem Knoten stellt seinen Ausgabevariablen ein Präfix voran, aus `result` zweier Plugins wird so `cam1.result` und `cam2.result` statt eines Namenskonflikts.

Ein Tippfehler fällt beim Speichern auf, **Unbekannte Variable** nennt dann die, die nicht aufgelöst werden konnte.

## Optionen und Ausführen

Beim Bearbeiten enthält die Toolbar den Namen, **Aktiviert** und drei Verhalten:

- **Wiederholte Ereignisse ignorieren**, sodass ein Schwung Trigger den Ablauf einmal ausführt.
- **Auf Abschluss warten**, sodass ein Trigger, der während eines laufenden Durchgangs kommt, verworfen wird.
- **Bei neuem Trigger neu starten**, sodass so ein Trigger den Durchgang abbricht und ihn von vorn startet. Ein Ablauf, der ein Licht einschaltet und nach einer **Verzögerung** wieder aus, hält es so an, solange Trigger nachkommen.

**Verlauf** (die Uhr oben, oder ein Rechtsklick bzw. langes Drücken auf eine Automation auf der Seite **Automatisierungen**) listet die letzten Läufe mit jedem Schritt, ein Lauf, der noch wartet, steht als **Läuft** da. **Im Editor zeigen** markiert den Lauf auf der Arbeitsfläche: die Schritte, die liefen, bekommen einen farbigen Rahmen, grün für erledigt und rot für einen Fehler, die übrigen verblassen. Nach **Ausführen** zeigt der Editor diesen Lauf sofort, die nächste Änderung blendet ihn aus.

camera.ui deaktiviert eine Automation automatisch, wenn sie auf eine entfernte Kamera, einen entfernten Sensor oder eine entfernte Automation zeigt, mit einem Hinweis zum Korrigieren. In der Liste siehst du, wann jede Automation zuletzt lief, und kannst mehrere auf einmal aktivieren, deaktivieren oder löschen.

Zum Teilen von Automationen siehe [Blueprints & Store](/de/automations/blueprints).

[^detvssensor]: Ein Erkennungsereignis feuert bei jedem Roh-Ereignis, während es passiert. Eine Sensoränderung reagiert auf den eigenen Zustand des Sensors, der die erkannten Namen, Kennzeichen oder Labels behält, solange das Subjekt im Bild bleibt.
