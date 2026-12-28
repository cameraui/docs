---
title: Benachrichtigungen
---

# Benachrichtigungen

## Wo Alarme ankommen

- **In der App.** Jeder Alarm landet in der Glocke und in der [Benachrichtigungsliste](#die-benachrichtigungsliste), auf jedem Gerät.
- **Desktop-App.** Während sie läuft, auch im Tray, zeigt sie native Systembenachrichtigungen für den Server, mit dem sie verbunden ist, außer solange ihr Fenster im Vordergrund ist. Keine Cloud und kein Konto nötig.
- **Handy (Push).** Die [Mobile-App](/de/install/mobile) erhält Push auch bei geschlossener App, Ende-zu-Ende-verschlüsselt zugestellt über camera.ui Cloud.[^license]
- **Browser (Push).** Chrome, Edge, Firefox und Safari bekommen Push direkt von deinem Server, auch ohne offenen camera.ui-Tab. Siehe [Push im Browser](#push-im-browser).

## Die Benachrichtigungsliste

Die Glocke zeigt die neuesten Alarme, **Alle anzeigen** öffnet die ganze Liste. Was die Glocke auflistet und zählt, legst du unter **Glocke** in deinen [Benachrichtigungseinstellungen](#deine-benachrichtigungseinstellungen) fest. Wenn du einen Alarm öffnest, gilt er als gelesen, und ein Push ohne eigenes Ziel öffnet den Alarm in der Liste. **Glocke leeren** entfernt nur, was die Glocke zeigt. Hältst du den Knopf gedrückt oder klickst ihn mit rechts an, löschst du alle Benachrichtigungen.

Die Liste behält die letzten 100 Alarme pro Kamera, pro Plugin, pro Automation, pro Sensor und für camera.ui selbst. Alarme derselben Kamera, die wenige Minuten auseinanderliegen, werden zu einer Zeile zusammengefasst. Die Suche umfasst die Texte, Kamera- und Quellnamen, der Filter schränkt die Liste auf **Ungelesen**, **Warnungen und Fehler**, **Kameras**, **Plugins**, **System**, **Automationen** oder **Sensoren** ein. Bei **Kameras** oder **Plugins** schränkt ein zweiter Knopf neben dem Filter die Liste auf eine Kamera oder ein Plugin ein. Eine Systembenachrichtigung oder ein Plugin, das du in deinen [Benachrichtigungseinstellungen](#deine-benachrichtigungseinstellungen) ausschaltest, bleibt auch der Liste fern. Am Handy oder Tablet wischst du einen Alarm nach links, um ihn zu löschen, oder nach rechts, um ihn als gelesen oder ungelesen zu markieren, auch in der Glocke.

- **Warnungen und Fehler von Plugins.** Schreibt ein Plugin Warnungen oder Fehler ins Log, bekommen Admins pro Plugin oder Kamera einen Eintrag, der sie sammelt, mit Anzahl und Zeitpunkt jeder Meldung. War das Plugin eine Weile ruhig oder wurde es neu gestartet, beginnt die nächste Warnung einen neuen Eintrag. **Log öffnen** öffnet das Log dieses Plugins oder dieser Kamera bei der letzten Meldung und hebt die Warnungen und Fehler dieser Sekunde hervor. Reicht das Log nicht mehr so weit zurück, sagt ein Hinweis, wo es beginnt.
- **Alarme in einer Schleife.** Ein Plugin oder eine Automation, die weit mehr Alarme als üblich sendet, wird kurz zurückgehalten, und ein Eintrag sagt, wie viele zurückgehalten wurden.

Beide Arten von Einträgen bleiben in der Liste und lösen nie einen Push aus.

### Stummschalten

Die durchgestrichene Glocke neben den Einstellungen in der ganzen Liste schaltet deine Alarme für 1, 8 oder 24 Stunden stumm oder bis du sie wieder einschaltest, die in der Glocke für 1 Stunde. Push und die Desktop-App bleiben dann auf allen deinen Geräten still, kritische Alarme kommen weiter durch, und die Liste bleibt aktuell. Solange stummgeschaltet ist, ist das Glocken-Symbol oben durchgestrichen und eine Zeile über der Liste sagt, bis wann. **Wieder einschalten** beendet es.

Die durchgestrichene Glocke in den Details eines Kamera-Alarms schaltet nur diese Kamera 1 Stunde stumm.

Auch eine [Automation](/de/automations/) kann Push ausschalten, für alle, eine Kamera oder einen Benutzer. Push bleibt dann aus, bis eine Automation ihn wieder einschaltet, auch wenn du die Automation löschst. Die Zeile über der Liste zeigt das an, und **Wieder einschalten** beendet es. Für alle und für Kameras kann das nur ein Admin.

## Push aufs Handy bekommen

Push aufs Handy braucht alles davon. Fehlt eines, landen Alarme nur in der In-App-Glocke:

1. **Die native App.** Push aufs Handy geht an die [Mobile-App](/de/install/mobile) aus dem App Store oder Play Store. Ein Browser oder die Web-App (PWA) nutzt stattdessen [Push im Browser](#push-im-browser).
2. **camera.ui Cloud.** Push wird über [camera.ui Cloud](/de/remote/cloud) zugestellt, der Server braucht sie also aktiviert und mit deinem Konto [gekoppelt](/de/remote/pairing). Die App öffnet den Server über dieses Konto, ein mit [Direkt verbinden](/de/install/mobile#direkt) hinzugefügter Server bekommt keinen Push. Ohne Abo kommen nur [wenige wichtige Alarme](#push-ohne-abo) aufs Handy.
3. **Der NVR angemeldet.** Die Pushes verschickt das NVR-Plugin. Öffne **Einstellungen → Aufnahmen** und melde dich in der Karte **Lizenz & Cloud** mit deinem camera.ui-Konto an, auch ohne Abo.
4. **Eingeschaltet.** Öffne in der App **Einstellungen → Benachrichtigungen** und schalte den Hauptschalter ein. Sobald die App Benachrichtigungen senden darf, meldet sich das Handy von selbst beim Server für Push an. Hast du das Handy aus der Geräteliste entfernt, tippe auf **Dieses Gerät synchronisieren**, um wieder Push zu bekommen.

**Push endet mit der Anmeldung.** Meldest du dich in der App ab oder endet ihre Sitzung anderswo über **Andere Geräte abmelden** oder ein neues Passwort, bekommt dieses Handy keinen Push mehr von diesem Server, bis du dich wieder anmeldest.

**Push repariert sich nach einer Neuinstallation selbst.** Neu installieren, App-Daten löschen oder ein neues Handy setzt den Push-Token zurück, und die App registriert sich im Hintergrund neu beim Server. Klappt das nicht (etwa weil die Benachrichtigungs-Berechtigung aus ist), erscheint auf jedem Bildschirm ein Hinweis **Push-Benachrichtigungen kommen nicht mehr an** mit einem **Beheben**-Button. **Erneut synchronisieren** unter **Einstellungen → Benachrichtigungen** tut dasselbe. Die Zeile **Dieses Gerät** verlangt nur dann eine Synchronisierung, wenn der Server dieses Handy wirklich nicht kennt.

**Stummschalten aus dem Push.** Halte einen Kamera-Push gedrückt und wähle **Kamera 1 Std. stumm** oder **Alle 1 Std. stumm**. Beides gilt für dieses Handy und den Server, von dem der Push kam, Alarme über camera.ui selbst kommen weiter an. Willst du die Knöpfe in den Pushes eines Servers nicht, schalte dort unter **Push auf diesem Gerät** in den [Benachrichtigungseinstellungen](#deine-benachrichtigungseinstellungen) **Stumm-Knöpfe** aus.

### Der geöffnete Push auf dem iPhone

Auf iPhone und iPad hältst du einen Kamera-Push gedrückt, um ihn zu öffnen. Du siehst den Moment und schaltest Sensoren, ohne die App zu öffnen:

- **Clip und Live.** Der Clip läuft sofort, **Live** wechselt zum Livebild der Kamera. Am Balken spulst du durch den Clip, ein Tipp aufs Bild hält ihn an, der Lautsprecher schaltet den Ton ein. Ohne [Video in der Benachrichtigung](#worüber-jede-kamera-dich-alarmiert) steht dort das Bild statt des Clips. Betrifft ein Alarm mehrere Kameras, zeigt der Pfeil im Livebild die nächste.
- **Sprechen.** Im Livebild einer Kamera mit [Gegensprechen](/de/cameras/live-view#gegensprechen). Öffnet die App bei dieser Kamera mit eingeschaltetem Mikrofon.
- **Sensoren.** Bis zu sechs, etwa Lichter, Schlösser, Sirenen und Rollos. Ein Tipp schaltet, seitliches Ziehen stellt Helligkeit, Position oder Stufe ein. Zum Aufschließen, Öffnen, Unscharfschalten und für die Sirene hältst du die Kachel gedrückt, bei gesperrtem Handy öffnet das Halten stattdessen die App. Schalten braucht ein Admin-Konto, alle anderen sehen die Zustände.

Ohne eigene Auswahl kommen zuerst die Sensoren der Kamera, dann die aus ihrem Raum. Das änderst du pro Kamera mit **Sensoren im geöffneten Push**, siehe [Worüber jede Kamera dich alarmiert](#worüber-jede-kamera-dich-alarmiert). Wann sie bedienbar sind, legst du pro Handy unter **Push auf diesem Gerät** fest.

Livebild und Sensoren kommen direkt von deinem Server, unterwegs brauchen sie also den [Fernzugriff](/de/remote/).

### Push ohne Abo

Diese Alarme kommen auch ohne Abo aufs Handy, alles andere bleibt in der Glocke und im Browser:

- **Gefahr zu Hause.** Ein [Sensor](#sensor-benachrichtigungen) für Rauch, Kohlenmonoxid, Gas, Hitze oder Wasser schlägt an.
- **Fernzugriff.** Er ist ausgefallen oder wieder da, oder der Server muss neu mit der camera.ui Cloud verbunden werden.
- **Aus der Cloud.** Neue Anmeldungen, geteilte Server und [ein Server, der offline ist](/de/remote/cloud#das-cloud-dashboard).

Diese Alarme sind ein Zusatz und brauchen eine funktionierende Internetverbindung. Einen Rauchmelder mit eigener Sirene ersetzen sie nicht.

## Push im Browser

Auch ohne App kann ein Browser Push direkt von deinem Server bekommen, camera.ui Cloud ist dafür nicht nötig. Schaltest du im Browser unter **Einstellungen → Benachrichtigungen** die Benachrichtigungen ein, ist auch **Dieses Gerät** an, und der Browser fragt nach der Erlaubnis. Danach schaltest du es mit **Dieses Gerät** an oder aus, und solange der Browser keine Erlaubnis hat, steht über den Schaltern ein Hinweis mit **Erlauben**. Der Browser steht als **Web Push** in der Geräteliste. Jeder Browser und jede Adresse des Servers wird einzeln angemeldet.

- **Ein vertrauenswürdiges Zertifikat.** Browser erlauben Push nur auf einer Adresse, deren Zertifikat sie vertrauen: deine eigene Domain mit [hochgeladenem Zertifikat](/de/remote/certificate) oder hinter einem [Reverse Proxy](/de/remote/reverse-proxy), oder die LAN-Adresse auf einem Computer, der das [heruntergeladene Zertifikat](/de/admin/system#zertifikate) installiert hat. Nach einer weggeklickten Zertifikatswarnung sagt **Dieses Gerät** das, statt den Schalter zu zeigen.
- **iPhone und iPad.** Nur in camera.ui auf dem Home-Bildschirm, ab iOS 16.4. Öffne den Server in Safari, wähle **Teilen → Zum Home-Bildschirm** und schalte Push in der hinzugefügten App ein.
- **Internet.** Dein Server gibt den Alarm an den Push-Dienst des Browser-Herstellers (Google, Mozilla, Apple oder Microsoft), er braucht also Internetzugang. Unterwegs ist der Alarm Ende-zu-Ende-verschlüsselt, das Bild lädt der Browser von deinem Server. Chrome und Edge unter Windows und Android zeigen es groß, Chrome auf dem Mac und Firefox klein neben dem Text. Safari zeigt kein Bild, auch nicht auf iPhone und iPad.
- **Brave.** Brave schaltet den nötigen Push-Dienst ab. Schalte unter `brave://settings/privacy` die Google-Dienste für Push-Nachrichten ein und danach **Dieses Gerät** wieder an.
- **Nicht doppelt.** Solange camera.ui in diesem Browser offen und im Vordergrund ist, erscheint der Alarm nur in der App. Die Desktop-App hat eigene Benachrichtigungen, dort fehlt der Schalter.

Abmelden schaltet Push für diesen Browser aus. Das gilt auch, wenn seine Sitzung anderswo endet, etwa über **Andere Geräte abmelden** oder ein neues Passwort, bis du dich dort wieder anmeldest.

## Push bleibt privat

Alarme werden Ende-zu-Ende-verschlüsselt, bevor sie deinen Server verlassen. camera.ui Cloud, Google und Apple leiten sie nur weiter und können sie nicht lesen. Hinweise, die camera.ui Cloud selbst schickt, sind nicht so verschlüsselt: eine neue Anmeldung, ein geteilter Server oder [ein Server, der offline ist](/de/remote/cloud#das-cloud-dashboard). Bilder und Clips, auch mit **Video in der Benachrichtigung**, lädt dein Handy direkt von deinem Server, die Cloud sieht also nie ein Bild.

## Deine Benachrichtigungseinstellungen

<Shot src="/img/notifications/notification-settings.png" alt="Benachrichtigungseinstellungen" />

**Einstellungen → Benachrichtigungen** gehört zu deinem Konto und gilt auf jedem Gerät, auf dem du dich anmeldest.[^device]

- **Hauptschalter.** Alle Benachrichtigungen an oder aus. Bei einem neuen Konto aus, die übrigen Bereiche erscheinen erst, wenn er an ist.
- **Dieses Gerät.** Zeigt auf dem Handy, ob es Push bekommt. **Dieses Gerät synchronisieren** richtet es wieder ein, nachdem du es aus der Geräteliste entfernt hast. In der Desktop-App schaltest du hier die nativen Benachrichtigungen für diesen einen Computer an oder aus. Im Browser schaltest du hier [Push im Browser](#push-im-browser) an oder aus.
- **Push auf diesem Gerät.** Nur in der Mobile-App, eine eigene Karte. **Stumm-Knöpfe** zeigt die zwei Knöpfe unter einem Kamera-Push. Auf iPhone und iPad legt **Sensoren im geöffneten Push** fest, ob sie immer bedienbar sind, nur beim Livebild bedienbar oder zu sehen oder aus.
- **Live-Bild bei Ereignissen.** Nur in der Desktop-App, eine eigene Karte. Siehe [Live-Bild am Computer](#live-bild-am-computer).
- **Ruhezeiten.** Nicht-kritische Alarme in einem täglichen Zeitfenster stummschalten. Kritische Alarme kommen trotzdem durch, und die In-App-Liste bleibt aktuell.
- **Glocke.** Was die Glocke auflistet und zählt: **Warnungen und Fehler**, **Kameras**, **Plugins**, **System**, **Automationen** und **Sensoren**, jeweils mit eigenem Schalter. Warnungen und Fehler richten sich nur nach ihrem eigenen Schalter, egal woher sie kommen. Was du ausschaltest, kommt weiter auf deinen Geräten an und bleibt in der ganzen Liste.
- **Systembenachrichtigungen.** Hinweise zu camera.ui selbst: Server- und App-Updates, Plugin-Updates, ein gescheitertes Update, ein Plugin, das abstürzt oder sich wieder fängt, ein Worker mit Kameras oder Plugins, der zwei Minuten offline ist und wiederkommt, ein Fernzugriff, der zehn Minuten ausfällt und wiederkommt,[^remote] und ein gescheitertes [geplantes Backup](/de/admin/backup#geplante-backups). Jeder Eintrag hat einen eigenen Schalter.[^admin]
- **Plugin-Benachrichtigungen.** Hinweise, die Plugins senden, etwa wenn eine Kamera offline geht oder der Speicher volläuft. Jedes Plugin hat einen eigenen Schalter. Tippst du auf einen Kamera-offline- oder -online-Alarm, öffnet sich das Log dieser Kamera, wo der Grund für den Ausfall meist zu sehen ist. Speicher-, Lizenz- und Cloud-Anmelde-Hinweise des NVR öffnen **Einstellungen → Aufnahmen**.
- **Sensor-Benachrichtigungen.** Welche Sensoren dich selbst benachrichtigen, siehe [Sensor-Benachrichtigungen](#sensor-benachrichtigungen).
- **Geräte.** Die Handys, Browser und anderen Ziele, an die deine Alarme gehen. Benenne eines um, pausiere es mit seinem Schalter oder entferne es ganz. Admins sehen auch die Geräte der anderen Konten und die Ziele der ganzen Installation, etwa die Notify-Ziele von Home Assistant. Diese richten sich nach den Einstellungen der Admins.

Alarme kommen in der [Instanzsprache](/de/admin/system#instanzsprache), für alle Konten gleich.

## Live-Bild am Computer

In der Desktop-App öffnet die Karte **Live-Bild bei Ereignissen** unter **Einstellungen → Benachrichtigungen** eine Kamera live in einem kleinen Fenster in einer Bildschirmecke, wenn ein Alarm für sie kommt. Das Fenster liegt über anderen Apps, auch über Apps im Vollbild, und nimmt nicht den Fokus. Es öffnet sich nicht, solange das Fenster der App im Vordergrund ist, und schließt sich, sobald die Kamera ein paar Sekunden nichts mehr erkannt hat.[^popup]

- **Position**, **Größe** und **Bildschirm.** Die Ecke, die Fenstergröße und ob die Fenster auf dem Hauptbildschirm erscheinen oder auf dem, auf dem das App-Fenster liegt.
- **Fenster.** Wie viele Kameras nebeneinander erscheinen. Weitere Kameras stapeln sich im letzten Fenster, ihre Bilder liegen in seiner unteren Ecke, ein Klick auf eines wechselt zu dieser Kamera. Schließt du ein Fenster, kommt die nächste Kamera aus dem Stapel.
- **Ton.** Standardmäßig aus. **Nur Türklingel** oder **Bei jedem Ereignis** startet das Fenster mit Ton, der Lautsprecher-Button im Fenster schaltet ihn um.
- **Kameras.** Welche Kameras ein Fenster öffnen dürfen. Leer heißt alle.
- **Vorschau zeigen** öffnet die Fenster mit deinen Kameras, damit du siehst, wo sie erscheinen.

Solange die Maus über einem Fenster ist, bleibt es offen, die Stecknadel hält es dauerhaft offen, ein Doppelklick öffnet die Kamera in der App. Bei mehreren Fenstern oder einem Stapel schließt **Alle schließen** alles auf einmal. Der Kameraname blendet nach ein paar Sekunden aus und kommt beim Überfahren zurück. Über das Tray-Symbol pausierst du die Fenster für eine oder acht Stunden. Solange die App läuft, steht der Computer auch in der Liste **Auf anderem Bildschirm abspielen** im Player deiner anderen Geräte, und eine dorthin gesendete Kamera öffnet sich in so einem Fenster, bis du es schließt. Senden braucht ein Admin-Konto.

## Worüber jede Kamera dich alarmiert

Jede Kamera hat eigene Benachrichtigungseinstellungen, in den [Einstellungen](/de/cameras/settings) der Kamera unter **Benachrichtigungen**:[^nvr]

- **Benachrichtigungen senden.** Der eigene Schalter der Kamera. Aus heißt, diese Kamera sendet nie einen Push, ihre Ereignisse landen aber weiter auf der Zeitleiste und in der App. Standardmäßig an.
- **Worüber du alarmiert wirst.** Legen die [Alarmzonen](/de/cameras/zones-and-masks#alarmzonen) der Kamera fest, nicht diese Einstellungen. Ohne Alarmzone alarmiert die Kamera bei allem, was sie erkennt. Zeichne eine, um es nach Typ und Bereich einzugrenzen.
- **Kameras ohne Objekterkennung.** Sie senden stattdessen **Bewegung erkannt** mit Bild, einmal pro Ereignis. Ihre [Bewegungszonen](/de/cameras/zones-and-masks#bewegungszonen) legen fest, wo Bewegung zählt, und die Sperrzeit gilt.
- **Welche Gesichter und Kennzeichen dich alarmieren.** Legen ebenfalls die [Alarmzonen](/de/cameras/zones-and-masks#wer-genau-und-welches-kennzeichen) fest. Eine Zone kann benennen, für wen sie meldet, mit Einträgen für unbekannte Gesichter und für alle Hinterlegten, und dasselbe für Kennzeichen. Nichts ausgewählt meldet für alle.
- **Bei Geräuschen melden.** Welche Geräusche, etwa Alarme oder Glasbruch.
- **Bei Sensoren melden.** Welche Sensor-Trigger eine Benachrichtigung schicken, etwa eine Türklingel, ein Kontakt, ein Schloss oder ein Rauchmelder. Geräte wie Schalter, Lichter oder Ventilatoren melden, wenn sie eingeschaltet werden, siehe [die Kaskade](/de/detection/motion#die-kaskade), wann welcher Sensor zählt.
- **Geschwindigkeit.** Wie lange auf ein gutes Bild gewartet wird. **Sofort** sendet sofort, mit Bild nur, wenn schon eines da ist. **Ausgewogen** (Standard) wartet bis zu 2 Sekunden, **Beste** bis zu 4. Mit **Ausgewogen** oder **Beste** wartet eine Kamera, die selbst erkennt und eine Objekt- oder Alarmzone hat, bis zu 5 Sekunden, bis die [Objekt-Assistenz](/de/cameras/zones-and-masks) das Objekt gefunden hat. Ein erkanntes Gesicht sendet immer sofort, das Bild wird danach leise nachgereicht. Mit **Moment Pushes** geht ein Erkennungs-Push einmal am Ende des Moments raus, für ihn gilt diese Einstellung nicht.
- **Sperrzeit (Sekunden).** Eine Ruhephase nach einem Alarm. Standardmäßig 30 Sekunden, bis zu 600. Türklingel und Alarme umgehen sie.
- **Video in der Benachrichtigung.** Hängt einen kurzen Clip des Moments an den Push. Auf dem iPhone spielt er direkt in der Benachrichtigung, auf Android animiert die aufgeklappte Benachrichtigung den Clip Bild für Bild,[^androidframes] und der In-App-Alarm öffnet mit einem Player. Nutzt die niedrigste aufgezeichnete Qualität. Standardmäßig aus.
- **Sensoren im geöffneten Push.** Was du im [geöffneten Push auf dem iPhone](#der-geöffnete-push-auf-dem-iphone) schaltest. **Automatik** nimmt die Sensoren der Kamera und ihres Raums, **Eigene Auswahl** bis zu sechs aus allen Räumen, in der Reihenfolge, in die du sie ziehst. Eine leere Auswahl zeigt keine. Gilt für alle Konten und Handys.

## Pushes mit KI-Beschreibung

Mit aktivierten [KI-Beschreibungen](/de/detection/genai-descriptions) trägt der Alarm das, was die KI gesehen hat, statt eines nackten „Person erkannt".[^ai] Das ist **Moment Pushes** in den Einstellungen der Kamera, und der Alarm wartet auf die Beschreibung. Klingeln und Alarme kommen weiterhin sofort, und antwortet das Modell nicht rechtzeitig, geht stattdessen der normale Erkennungs-Push raus.

**Push Timing** entscheidet, wie oft ein lebhaftes Ereignis bei dir ankommt:

- **Per Moment.** Jeder Moment pusht, sobald seine Beschreibung fertig ist. Das ist der Standard.
- **Per Event.** Die Beschreibungen sammeln sich und ein Push geht raus, nachdem die Szene eine Weile ruhig war. Tippen öffnet den Beginn des Ereignisses.

In diesem Modus geht jeder Push einmal raus und bleibt, wie er ist. Ohne **Moment Pushes** wird ein Alarm, der schon auf dem Sperrbildschirm liegt, leise aktualisiert, wenn etwas Besseres kommt, ein erkannter Name oder ein schärferes Bild, ohne erneut zu summen.

## Sensor-Benachrichtigungen

Alarmsensoren, Schlösser und Klingeln benachrichtigen dich auch ohne Kamera. Die Karte **Sensor-Benachrichtigungen** in deinen [Benachrichtigungseinstellungen](#deine-benachrichtigungseinstellungen) listet jeden Sensor, der das kann, jeden mit eigenem Schalter.

- **Von Anfang an an.** Rauch-, Kohlenmonoxid-, Gas-, Hitze- und Wassermelder, Alarmanlagen, Schlösser und Klingeln. Alles andere, etwa Kontakte, Bewegungsmelder oder Garagentore, bleibt aus, bis du es einschaltest.
- **Was meldet.** Ein Alarmsensor, der auslöst, eine ausgelöste Alarmanlage und ein Klingeln, als [kritische Alarme](#kritische-alarme). Ein Schloss, wenn es ab- oder aufschließt oder klemmt. Die erste Meldung eines Sensors nach dem Hinzufügen benachrichtigt nicht, und derselbe Zustand meldet höchstens einmal pro Minute, Alarme jedes Mal.
- **Über eine Kamera.** Ein Sensor, der eine Kamera auslöst, deren **Bei Sensoren melden** seinen Typ enthält, meldet über diese Kamera, mit Bild (siehe [Worüber jede Kamera dich alarmiert](#worüber-jede-kamera-dich-alarmiert)). Seine Zeile nennt die Kamera und hat keinen Schalter. Die eigene Bewegungserkennung einer Kamera steht nicht in der Liste, sie meldet über die Kamera.
- **Bedingungen.** Für „nur nachts“ oder „nur wenn niemand zu Hause ist“ nimm eine [Automation](/de/automations/). **Automation erstellen** in den Einstellungen des Sensors auf der [Sensoren-Seite](/de/sensors/setup#die-sensoren-seite) legt eine an, in der der Sensor schon eingetragen ist.

Der Alarm trägt Namen und Raum des Sensors, ein Tipp darauf öffnet den Verlauf des Sensors.

## Kritische Alarme

**Kritische Alarme**, etwa ein Türklingel-Läuten oder ein Alarm, werden sofort zugestellt und ignorieren sowohl die Sperrzeit als auch die Ruhezeiten.

[^license]: Push-Benachrichtigungen an die Mobile-Apps erfordern ein aktives camera.ui-Abo, bis auf [wenige wichtige Alarme](#push-ohne-abo).
[^device]: Die Zeile **Dieses Gerät** und die Karten **Push auf diesem Gerät** und **Live-Bild bei Ereignissen** sind die Ausnahme. Sie betreffen nur das Handy, den Computer oder den Browser, an dem du gerade bist.
[^popup]: Nur solange die App läuft. Unter Windows und Linux beendet Schließen des Fensters die App, außer [In den Tray schließen](/de/install/desktop#das-tray-symbol) ist an.
[^admin]: Den Bereich mit den Systembenachrichtigungen sehen nur Admins.
[^remote]: camera.ui prüft die Verbindung zur camera.ui Cloud und den eigenen Cloudflare-Tunnel. Eine eigene Domain hinter deinem Proxy prüft camera.ui nicht.
[^nvr]: Das Senden übernimmt das NVR-Plugin, eine Kamera ohne Plugin speichert die Einstellungen also und nutzt sie, sobald eins installiert ist.
[^ai]: KI-Beschreibungen stammen vom NVR-Plugin. Schalte sie in dessen Einstellungen ein.
[^androidframes]: Android-Benachrichtigungen können kein Video abspielen, deshalb zieht die aktuelle App Einzelbilder aus dem Clip und blättert sie durch. Antippen öffnet weiterhin die Aufnahme.
