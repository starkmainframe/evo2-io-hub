# Changelog

## 2026-12-22

- Trigger-basierte COP-Template-Sensoren (`homeassistant/cop-beispiel-templates.yaml`) ergänzt: Lauf-Tracker, letzter Heizlauf, letzter gültiger Heizlauf.
- Zapfung über Speichertemperatur-Abfall ≥ 0,5 K statt über jeden Impuls des Hauptwasserzählers. Kaltwasser-Impulse ohne Temperaturabfall lassen den Lauf gültig.
- COP-Sensoren mit `state_class: measurement` liefern `none`, solange kein gültiger Zahlenwert vorliegt.
- Speicherkennzahlen 270 l (`0.31395 kWh/K`) und 200 l (`0.23256 kWh/K`) dokumentiert; optionaler Steckdosen-kWh-Zähler und optionaler Wasserzähler.
- Lovelace-Karte `dashboard/ae-explorer-card.js` auf Explorer EVO2 **1.2.1** aktualisiert (COP-Anzeige, optionale Kachelhöhe).

## 2026-12-17

- Erstes öffentliches Repo: Firmware-Konfiguration, Anleitungen und Dashboard-Kacheln mit Explorer EVO2 1.1.0.
