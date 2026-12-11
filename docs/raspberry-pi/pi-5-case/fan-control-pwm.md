---
sidebar_position: 4
title: Simple PWM fan control
---

Control the fan speed automatically while its LEDs stay on whenever the Pi supplies 5 V. This variant needs no transistor circuit or scheduled switching. For LEDs that switch off at night, use the [fan control with night switching](./fan-control.md) instead.

## Check the fan

Use a 5 V fan with a dedicated PWM input compatible with the Pi’s 3.3 V GPIO signals. The wiring below is for a fan with red power, black ground and blue PWM wires. Check the fan’s pinout: a third wire can also be an RPM output. Never connect a 5 V signal to a GPIO pin.

The LEDs must be powered independently of the motor’s PWM control for them to remain lit when the motor stops. Confirm this for your fan model.

## Connect the fan

Shut down the Pi and unplug its power supply before changing the wiring. Connect the fan directly to the 40-pin GPIO header:

| Fan wire | Physical pin | Function |
| --- | --- | --- |
| Red | 4 | 5 V power |
| Black | 6 | Ground |
| Blue | 12 | PWM signal, BCM GPIO18 |

Physical pin 12 is **GPIO18**, not GPIO12. This guide uses the GPIO header, not the Pi 5’s small dedicated fan connector.

If you previously used the transistor circuit, disconnect it from the fan and use the direct connections above.

## Enable automatic control

Use a current Raspberry Pi OS installation. Check that the included overlay is available:

```bash
dtoverlay -h pwm-gpio-fan
```

If the overlay is missing, update Raspberry Pi OS through its usual package updates and reboot before continuing.

Open the boot configuration:

```bash
sudo nano /boot/firmware/config.txt
```

If present, comment out the old fan entries by putting `#` at the start of each line:

```ini
#dtoverlay=gpio-fan
#dtoverlay=gpio-led,gpio=14,label=fan_state
```

Under the existing `[all]` section, add the following line once. If there is no `[all]` section, add one at the end:

```ini title="/boot/firmware/config.txt"
[all]
dtoverlay=pwm-gpio-fan,fan_gpio=18
```

If you used the old night schedule, run `sudo crontab -e` and remove only the entries that write to `/sys/class/leds/fan_state/brightness`. Save and reboot:

```bash
sudo reboot
```

No background script or cron job is needed for this variant.

## Test the fan

Watch the CPU temperature:

```bash
watch -n 1 vcgencmd measure_temp
```

In a second terminal, load all four CPU cores for 30 seconds:

```bash
for i in 1 2 3 4; do
  timeout 30s yes >/dev/null &
done
wait
```

With the default settings, the fan starts around 55 °C and stops again below roughly 50 °C. Higher speeds start at 60 °C, 67.5 °C and 75 °C. A short test may not reach the first threshold; a stationary fan below it is expected. The LEDs should stay lit during both rotation and standstill.

If the temperature passes 55 °C and the fan does not start, shut down and check the wiring, PWM compatibility and boot configuration before applying more load.

Sources: [Raspberry Pi overlay reference](https://github.com/raspberrypi/firmware/blob/master/boot/overlays/README#L4204), [PWM fan overlay and default thresholds](https://github.com/raspberrypi/linux/blob/rpi-6.12.y/arch/arm/boot/dts/overlays/pwm-gpio-fan-overlay.dts).
