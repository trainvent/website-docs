---
sidebar_position: 5
title: Nutzungsideen
---

## Backups

Nutze den Pi mit SSD oder USB-Festplatte als separates Backup-Ziel für deine Computer oder deinen Homeserver. [Restic](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html) erstellt verschlüsselte, versionierte Sicherungen und kann sie per SFTP auf dem Pi ablegen; alternativ sichert der Pi seine eigenen Dateien über rclone nach Nextcloud. Plane regelmäßige Sicherungen, verwahre das Backup-Passwort separat und teste die Wiederherstellung einer Datei. Eine weitere Kopie außerhalb der Wohnung schützt auch bei Diebstahl oder Brand.

## Pi-hole

[Pi-hole](https://docs.pi-hole.net/) filtert Werbe- und Tracking-Domains für Geräte, die es als DNS-Server nutzen. Dafür brauchst du keine zusätzliche Hardware: Reserviere die IP-Adresse des Pi und trage ihn im Router als lokalen DNS-Server ein. Für die FRITZ!Box gibt es eine [Anleitung für IPv4 und IPv6](https://docs.pi-hole.net/routers/fritzbox/). Der Pi muss für die Namensauflösung erreichbar bleiben; Werbung lässt sich damit nicht vollständig blockieren.

## RaspberryMatic / OpenCCU

Mach den Pi zur lokalen Zentrale für Homematic- und Homematic-IP-Geräte, etwa Heizkörperthermostate, Rollläden und Sensoren. RaspberryMatic heißt inzwischen [OpenCCU](https://github.com/OpenCCU/OpenCCU). Du brauchst ein kompatibles Homematic-Funkmodul oder einen passenden Adapter; das eingebaute WLAN und Bluetooth ersetzen ihn nicht. Die [Installationsanleitung](https://github.com/OpenCCU/OpenCCU/wiki/Installation) bietet ein Pi-5-Image für eine eigene Smart-Home-Zentrale. Es ersetzt Raspberry Pi OS; die Lüfteranleitungen dieser Seiten gelten deshalb nicht automatisch dafür.
