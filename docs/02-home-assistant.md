# 2. In Home Assistant einbinden

1. **Einstellungen → Geräte & Dienste**. Der Hub **„BWWP io-homecontrol Torge“** sollte automatisch unter *Entdeckt* auftauchen.
   Sonst: **Integration hinzufügen → ESPHome**, Host `bwwp-evo2-torge.local` oder die IP vom Display, Port 6053.
2. Wenn nach dem **Verschlüsselungsschlüssel** gefragt wird: `api_key` aus deiner `secrets.yaml` eintragen (separater Download-Link von Christian).
3. Bereich zuweisen, fertig.

Danach gibt es u. a. diese Entitäten:

| Entität | Zweck |
|---|---|
| Button **Discover & Pair** | Wärmepumpe koppeln (Schritt 3) |
| Sensor **Last Pairing Result** | Ergebnis des letzten Kopplungsversuchs |
| Switch **Recover System Key** | nur falls die EVO 2 an einer Cozytouch-Bridge hängt (hier nicht nötig) |
| Button **Scan Paired Devices** | Geräte auflisten, die den Hub-Schlüssel kennen |
| Sensoren **BWWP Luft Ansaug Temperatur** / **BWWP Luft Auslass Temperatur** | optional, ohne Fühler „nicht verfügbar“ |

Das Display zeigt „API: connected“, sobald HA verbunden ist.

Optional: **ESPHome Device Builder** (Add-on) installieren, wenn du die Firmware später selbst anpassen willst. Dann `firmware/bwwp-evo2-torge.yaml`, `firmware/4_heat_pump_invaders.png` und deine `secrets.yaml` in den ESPHome-Ordner legen.

Optional danach: COP-Template-Sensoren aus [`homeassistant/cop-beispiel-templates.yaml`](../homeassistant/cop-beispiel-templates.yaml) einbinden, siehe [docs/08-cop-template-sensoren.md](08-cop-template-sensoren.md).
