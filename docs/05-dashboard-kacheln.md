# 5. Dashboard-Kacheln „Explorer EVO2“

Zwei Kacheln für die EVO 2, beide aus einem lokalen JavaScript-Modul. Schnittbild, Symbole und Animationen sind eingebettet; HACS oder weitere Karten sind nicht nötig.

![Kacheln](../dashboard/Kacheln.png)

| Datei | Inhalt |
|---|---|
| [`dashboard/01-Schnittbild.yaml`](../dashboard/01-Schnittbild.yaml) | Schnittbild: Istwert, Sollregler, Wärmepumpe/Heizstab, Verlauf 24 h, Energie, Boost |
| [`dashboard/02-Kompakt.yaml`](../dashboard/02-Kompakt.yaml) | Kompakt: Status, Istwert, Sollwert, Boost |

## Einbau

1. **Entitäten prüfen.** Unter *Entwicklerwerkzeuge → Zustände* nach `bwwp` filtern und die echten IDs notieren.
2. **Modul kopieren.** `dashboard/ae-explorer-card.js` nach `/config/www/explorer-evo2/ae-explorer-card.js` legen. Wurde `www` neu angelegt, HA einmal neu starten. Dateien unter `/local/` sind ohne Login abrufbar – hier unkritisch, da nur Kartencode.
3. **Ressource registrieren.** *Einstellungen → Dashboards → ⋮ → Ressourcen* → hinzufügen: URL `/local/explorer-evo2/ae-explorer-card.js?v=1.1.0`, Typ **JavaScript-Modul**.
4. Dashboard neu laden. *Karte hinzufügen* → **Explorer EVO2** suchen und im visuellen Editor die Variante wählen, oder die YAML-Dateien über *Manuell* einfügen. Für das Schnittbild empfiehlt sich volle Breite.
5. **Entitäts-IDs anpassen.** Die YAML-Dateien enthalten **Platzhalter**. HA bildet die IDs aus Geräte- und Entitätsname; bei Gerätename „BWWP io-homecontrol Torge“ heißen sie z. B. `water_heater.bwwp_io_homecontrol_torge_bwwp_warmwasser`. Im visuellen Editor lassen sich die Entitäten einfach auswählen.

## Hinweise

- Die Animation folgt den Binärsensoren „Wärmepumpe läuft“ / „Heizstab läuft“.
- Der Hub fragt alle 5 Minuten ab, Änderungen können verzögert erscheinen.
- Sollwert, Boost usw. lassen sich über die Karte bedienen (mit Bestätigungsdialog). Mit `read_only: true` wird die Karte zur reinen Anzeige.
- Optionale Luftfühler: im Editor unter **Luftfühler** auswählen oder `intake:`/`exhaust:` in der YAML setzen. Die Karte erkennt Sensoren mit „Ansaug“/„Ausblas“ im Namen ggf. automatisch; die Firmware nennt sie „BWWP Luft Ansaug Temperatur“ und „BWWP Luft Auslass Temperatur“.
- Weitere Optionen: `history: false`, `animation: false`, `read_only: true`.
- „Custom element doesn't exist“: Ressource und Pfad prüfen, Browser-Cache leeren.
