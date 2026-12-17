# 4. water_heater-Block übernehmen und per OTA flashen

Geräte werden bei home_io_control in der YAML eingetragen. Nach dem Koppeln muss der Block aus dem Log also in die YAML, danach wird neu geflasht (OTA über WLAN).

## YAML anpassen

1. `firmware/bwwp-evo2-torge.yaml` und `firmware/4_heat_pump_invaders.png` in den ESPHome-Konfigurationsordner legen, dazu deine `secrets.yaml` (separater Download-Link von Christian).
2. Den Block aus dem Log unter der Zeile `# Nach dem Koppeln: hier den water_heater-Block aus dem Log einfügen …` einfügen.
3. Namen vergeben und **`io_model: explorer_v4`** ergänzen (wird im Log nicht mit ausgegeben, ist aber für die EVO 2 nötig).

Zielzustand, so läuft es bei der baugleichen Anlage (Adresse ist ein Platzhalter):

```yaml
water_heater:
  - platform: home_io_control
    name: "BWWP Warmwasser"
    io_device_id: "A1B2C3"          # <- deine Adresse aus dem Log
    io_device_type: domestic_hot_water
    io_subtype: 0
    io_model: explorer_v4
    status_poll_interval: 5min
    energy:
      name: "BWWP Energie"
    heat_pump_running:
      name: "BWWP Wärmepumpe läuft"
    electric_backup_running:
      name: "BWWP Heizstab läuft"
    heating_source:
      name: "BWWP Wärmequelle"
    boost:
      name: "BWWP Boost"
```

Mit genau diesen Namen entstehen die Entitäts-IDs, die in den Dashboard-Karten als Platzhalter stehen.

Die Kopplungs-Schalter (`discover_and_pair_button`, `accept_foreign_pairing`, `scan_paired_devices_button`) können danach raus, dürfen aber auch bleiben.

## Kompilieren und OTA flashen

- **ESPHome Device Builder:** YAML öffnen → **Install** → **Wirelessly**.
- **Kommandozeile:**
  ```bash
  esphome config firmware/bwwp-evo2-torge.yaml      # prüft die Konfiguration
  esphome run firmware/bwwp-evo2-torge.yaml --device <IP-des-Heltec>
  ```
  Das OTA-Passwort kommt aus `secrets.yaml`.

Nach dem Neustart erscheinen in HA die Entitäten **BWWP Warmwasser** (water_heater), **BWWP Boost**, **BWWP Energie**, **BWWP Wärmepumpe läuft**, **BWWP Heizstab läuft** und **BWWP Wärmequelle**.
Der Status wird alle 5 Minuten abgefragt; die erste Abfrage kann kurz dauern.

Ohne `io_model: explorer_v4` zeigt die Karte falsche Sollwerte, Boost steht scheinbar auf „an“ und Abwesenheit wird nicht erkannt.
