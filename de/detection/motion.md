---
title: Bewegungserkennung
---

# Bewegungserkennung

Bewegung ist die erste und günstigste Stufe der [Erkennung](/de/detection/). Sie achtet auf Veränderung im Bild und weckt, wenn sie Bewegung sieht, die schwerere KI. Für sich allein kann sie auch Aufnahmen und Benachrichtigungen auslösen.

## Eine Bewegungs-Engine wählen

camera.ui bietet mehrere Bewegungs-Plugins. Aktiviere eine pro Kamera in den [Einstellungen](/de/cameras/settings) unter dem Plugins-Tab (siehe [Sensoren einrichten](/de/sensors/setup)):

- **Rust Motion.** Schnell und effizient; ein guter Standard für die meisten Setups.
- **OpenCV.** Mehrere Algorithmen mit feiner Justierung.
- **OpenCL.** GPU-beschleunigt, für sehr geringe CPU-Last.
- **WASM Motion.** Plattformübergreifend per WebAssembly.
- **Pam Diff.** Leichtgewichtige Pixel-Differenz.
- **SMTP.** Für Kameras, die Bewegungsalarme per E-Mail senden, statt das Video zu analysieren.

## Empfindlichkeit justieren

<Shot src="/img/detection/detection-settings.png" alt="Erkennungs-Einstellungen pro Kamera" />

Jede Engine bietet eigene Einstellungen (etwa Fläche, Schwellwert und Weichzeichnung) in ihren Plugin-Einstellungen, mit „Zurücksetzen". Zwei Einstellungen liegen an der Kamera selbst, unter [Einstellungen → Erkennung](/de/cameras/settings):

- **Bewegungsauflösung.** Niedrig ist am schnellsten, mittel ausgewogen, hoch am genauesten.
- **Bewegungs-Timeout.** Wie lange Bewegung nach dem Stillstand „aktiv" bleibt (mindestens 10 Sekunden).

Wenn eine Kamera zu empfindlich ist (eine viel befahrene Straße, ein schwankender Baum), begrenze mit [Zonen](/de/cameras/zones-and-masks), wo Bewegung zählt.

Auch die eingeblendete Uhrzeit einer Kamera kann Bewegung auslösen, vor allem nachts und bei höherer Bewegungsauflösung. Das Zeichen dafür sind Bewegungs-Ereignisse ohne erkennbaren Anlass: Zeichne eine Bewegungszone, die die Ecke mit der Uhrzeit ausspart.

## Die Kaskade

Wenn Bewegung auslöst, startet sie die schwereren Detektoren (Objekt, Gesicht usw.). Du kannst diese Kaskade auch von anderen Sensoren starten lassen, etwa einem Tür-Kontaktsensor, der die Objekterkennung auslöst, unter **Sensor-Trigger** in den Erkennungs-Einstellungen der Kamera.

Jeder Sensor, der der Kamera zugewiesen ist, kann ein Trigger sein, außer reinen Messwerten wie Temperatur oder CO₂ und Displays. Er löst aus, sobald der Sensor aktiv wird:

- ein Alarmsensor wie Kontakt, Rauch- oder Wassermelder schlägt an, eine Türklingel oder ein Gong läutet, ein Taster wird gedrückt, ein Leser gewährt Zutritt
- ein Schloss wird entriegelt, ein Garagentor, eine Abdeckung oder ein Ventil öffnet, die Alarmanlage löst Alarm aus
- ein Licht, Schalter, eine Steckdose, ein Ventilator, Luftbefeuchter, Luftreiniger, Warmwasserbereiter oder Mediaplayer geht an, eine Sirene ertönt, eine Szene läuft
- ein Thermostat arbeitet, heizt oder kühlt etwa, ein Saugroboter saugt, ein Mähroboter mäht
- jemand kommt nach Hause, eine Batterie wird schwach, die Luftqualität wird schlecht
