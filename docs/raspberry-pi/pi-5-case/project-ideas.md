---
sidebar_position: 5
title: Project ideas
---

## Backups

Use the Pi with an SSD or USB drive as a separate backup destination for your computers or home server. [Restic](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html) keeps encrypted, versioned snapshots and supports storage on the Pi over SFTP; alternatively, the Pi can back up its own files to Nextcloud through rclone. Schedule regular backups, keep the backup password separately and test restoring a file. Keep another copy outside your home for protection against theft or fire.

## Pi-hole

[Pi-hole](https://docs.pi-hole.net/) filters advertising and tracking domains for devices using it as their DNS server. It is a useful always-on service without additional hardware: reserve the Pi’s IP address and configure it as the local DNS server in your router. With a FRITZ!Box, follow the [IPv4 and IPv6 setup guide](https://docs.pi-hole.net/routers/fritzbox/). The Pi needs to stay available for DNS to work, and domain filtering cannot block every advert.

## RaspberryMatic / OpenCCU

Turn the Pi into a local control centre for Homematic and Homematic IP devices, such as heating thermostats, shutters and sensors. RaspberryMatic is now called [OpenCCU](https://github.com/OpenCCU/OpenCCU). You need a compatible Homematic radio module or adapter; the Pi’s built-in Wi-Fi and Bluetooth do not replace it. The [installation guide](https://github.com/OpenCCU/OpenCCU/wiki/Installation) includes a Pi 5 image for a dedicated smart-home controller. This replaces Raspberry Pi OS, so the fan instructions on these pages do not automatically apply.
