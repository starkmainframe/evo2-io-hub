# 1. WLAN einrichten

Der Heltec hat noch kein WLAN gespeichert.

## Hauptweg: USB-C + ESPHome-Webseite (am einfachsten)

So hat Christian seinen Heltec verbunden – das war super einfach.

1. Heltec per **USB-C-Kabel** an den PC anschließen (das Kabel muss Daten übertragen können).
2. In **Chrome oder Edge** die Seite **https://web.esphome.io** öffnen.
3. **Connect** klicken und den COM-Port des Heltec wählen (Windows: „Silicon Labs CP210x“, Linux: `/dev/ttyUSB0`).
4. **Configure Wi-Fi** klicken, dein WLAN auswählen bzw. eintragen, Passwort eingeben und bestätigen.
5. Die Seite meldet, dass das Gerät verbunden ist.

Das funktioniert über *Improv Serial*, das in der Firmware aktiviert ist.

Praktisch: Über dieselbe Seite siehst du später auch die **Logs** (für das Koppeln, Schritt 3).

## Alternative A – Fallback-AP + Captive Portal

1. Heltec mit einem USB-Netzteil versorgen. Nach ca. 1–2 Minuten ohne bekanntes WLAN öffnet er sein eigenes WLAN **„BWWP-Torge Fallback“**.
2. Mit Handy oder Laptop dort einwählen. Passwort: `fallback_ap_password` aus deiner `secrets.yaml` (separater Download-Link von Christian).
3. Es öffnet sich automatisch eine Seite (Captive Portal). Sonst im Browser **http://192.168.4.1** aufrufen.
4. Dein WLAN auswählen, Passwort eingeben, speichern. Der Heltec verbindet sich, der Fallback-AP verschwindet.

## Alternative B – Bluetooth (Improv BLE)

Home Assistant (bzw. die Companion App) zeigt nach dem Einschalten eine Entdeckung „Improv via BLE“ an. Darüber lassen sich die WLAN-Daten per Bluetooth übertragen.

## Kontrolle

Das Display zeigt danach WLAN-Name, IP-Adresse und den API-Status („API: waiting“, bis HA verbunden ist). Es wird nach 5 Minuten ohne Änderung dunkel und bei der nächsten Änderung wieder hell.

Notiere dir die **IP-Adresse** vom Display.
