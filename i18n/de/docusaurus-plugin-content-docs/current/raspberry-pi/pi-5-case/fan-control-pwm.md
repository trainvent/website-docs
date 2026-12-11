---
sidebar_position: 4
title: Einfache PWM-Lüftersteuerung
---

Regle die Lüfterdrehzahl automatisch, während die LEDs leuchten, solange der Pi 5 V liefert. Diese Variante braucht weder Transistorschaltung noch Zeitschaltung. Wenn die LEDs nachts ausgehen sollen, nutze die [Lüftersteuerung mit Nachtabschaltung](./fan-control.md).

## Lüfter prüfen

Verwende einen 5-V-Lüfter mit eigenem PWM-Eingang, der mit den 3,3-V-GPIO-Signalen des Pi kompatibel ist. Die folgende Belegung gilt für einen Lüfter mit Rot für Stromversorgung, Schwarz für Masse und Blau für PWM. Prüfe die Anschlussbelegung deines Lüfters: Eine dritte Leitung kann auch ein Drehzahlausgang sein. Schließe niemals ein 5-V-Signal an einen GPIO an.

Damit die LEDs auch bei stehendem Motor leuchten, müssen sie unabhängig von der PWM-Motorsteuerung versorgt werden. Prüfe das für dein Lüftermodell.

## Lüfter anschließen

Fahre den Pi herunter und ziehe das Netzteil ab, bevor du die Verkabelung änderst. Verbinde den Lüfter direkt mit der 40-poligen GPIO-Stiftleiste:

| Lüfterleitung | Physischer Pin | Funktion |
| --- | --- | --- |
| Rot | 4 | 5-V-Stromversorgung |
| Schwarz | 6 | Masse |
| Blau | 12 | PWM-Signal, BCM GPIO18 |

Der physische Pin 12 ist **GPIO18**, nicht GPIO12. Diese Anleitung nutzt die GPIO-Stiftleiste, nicht den kleinen separaten Lüfteranschluss des Pi 5.

Wenn du bisher die Transistorschaltung genutzt hast, trenne sie vom Lüfter und verwende die direkten Anschlüsse aus der Tabelle.

## Automatische Regelung aktivieren

Verwende ein aktuelles Raspberry Pi OS. Prüfe, ob das mitgelieferte Overlay vorhanden ist:

```bash
dtoverlay -h pwm-gpio-fan
```

Fehlt das Overlay, aktualisiere Raspberry Pi OS über die üblichen Paketaktualisierungen und starte den Pi neu, bevor du fortfährst.

Öffne die Boot-Konfiguration:

```bash
sudo nano /boot/firmware/config.txt
```

Falls vorhanden, kommentiere die alten Lüftereinträge mit `#` am Zeilenanfang aus:

```ini
#dtoverlay=gpio-fan
#dtoverlay=gpio-led,gpio=14,label=fan_state
```

Ergänze unter dem vorhandenen Abschnitt `[all]` einmal die folgende Overlay-Zeile. Gibt es noch keinen Abschnitt `[all]`, füge ihn am Dateiende hinzu:

```ini title="/boot/firmware/config.txt"
[all]
dtoverlay=pwm-gpio-fan,fan_gpio=18
```

Wenn du bisher die Nachtabschaltung genutzt hast, öffne `sudo crontab -e` und entferne nur die Einträge, die nach `/sys/class/leds/fan_state/brightness` schreiben. Speichere und starte neu:

```bash
sudo reboot
```

Für diese Variante ist kein Hintergrundskript und kein Cronjob nötig.

## Lüfter testen

Beobachte die CPU-Temperatur:

```bash
watch -n 1 vcgencmd measure_temp
```

Laste in einem zweiten Terminal alle vier CPU-Kerne für 30 Sekunden aus:

```bash
for i in 1 2 3 4; do
  timeout 30s yes >/dev/null &
done
wait
```

Mit den Standardeinstellungen startet der Lüfter bei etwa 55 °C und stoppt wieder unter ungefähr 50 °C. Höhere Drehzahlstufen beginnen bei 60 °C, 67,5 °C und 75 °C. Ein kurzer Test erreicht die erste Schwelle eventuell nicht; darunter darf der Lüfter stillstehen. Die LEDs sollten sowohl bei laufendem als auch bei stehendem Motor leuchten.

Steigt die Temperatur über 55 °C, ohne dass der Lüfter anläuft, fahre den Pi herunter und prüfe Verkabelung, PWM-Kompatibilität und Boot-Konfiguration, bevor du ihn weiter belastest.

Quellen: [Raspberry-Pi-Overlay-Referenz](https://github.com/raspberrypi/firmware/blob/master/boot/overlays/README#L4204), [PWM-Lüfter-Overlay und Standardschwellen](https://github.com/raspberrypi/linux/blob/rpi-6.12.y/arch/arm/boot/dts/overlays/pwm-gpio-fan-overlay.dts).
