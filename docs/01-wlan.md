# 1. WLAN einrichten

Der Heltec hat noch kein WLAN gespeichert. Nach dem Einschalten (USB-C-Netzteil) und ca. 1–2 Minuten ohne bekanntes WLAN öffnet er sein eigenes WLAN.

## Variante A – Fallback-AP + Captive Portal (empfohlen)

1. Mit Handy oder Laptop ins WLAN **„BWWP-Torge Fallback“** einwählen. Passwort: `fallback_ap_password` aus deiner `secrets.yaml` (separater Download-Link von Christian).
2. Es öffnet sich automatisch eine Seite (Captive Portal). Sonst im Browser **http://192.168.4.1** aufrufen.
3. Dein WLAN auswählen, Passwort eingeben, speichern.
4. Der Heltec verbindet sich mit deinem WLAN, der Fallback-AP verschwindet.

## Variante B – USB (Improv Serial)

1. Heltec per USB an den PC.
2. In Chrome oder Edge **https://web.esphome.io** öffnen → **Connect** → COM-Port wählen (Windows: „Silicon Labs CP210x“, Linux: `/dev/ttyUSB0`).
3. **Configure Wi-Fi** → WLAN-Daten eingeben.

Praktisch: Über dieselbe Seite siehst du später auch die **Logs** (für das Koppeln).

## Variante C – Bluetooth (Improv BLE)

Home Assistant (bzw. die Companion App) zeigt nach dem Einschalten eine Entdeckung „Improv via BLE“ an. Darüber lassen sich die WLAN-Daten per Bluetooth übertragen.

## Kontrolle

Das Display zeigt danach WLAN-Name, IP-Adresse und den API-Status („API: waiting“, bis HA verbunden ist). Es wird nach 5 Minuten ohne Änderung dunkel und bei der nächsten Änderung wieder hell.

Notiere dir die **IP-Adresse** vom Display.
