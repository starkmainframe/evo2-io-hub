# 8. Optional: COP-Schätzung je Heizlauf

Die EVO 2 liefert keinen fertigen COP. Die Template-Sensoren in [`homeassistant/cop-beispiel-templates.yaml`](../homeassistant/cop-beispiel-templates.yaml) schätzen ihn aus **Speicher-ΔT** und **Strom** eines abgeschlossenen Heizlaufs. Das ist eine Näherung, kein Laborwert: Schichtung im Speicher, Zapfung und die 5-Minuten-Abfrage des Hubs begrenzen die Genauigkeit.

Die Lovelace-Karte **Explorer EVO2 1.2.1** kann den Sensor `sensor.bwwp_cop_letzter_gueltiger_heizlauf` anzeigen (Feld **COP-Sensor**).

## Sensoren

| Entität | Rolle |
|---|---|
| `sensor.bwwp_cop_lauf_tracker` | Merkt sich Start, Höchsttemperatur, Temperaturabfall, Strom und optional Wasserzähler während eines Laufs. Zustand: `idle` oder `running`. |
| `sensor.bwwp_cop_letzter_heizlauf` | COP des zuletzt beendeten Laufs. Bei ungültigem Lauf ist der Zustand leer (`none`), die Attribute erklären den Grund. |
| `sensor.bwwp_cop_letzter_gueltiger_heizlauf` | Letzter Lauf mit gültigem COP. Diesen Sensor in der Dashboard-Karte verwenden. |

Alle drei sind **trigger-basiert**: sie rechnen beim Start/Stopp von Wärmepumpe oder Heizstab und bei Temperaturänderungen des `water_heater`.

## Rechnung

`Q_th = ΔT · c`, `COP = Q_th / E_el`

`c` ist die Speicherkennzahl:

| Speicher | kWh/K |
|---|---|
| **270 l** | **0.31395** |
| **200 l** | **0.23256** |

In der YAML ist 270 l voreingestellt (`kwh_pro_k: 0.31395`). Bei 200 l beide Vorkommen von `kwh_pro_k` auf `0.23256` setzen.

**Temperatur:** Attribut `current_temperature` von `water_heater.bwwp_io_homecontrol_bwwp_warmwasser`. Fehlt das Attribut, optional `temp_fallback_entity` setzen.

**Strom:** Standard ist `sensor.bwwp_io_homecontrol_bwwp_energie`. Optional `steckdose_kwh_entity` auf einen externen kWh-Zähler (Steckdose) setzen; der hat Vorrang, sobald er einen Zahlenwert liefert. Wh-Zähler werden nach kWh umgerechnet.

**Wasserzähler (optional):** `wasserzaehler_entity` auf den Hauptwasserzähler setzen und den zugehörigen Trigger in der YAML aktivieren. Liter und m³ werden erkannt.

## Zapfung: Temperaturabfall ≥ 0,5 K

Während `running` merkt der Tracker:

- `peak_temp`: höchste Speichertemperatur seit Laufbeginn (Startwert = Starttemperatur)
- `max_drop_k`: größter Abfall unter `peak_temp`, `round(peak_temp - current_temp, 2)`, Start `0.0`
- `temp_drop_detected`: `true`, sobald `max_drop_k >= 0.5`

Am Laufende wird der Lauf **nur** wegen Warmwasserentnahme verworfen, wenn `temp_drop_detected` wahr ist:

- mit Wasserzähler-Impuls: `Zapfung erkannt (+X l am Wasserzähler, Temp-Abfall Y K)`
- ohne Impuls: `Temperaturabfall während des Laufs (Y K)`

0,1–0,2 K Sensorrauschen bleibt unter der Schwelle.

Ein Impuls am **Hauptwasserzähler** allein verwirft den Lauf **nicht**. Eine WC-Spülung zieht oft 10–20 l **Kaltwasser**; der Speicher selbst kühlt dabei nicht um 0,5 K. Früher hat schon `> 0 l` während des Heizens den COP-Lauf ungültig gemacht und solche Kaltwasser-Ereignisse fälschlich als Zapfung gewertet.

Wenn der Zähler tickt (`wasser_delta_l > 0`), die Temperatur aber **nicht** um ≥ 0,5 K fällt, bleibt der Lauf gültig mit

`datenqualitaet: "ok (kaltwasser/kein Temp-Abfall, +X l)"`.

`sensor.bwwp_cop_letzter_heizlauf` zeigt `wasser_delta_l`, `max_drop_k` und `temp_drop_detected`.  
`sensor.bwwp_cop_letzter_gueltiger_heizlauf` zeigt `wasser_delta_l` und `max_drop_k`.

Weitere Verwerfgründe: unvollständige Sensordaten, kein Temperaturanstieg, Strom unter 0,05 kWh.

## Zahlenwerte und `none`

Beide COP-Sensoren haben `state_class: measurement`. Ohne gültigen COP muss das `state`-Template `{{ none }}` liefern. Die Zeichenkette `unavailable` ist dort ungültig und erzeugt in Home Assistant `Received invalid sensor state`.

## Einbinden

1. Platzhalter-IDs in der YAML an die eigenen Entitäten anpassen.
2. Datei z. B. als Package laden:

```yaml
homeassistant:
  packages:
    bwwp_cop: !include homeassistant/cop-beispiel-templates.yaml
```

3. Template-Entitäten neu laden oder Home Assistant neu starten.
4. In der Karte `cop: sensor.bwwp_cop_letzter_gueltiger_heizlauf` setzen (siehe [Dashboard-Kacheln](05-dashboard-kacheln.md)).

Die IDs in der Beispiel-YAML passen zu den Gerätenamen aus [Schritt 4](04-water-heater-ota.md). Weicht der Gerätename ab, die IDs entsprechend ändern.
