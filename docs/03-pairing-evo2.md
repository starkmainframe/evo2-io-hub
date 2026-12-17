# 3. Mit der EVO 2 koppeln (Discover & Pair, ohne Cozytouch-Bridge)

Voraussetzung: Die EVO 2 hängt an **keiner** Cozytouch-Bridge bzw. keinem anderen io-homecontrol-Hub. Dann ist sie „unbeansprucht“ und antwortet auf Discover & Pair.
Bei Christians baugleicher EVO 2 hat das Koppeln **im ersten Versuch** funktioniert (Typ `domestic_hot_water`).

Der io-System-Key und die Node-ID aus deinem Download bleiben dabei, wie sie sind. Bei Discover & Pair bekommt die Wärmepumpe den Schlüssel des Hubs.

## Vorbereitung

- Heltec ist in HA eingebunden (Schritt 2) und steht in der Nähe der EVO 2.
- **Log öffnen** (das Ergebnis steht nur im Log, Level DEBUG ist schon eingestellt):
  - ESPHome Device Builder → Gerät → **Logs** → *Wireless*, oder
  - USB: https://web.esphome.io → Connect → **Logs**, oder
  - Kommandozeile: `esphome logs firmware/bwwp-evo2-torge.yaml --device <IP>`.

## Ablauf

1. An der EVO 2 den **io-homecontrol-Kopplungsmodus** starten – so, wie man die Wärmepumpe mit der Cozytouch-Bridge verbinden würde (siehe Bedienungsanleitung der EVO 2, Abschnitt „Anschlussfähigkeit“/Cozytouch). Das Kopplungsfenster ist nur kurz offen.
2. Sofort in HA beim Gerät **Discover & Pair** drücken (einmal pro Versuch).
3. Log beobachten. Bei Erfolg erscheint ein fertiger Block, etwa so:

   ```yaml
   water_heater:
     - platform: home_io_control
       name: "My Device"
       io_device_id: "A1B2C3"        # Adresse deiner EVO 2
       io_device_type: domestic_hot_water
       io_subtype: 0
   ```

   Darunter stehen die möglichen Zusatzoptionen als Kommentarzeilen.
4. Block kopieren und weiter mit [Schritt 4](04-water-heater-ota.md).

## Wenn es nicht klappt

- Es braucht oft 2–3 Versuche, weil das Timing zwischen Kopplungsmodus und Knopfdruck passt muss. Kopplungsmodus an der EVO 2 erneut starten und **Discover & Pair** nochmal drücken.
- Ein Druck, während ein Versuch noch läuft, wird ignoriert (steht im Log).
- Antwortet die EVO 2 nie, war sie vielleicht früher mit einem Hub/einer Bridge gekoppelt. Dann diese Verbindung an der EVO 2 lösen bzw. siehe [Troubleshooting](07-troubleshooting.md).
- Mehr Details: [Pairing-Doku von home_io_control](https://github.com/laberning/home_io_control/blob/main/docs/pairing.md).
