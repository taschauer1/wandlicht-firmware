# Wandlicht-Firmware

Signierte Firmware-Releases für das Wandlicht (ESP32-C3 an einer LED-Wandbeleuchtung). Der Quellcode liegt in einem
privaten Repository; hier stehen nur die Releases, die das Gerät für seine Updates herunterlädt:
`releases/latest/download/manifest.json` und `firmware.bin`.

Das Gerät installiert nur Firmware mit gültiger Signatur (ECDSA P-256, öffentlicher Schlüssel in der Firmware).
Releases legt ausschließlich die CI des Quell-Repositorys an.
