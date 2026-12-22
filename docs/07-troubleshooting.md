# 7. Fehlersuche

## Display bleibt dunkel

- Nach 5 Minuten ohne Änderung schaltet das Display ab – das ist normal. Es geht bei der nächsten Änderung (WLAN/IP/API-Status) wieder an, oder nach einem Neustart (dann zuerst der Bootscreen).
- Prüfen, ob der Heltec Strom hat (orange LED).
- Nach einem Firmware-Update ohne Display-Code bleibt das Display dunkel. Die YAML in diesem Repo enthält den Display-Code (`# --- display: begin ---` bis `end`).

## Fallback-AP erscheint nicht

- 1–2 Minuten warten. Ist der Heltec schon mit einem WLAN verbunden, öffnet er keinen AP.
- Falsches AP-Passwort: `fallback_ap_password` aus der `secrets.yaml` (separater Download-Link von Christian).

## Home Assistant findet den Hub nicht / API-Schlüssel wird abgelehnt

- IP vom Display nehmen statt `bwwp-evo2-torge.local` (mDNS geht nicht über Netzgrenzen).
- API-Schlüssel exakt kopieren (Base64, endet oft mit `=`).

## Koppeln schlägt fehl

- Log auf DEBUG ansehen, Timing: Kopplungsmodus an der EVO 2 starten, sofort **Discover & Pair**. Mehrere Versuche sind normal.
- Heltec näher an die EVO 2 stellen, Antenne angeschlossen?
- Ist die EVO 2 an eine Cozytouch-Bridge gebunden, antwortet sie nicht auf Discover & Pair.

## Entitäten „nicht verfügbar“

- **Luft-Sensoren**: ohne angeschlossene Fühler normal. Im Log steht dann `Found no devices!` bzw. `Index 0 out of range`.
- **water_heater & Co.**: Gibt es sie noch gar nicht, fehlt der Block aus Schritt 4. Sind sie „unavailable“, ist der Hub offline (WLAN?) oder die EVO 2 antwortet nicht (Funkreichweite, Kopplung).
- Nach dem OTA-Update kurz warten, HA verbindet sich neu.

## COP-Sensor bleibt leer / „Received invalid sensor state“

- Nach dem Einbinden der Templates zuerst einen vollständigen Heizlauf abwarten. Ohne gültigen Lauf liefern die COP-Sensoren bewusst keinen Zahlenwert.
- Im Log `Received invalid sensor state`: Die COP-`state`-Templates müssen `{{ none }}` liefern, niemals die Zeichenkette `unavailable`. Die Datei [`homeassistant/cop-beispiel-templates.yaml`](../homeassistant/cop-beispiel-templates.yaml) ist darauf ausgelegt.
- Lauf verworfen trotz WC-Spülung: prüfen, ob noch eine ältere Vorlage jeden Wasserzähler-Impuls wertet. Aktuell zählt ein Temperaturabfall von mindestens 0,5 K.
- Entitäts-IDs in der YAML müssen zu den eigenen Sensoren passen.

## OTA schlägt fehl

- IP prüfen, OTA-Passwort aus `secrets.yaml`.
- Notfalls per USB flashen: `esphome run firmware/bwwp-evo2-torge.yaml --device COM3` (bzw. `/dev/ttyUSB0`). Dabei **nicht** den ganzen Flash löschen, sonst sind WLAN-Daten weg.
