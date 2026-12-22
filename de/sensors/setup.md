---
title: Sensoren einrichten
---

# Sensoren einrichten

Die meisten Sensoren stammen von [Plugins](/de/plugins/): Du aktivierst das liefernde Plugin und den Sensor in den Einstellungen der Kamera. Jeder Sensor, auch die ohne Kamera, wird auf der **Sensoren**-Seite verwaltet. Beides erfordert Admin-Rechte.

## Den Plugins-Tab öffnen

Der **Plugins**-Tab in den [Einstellungen](/de/cameras/settings) einer Kamera ist in Kategorien gegliedert:

- **Erkennung.** Die Detektoren: Bewegung, Objekt, Audio, Gesicht, Gesichtserkennung, Personen-Wiedererkennung, Segmentierung, Kennzeichen und CLIP.
- **Zubehör.** Steuerbares Zubehör und Zustandssensoren, etwa Lichter, Schlösser, Schalter, Sirenen und Kontaktsensoren.
- **Kern.** PTZ und Batterie. Eine Kamera nutzt jeweils einen davon.
- **Hub.** Smart-Home- und Plattform-Integrationen, etwa eine HomeKit-Bridge.
- **Mehr.** Ganze Plugins für diese Kamera aktivieren oder deaktivieren.

Eine Kamera, die über ein Plugin hinzugefügt wurde (etwa ONVIF oder Reolink), hat zusätzlich eine Kategorie für dieses Plugin mit dessen Einstellungen.

<Shot src="/img/sensors/plugins-tab.png" alt="Plugins-Tab der Kamera-Einstellungen" />

## Sensoren für die Kamera wählen

Wähle innerhalb einer Kategorie einen **Sensor-Typ**. Die Zeile darunter zeigt, woher die Sensoren dieses Typs kommen: die Plugins, die unter **Mehr** für diese Kamera an sind, und **Virtuell** für [virtuelle Sensoren](/de/sensors/virtual). Wähl eins davon, um seine Sensoren zu sehen. Wählst du einen Sensor, zeigt er seine Einstellungen, wählst du ihn nochmal, setzt oder entfernst du seinen Haken. Ein Haken heißt, die Kamera nutzt den Sensor:

- **Erkennung.** Der Sensor mit Haken ist die Quelle von Ereignissen und Aufnahmen. Jeder Typ hat eine, ein Haken bei einem anderen ersetzt sie. Ein eigener Detektor der Kamera ohne Haken zeigt weiter, was die Kamera meldet, und kann [Automationen](/de/automations/) auslösen.
- **Kern.** Ein PTZ und eine Batterie, ein Haken bei einem anderen ersetzt den bisherigen.
- **Zubehör.** Was einen Haken hat, erscheint an der Kamera, beliebig viele.

**Sensor zuweisen** bringt einen übernommenen Sensor des gewählten Typs und Plugins an diese Kamera, etwa einen Belegungssensor aus Home Assistant oder einen virtuellen. Der Knopf ist nur da, solange es so einen Sensor noch gibt. Einen noch nicht übernommenen fügst du zuerst auf der [Sensoren-Seite](#die-sensoren-seite) hinzu, dort nimmst du einen Sensor auch wieder von der Kamera.

Ein Sensor, der neu an eine Kamera kommt, bekommt einen Haken, wenn ihm nichts Konkurrenz macht: Zubehör immer, PTZ, Batterie oder ein Detektor, wenn er der einzige seines Typs ist. Bei mehreren wartet die Kamera auf deine Wahl, und camera.ui ändert eine Wahl nie von sich aus. Ein Sensor, den die Kamera nutzt, erscheint in der **Sensoren**-Liste, wo du ihn umbenennen kannst.

Eine Türklingel, die einer Kamera zugewiesen ist, startet bei jedem Läuten ein Kamera-Ereignis, ohne dass du sie unter Erkennung aktivieren musst.

## Einstellungen konfigurieren

Plugin-Einstellungen für diese Kamera und Einstellungen pro Sensor erscheinen an derselben Stelle als Formular. Änderungen wirken sofort.

Aktivierte Sensoren erscheinen in der Übersicht der Kamera und auf dem Video. Siehe [Steuerung & Status](/de/sensors/controls), um sie zu nutzen, und [PTZ & Autotrack](/de/sensors/ptz) für PTZ-Kameras.

## Die Sensoren-Seite

Die Seite hat zwei Listen. **Übernommene Sensoren** hält alles, was camera.ui verwaltet, von Plugins bereitgestellte und virtuelle. Sensoren, die an eine Kamera gebunden sind, etwa ihre eigene Sirene oder die Detektoren eines KI-Backends, stehen nur darin, wenn die Kamera sie nutzt. Der Filter im Suchfeld wählt die Sensortypen, die die Liste zeigt. Die Analysestufen von Erkennungs-Plugins, etwa Gesichtserkennung und CLIP, bleiben ausgeblendet, bis du sie dort einschaltest. Der Einstellungs-Button neben dem Suchfeld enthält **Nur aktive Kamera-Sensoren zeigen** (standardmäßig an) und **Kamera-Sensoren ausblenden**. Um beim Aufräumen alles zu sehen, schalte beides aus und wähl im Filter **Alle Typen**.

Jede Zeile zeigt Verbindungsstatus, Name, **ID**, Typ, Raum, lieferndes Plugin und zugewiesene Kameras. Die ID ist die Adresse des Sensors in seinem Quellsystem (bei Home Assistant die Entity-ID) und unterscheidet gleichnamige Sensoren; die Suche findet sie auch. Sie ist ein Etikett, keine Identität: Benennst du die Entität in Home Assistant um, behält der Sensor Kameras, Automationen und Verlauf, nur die ID ändert sich. Selbst angelegte Sensoren haben keine.

Der Punkt vor dem Namen zeigt einen von vier Zuständen: verbunden, nicht verbunden (das Plugin ist gestoppt), nicht verfügbar (das Plugin läuft, erreicht den Sensor aber nicht, die Quelle meldet ihn als nicht verfügbar, oder, bei einem eigenen Sensor einer Kamera, die Kamera ist offline) und in der Quelle entfernt (die Entität wurde dort gelöscht). Von allein wird nichts gelöscht: Ein entfernter Sensor bleibt, bis du ihn löschst, damit nichts, was auf ihn verweist, still kaputtgeht. Ein Schloss neben der Kamera markiert Kamera-Hardware, ein durchgestrichenes Auge einen fürs Smart Home ausgeblendeten Sensor, und das Icon leuchtet, solange der Sensor aktiv ist.

Ein [Gerät](/de/sensors/#geräte) steht als eine Zeile mit der Zahl seiner Sensoren da, ein Klick listet sie auf. Ein Auge mit Minus markiert ein Gerät, von dem einige Sensoren ausgeblendet sind. **Bearbeiten** im Menü der Zeile benennt das Gerät um, zeigt Hersteller, Modell, Firmware und Seriennummer, setzt den Raum all seiner Sensoren oder gibt alle auf einmal frei; Sensoren, die du über die Auswahl in ein freigegebenes Gerät übernimmst, sind gleich mit freigegeben. Ein Klick auf einen seiner Sensoren öffnet dessen Einstellungen. Löschst du ein Gerät, gehen seine Sensoren mit.

Derselbe Sensor an mehreren Kameras, etwa der Gesichts- oder Kennzeichen-Sensor eines Erkennungs-Plugins oder die Sirene eines Kamera-Plugins, steht als eine Zeile mit der Zahl der Kameras da. Ein Klick listet die Kameras auf, ein Klick auf eine Kamera öffnet die Einstellungen dieses Sensors. Der Punkt zeigt den schlechtesten Zustand unter ihnen.

**Entdeckt** listet, was Plugins gefunden haben, mit Name, ID, Typ, Raum und Plugin. Von allein wird nichts übernommen: Ein Plugin wie Home Assistant bietet alles an, was es versteht, und überlässt dir die Auswahl. Übernimmst du einen Sensor, fragt camera.ui nach Name, Raum, Kameras und Freigabe, bei einem Gerät nach Name, Raum und Freigabe. Der Raum aus dem Plugin ist schon ausgewählt, und einen Raum, den camera.ui noch nicht hat, legt es beim Hinzufügen an. Viele auf einmal übernommene Sensoren kommen ohne diese Einstellungen und nehmen den Raum aus dem Plugin. Übernommene Sensoren wandern in die Liste darüber. Ein Gerät, das ein Plugin findet, ist eine Zeile: Übernimmst du es, kommen alle seine Sensoren mit, der Pfeil listet sie zum einzelnen Übernehmen auf, und im Auswahlmodus lassen sich einzelne Sensoren abwählen. **Ausblenden** im Menü einer Zeile blendet einen Sensor aus, den du nicht willst, **Ausgeblendete Sensoren anzeigen** holt ihn zurück. Ausgeblendete Sensoren gehören zu deinem Konto. Die Punkte unten rechts wählen in beiden Listen aus, um mehrere entdeckte Sensoren auf einmal zu übernehmen oder auszublenden, oder übernommene zu löschen oder zu gruppieren. **Neu scannen** fragt die Plugins erneut; die Liste aktualisiert sich auch von selbst, solange die Seite offen ist.

<Shot src="/img/sensors/sensors-page.png" alt="Sensoren-Seite mit allen Sensoren" />

Klicke auf eine Zeile, um den Sensor zu bearbeiten:

- **Name.** Wie der Sensor überall erscheint. In einem Gerät ist das sein eigener Name hinter dem Gerätenamen.
- **ID.** Die Adresse des Sensors in dem System, aus dem er kommt, schreibgeschützt. Wird nur gezeigt, wenn der Sensor eine hat.
- **Raum.** Wo der Sensor ist. Ein Sensor aus Home Assistant bringt seinen Bereich mit, und setzt du ihn im [Grundriss](/de/cameras/floor-plan), wird der Raum mitgesetzt. Die eigenen Sensoren einer Kamera sind im Raum ihrer Kamera. Ohne Raum ist ein Sensor wie eine Kamera in **Standard**, und ein gelöschter Raum gibt seine Sensoren ebenfalls an **Standard** ab.
- **Zugewiesene Kameras.** Wähle beliebig viele Kameras. Der Sensor erscheint bei diesen Kameras und kann deren Erkennung auslösen. Kamera-Hardware ist fest an ihre Kamera gebunden und lässt sich nicht umziehen.
- **Sensor freigeben.** Ob der Sensor in HomeKit, Home Assistant und MQTT erscheint.
- **Benachrichtigungen.** Für Sensoren, die [selbst benachrichtigen](/de/notifications/#sensor-benachrichtigungen) können. **Benachrichtigungs-Einstellungen** öffnet deine Auswahl der Sensoren, **Automation erstellen** eine neue Automation mit dem Sensor als Auslöser.

Ein virtueller Sensor hat hier auch seine Fähigkeiten und sein Gerät, siehe [Virtuelle Sensoren](/de/sensors/virtual). Steuerbare Sensoren lassen sich direkt in diesem Dialog bedienen.

Im Menü einer Zeile:

- **Verlauf.** Die aufgezeichneten Änderungen des Sensors der letzten 24 Stunden, der letzten 7 Tage oder alle, als Diagramm: eine Linie für jeden Messwert, ein farbiges Band für jeden Zustand. Zeig auf das Diagramm oder fahr mit dem Finger darüber, um jeden Wert zu diesem Zeitpunkt abzulesen. Der Listen-Button zeigt die Änderungen einzeln.
- **Sensor löschen.** Jeder übernommene oder virtuelle Sensor, verbunden oder nicht. Nur die Hardware-Sensoren einer Kamera lassen sich nicht löschen, solange ihre Kamera verbunden ist, sie kämen mit ihr zurück.[^delete]

## Virtuelle Sensoren

Sensoren ohne Plugin dahinter legst du auf der **Sensoren**-Seite an, siehe [Virtuelle Sensoren](/de/sensors/virtual).

[^delete]: Löschen entfernt den Sensor und seine Zuweisungen. Ein gelöschter übernommener Sensor taucht wieder unter Entdeckt auf; übernimmst du ihn erneut, entsteht ein neuer Sensor, und alles, was auf den alten verwies (Automationen, Smart-Home-Freigaben), muss auf den neuen zeigen.
