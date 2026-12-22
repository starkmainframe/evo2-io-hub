# EVO 2 io-homecontrol Hub – Heltec WiFi LoRa 32 V3 für die Austria Email EVO 2

Hallo Torge! 🎂 Dieses Repo bringt deinen bereits geflashten **Heltec WiFi LoRa 32 V3** (io-homecontrol-Hub für deine Brauchwasser-Wärmepumpe **Austria Email EVO 2**, baugleich Atlantic Explorer V4) Schritt für Schritt bis zur Dashboard-Kachel in Home Assistant.

Der Heltec ist fertig geflasht, aber noch **unkonfiguriert**: kein WLAN, nicht mit der Wärmepumpe gekoppelt.
Beim Start zeigt das Display ca. 3 s den Easter-Egg-Bootscreen „Heat Pump Invaders“. 👾

## Deine Zugangsdaten

API-Schlüssel, OTA-Passwort, Fallback-AP-Passwort, io-System-Key und die Node-ID bekommst du **als separater Download-Link von Christian** (ZIP mit `secrets.yaml`).
Diese Werte gehören **nicht** in dieses öffentliche Repo. Lege `secrets.yaml` neben die Geräte-YAML in deinen ESPHome-Konfigurationsordner (Vorlage: [`firmware/secrets.example.yaml`](firmware/secrets.example.yaml)).
Zum Einrichten von WLAN und HA brauchst du nur das Fallback-AP-Passwort und den API-Schlüssel; die YAML selbst brauchst du erst für Schritt 4.

## Schritte

| # | Schritt | Anleitung |
|---|---|---|
| 1 | WLAN einrichten: Heltec per USB-C an den PC, https://web.esphome.io → WLAN eintragen (Alternativen: Fallback-AP, Improv BLE) | [docs/01-wlan.md](docs/01-wlan.md) |
| 2 | In Home Assistant einbinden (ESPHome-Integration, API-Schlüssel) | [docs/02-home-assistant.md](docs/02-home-assistant.md) |
| 3 | Mit der EVO 2 koppeln (Discover & Pair, ohne Cozytouch-Bridge) | [docs/03-pairing-evo2.md](docs/03-pairing-evo2.md) |
| 4 | `water_heater`-Block aus dem Log übernehmen + OTA flashen | [docs/04-water-heater-ota.md](docs/04-water-heater-ota.md) |
| 5 | Dashboard-Kacheln „Explorer EVO2“ | [docs/05-dashboard-kacheln.md](docs/05-dashboard-kacheln.md) |
| 6 | Optional: DS18B20-Temperaturfühler | [docs/06-temperaturfuehler.md](docs/06-temperaturfuehler.md) |
| 7 | Fehlersuche | [docs/07-troubleshooting.md](docs/07-troubleshooting.md) |
| 8 | Optional: COP-Schätzung je Heizlauf | [docs/08-cop-template-sensoren.md](docs/08-cop-template-sensoren.md) |

## Inhalt

- `firmware/bwwp-evo2-torge.yaml` – die Konfiguration, die auf deinem Heltec läuft (inkl. Bootscreen und optionaler DS18B20 an GPIO7). Alle Geheimnisse als `!secret`.
- `firmware/bwwp-evo2-hub.yaml` – gleiche Konfiguration mit generischem Gerätenamen und Platzhalter-Node-ID.
- `firmware/secrets.example.yaml` – Platzhalter für die secrets.
- `firmware/4_heat_pump_invaders.png` – Bootscreen (128×64, 1-bit), muss beim Kompilieren neben der YAML liegen.
- `dashboard/` – Kartenmodul `ae-explorer-card.js` (Explorer EVO2 1.2.1) und Karten-YAML für beide Varianten.
- `homeassistant/cop-beispiel-templates.yaml` – trigger-basierte COP-Template-Sensoren mit Platzhalter-Entitäten.
- [`CHANGELOG.md`](CHANGELOG.md) – Versionsstand von Karte, COP-Sensoren und Doku.

## COP je Heizlauf

Die Beispiel-Sensoren schätzen den COP aus Speicher-ΔT und Strom. Voreingestellt ist **270 l** (`0.31395 kWh/K`); für **200 l** gilt `0.23256 kWh/K`. Optional lassen sich ein externer Steckdosen-kWh-Zähler und ein Hauptwasserzähler einbinden.

Eine Warmwasserentnahme gilt erst bei einem Temperaturabfall von **mindestens 0,5 K** unter die bisherige Höchsttemperatur des Laufs. Impulse am Hauptwasserzähler allein (etwa eine WC-Spülung mit 10–20 l Kaltwasser) verwerfen den Lauf nicht. Details: [docs/08-cop-template-sensoren.md](docs/08-cop-template-sensoren.md).

Vorkompilierte Firmware-Binaries sind bewusst **nicht** enthalten, weil sie die einkompilierten Schlüssel enthalten.

## Voraussetzungen

- Home Assistant (bei dir schon vorhanden) mit der **ESPHome-Integration**.
- Zum späteren Ändern/OTA-Flashen: **ESPHome Device Builder** (HA Add-on) oder ESPHome ≥ 2026.6 auf dem PC (`pip install esphome`). Der erste Build lädt die Komponente von GitHub, also Internetzugang nötig.
- Heltec in Funkreichweite der EVO 2 (868 MHz), Antenne angeschlossen. **Nie ohne Antenne senden.**

## Danksagung / Komponenten

- io-homecontrol-Komponente: [laberning/home_io_control](https://github.com/laberning/home_io_control) (MIT-Lizenz, © Lars Berning und Mitwirkende), in der YAML auf Commit `1f37f36` gepinnt und beim Build automatisch geladen. Der Code ist hier nicht kopiert.
- [ESPHome](https://esphome.io)

## Lizenz

Eigene Dateien dieses Repos: [MIT](LICENSE). Die Komponente home_io_control steht unter ihrer eigenen MIT-Lizenz.
