# 6. Optional: DS18B20-Temperaturfühler

Die Firmware unterstützt bereits zwei DS18B20, z. B. für **Luft-Ansaugtemperatur** und **Luft-Auslasstemperatur**. **Ohne Fühler funktioniert alles normal**, die Sensoren sind dann nur „nicht verfügbar“. Es muss nichts neu geflasht werden, wenn die Fühler später dazukommen – einfach anschließen (zur Sicherheit einmal neu starten).

## Verdrahtung

Beide Fühler **parallel**:

| Fühler-Ader | Heltec V3 |
|---|---|
| Rot | 3V3 |
| Schwarz | GND |
| Gelb (Daten) | GPIO7 |

- **Genau ein** 4,7-kΩ-Widerstand (Pull-up) zwischen **3V3 und Daten (gelb, GPIO7)** für den ganzen Bus.
- Manche DS18B20 mit Adapterplatine haben den Widerstand schon drauf. Prüfen: Heltec stromlos, mit dem Multimeter zwischen 3V3 und Daten messen → ca. **4,7 kΩ**. Wenn ja, keinen weiteren einbauen; wenn „offen“/sehr hoch, einen einbauen.
- GPIO7 ist beim Heltec V3 frei (LoRa nutzt GPIO 8–14, Display-Reset GPIO21).

## Zuordnung

Die Firmware nutzt `index: 0` = „BWWP Luft Ansaug Temperatur“ und `index: 1` = „BWWP Luft Auslass Temperatur“ (Reihenfolge der internen Fühler-Adressen).
Sind die Werte vertauscht: in der YAML die Indizes tauschen und per OTA flashen – oder einen Fühler in der Hand erwärmen und schauen, welcher Sensor steigt.

## Abgleich

DS18B20 können um einige Grad abweichen. Beide Fühler neben ein Referenzthermometer (z. B. Fluke) bei Raumtemperatur legen, Differenz bestimmen und als Offset eintragen:

```yaml
    filters:
      - offset: 0.0     # z. B. -1.5, wenn der Fühler 1,5 °C zu hoch anzeigt
```

Danach per OTA flashen.
