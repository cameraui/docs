---
title: Sensoren & Zubehör
---

# Sensoren & Zubehör

Ein **Sensor** ist jede Nicht-Video-Fähigkeit in camera.ui: eine Erkennung, ein Umgebungswert oder ein steuerbares Zubehör. Die meisten Sensoren stammen von [Plugins](/de/plugins/); virtuelle Sensoren erstellst du selbst.

Jeder Sensor ist ein eigenes Objekt. Er behält Name, Einstellungen und Verlauf, egal an welchen Kameras er hängt, und kann einer Kamera zugewiesen sein, mehreren oder gar keiner.

## Sensor-Typen

- **Erkennung.** Bewegung, Objekt, Audio, Gesicht, Kennzeichen und semantisch (CLIP). Diese behandeln wir unter [Erkennung & KI](/de/detection/).
- **Umgebung & Zustand.** Kontakt, Temperatur, Feuchtigkeit, Belegung, Rauchmelder, Wassersensor, Batterie, Gasmelder, Kohlenmonoxid, CO₂, Hitze, Kälte, Vibration, Sabotage, Glasbruch, Problem, Strom, Helligkeit und Luftqualität. Diese sind read-only.
- **Anwesenheit.** Ob eine Person zuhause ist, und unterwegs die Zone. Read-only.
- **Taster und Zutritt.** Ein Taster meldet jeden Druck, einmal, zweimal oder lang, ein Zutrittsleser jeden Versuch an der Tür und ob er gewährt wurde. Beide sind read-only und dienen als Trigger für [Automationen](/de/automations/).
- **Zubehör.** Licht, Schalter, Steckdose, Schloss, Sirene, Gong, Display, Garage, Abdeckung, Thermostat, Ventilator, Luftbefeuchter, Luftreiniger, Warmwasserbereiter, Saugroboter, Mähroboter, Mediaplayer, Ventil, Szene, Alarmanlage und Türklingel. Diese lassen sich steuern.
- **PTZ.** Schwenken, Neigen und Zoomen. Siehe [PTZ & Autotrack](/de/sensors/ptz).

## Kamera-Hardware und eigenständige Sensoren

- **Kamera-Hardware.** Das Plugin der Kamera registriert sie auf genau dieser Kamera: ihre Klingeltaste, ihr Spotlight, ihre Sirene oder ihre Batterie. Die Zuweisung ist fest; auf eine andere Kamera verschieben geht nicht.
- **Eigenständig.** Alles andere, vom Smart-Plug einer Integration bis zum selbst erstellten virtuellen Sensor. Welchen Kameras er gehört, entscheidest du auf der **Sensoren**-Seite. Ein zugewiesener Sensor erscheint bei diesen Kameras und kann deren Erkennung auslösen, siehe [die Kaskade](/de/detection/motion#die-kaskade).

Löschst du eine Kamera, gehen ihre Kamera-Hardware-Sensoren mit. Ein eigenständiger Sensor, der ihr zugewiesen war, bleibt und verliert nur die Zuweisung.

## Geräte

Ein Plugin kann die Sensoren eines physischen Geräts bündeln, etwa Kontakt und Temperatur eines Türsensors. Sie bleiben eigene Sensoren mit eigenen Kameras, Einstellungen und Verlauf, tragen aber den Gerätenamen vor ihrem eigenen: „Flur Temperatur“. Ein Sensor, der für das ganze Gerät steht, etwa der Kontakt eines Türsensors, heißt nur wie das Gerät. Ein Plugin bündelt die Sensoren, die es liefert, [virtuelle Sensoren](/de/sensors/virtual#in-ein-gerät-gruppieren) bündelst du selbst. Sensoren verschiedener Plugins teilen sich nie ein Gerät, und Kamera-Hardware gehört immer zu ihrer Kamera. Die Batterie eines Geräts zeigt ihren Ladestand in der Zeile des Geräts auf der **Sensoren**-Seite und geht als Batterie des Geräts mit nach HomeKit und Home Assistant.

## Sensoren einrichten und nutzen

Plugin-Sensoren werden pro Kamera aktiviert, und jeder Sensor wird auf der **Sensoren**-Seite verwaltet, wo Integrationen unter **Entdeckt** anbieten, was sie finden. Siehe **[Sensoren einrichten](/de/sensors/setup)** und **[Steuerung & Status](/de/sensors/controls)**, um Status zu lesen und Zubehör zu bedienen.

Virtuelle Sensoren brauchen kein Plugin, siehe **[Virtuelle Sensoren](/de/sensors/virtual)**.

## Freigabe ins Smart Home

Jeder Sensor hat einen Schalter **Sensor freigeben**. Freigegebene Sensoren erscheinen in HomeKit, Home Assistant und MQTT, die Sensoren eines Geräts dort als ein Gerät; schalte ihn aus, um einen Sensor nur in camera.ui zu behalten. PTZ und Batterie einer Kamera laufen immer über ihre Kamera und haben keinen Schalter.

## In Automationen

Sensoren können [Automationen](/de/automations/) auslösen, etwa ein öffnender Kontakt, und Automationen können Zubehör wie ein Licht bedienen.
