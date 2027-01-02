<div align="center">

# ESPHome BMS Proxy

[![Release](https://img.shields.io/github/v/release/havanti/esphome-bms-proxy?style=flat-square&color=blue)](https://github.com/havanti/esphome-bms-proxy/releases) [![Stars](https://img.shields.io/github/stars/havanti/esphome-bms-proxy?style=flat-square&color=yellow)](https://github.com/havanti/esphome-bms-proxy) [![ESPHome](https://img.shields.io/badge/ESPHome-%E2%89%A52026.12.3-blue?style=flat-square)](https://esphome.io) [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg?style=flat-square)](LICENSE)

[Features](#what-this-project-does) • [Installation](#installation) • [Configuration](#configuration-options) • [Feedback](#feedback--testing) • [Changelog](CHANGELOG.en.md)

[🇩🇪 Deutsch](README.md) | 🇬🇧 English

*Contributions welcome, please [open an issue](../../issues). Only collaborators can open pull requests.*

</div>

---

## What this project does

Integrates **LiFePO4 battery management systems (BMS)** from Ective and Wattstunde into Home Assistant — via an ESP32 running as an ESPHome BLE proxy. The ESP32 connects to the BMS directly over BLE and provides the values as sensors. The `bluetooth_proxy` block in the example is optional.

The BMS protocol was fully developed through reverse engineering of HCI snoop logs.

**Supported devices:**

| Device | Status |
|---|---|
| Ective LC 200L BT+LT | tested ✅ |
| Wattstunde LIX 200 LT | tested ✅ |
| Startcraft LIT200 | partly ([issue #1](../../issues/1)): temperature missing, charging is shown (positive power), discharging and accuracy not confirmed yet |
| Other 4S 12 V BMS with service UUID `0xFFE0` | possibly compatible |

**Technical specifications of tested units:**

| Property | Ective LC 200L | Wattstunde LIX 200 LT |
|---|---|---|
| Nominal voltage | 12.8 V | 12.8 V |
| Nominal capacity | 200 Ah / 2560 Wh | 200 Ah / 2560 Wh |
| Measured capacity¹ | 201.4 Ah | 202.7 Ah |
| Discharge current cont. / peak | 150 A / 200 A (30 s) | 200 A (30 min) / ≤350 A (3 s) |
| Charge current rec. / max. | ≤80 A / 100 A | 100 A / 150 A |
| Charge voltage | 14.6 V | 14.6 V |
| Cycle life | ≥3000 (@90 % DoD) | ≥3000 (@90 % DoD) |
| Self-discharge | <3 %/month | ≤1.5 %/month |
| Heating element | present | present |
| Terminals | M8 | M8 |
| Dimensions L×W×H (mm) | 485×170×240 | 484×170×241 |
| Weight | 25.2 kg | 25.0 kg |
| Protection rating | IP65 | IP65 |
| Certifications | CE / UN38.3 / RoHS | — |

¹ Capacity reported by the BMS (sensor `capacity`). Entered as `nominal_capacity`, `soh` shows even small
losses. With the nameplate value 200, `soh` stays at 100 % until the capacity drops below 200 Ah.

---

## Requirements

- **ESP32** with BLE — recommended: M5Stack Atom or ESP32-S3 DevKitC-1
- **Framework**: ESP-IDF (no Arduino)
- **ESPHome** ≥ 2026.12.3
- **MAC address** of the BMS (determine once using nRF Connect)

---

## Installation

### Step 1: Add the component

```yaml
external_components:
  - source:
      type: git
      url: https://github.com/havanti/esphome-bms-proxy
    components: [bms]
    refresh: always
```

### Step 2: Create configuration

Use [`example.yaml`](example.yaml) as a starting point. Enter the MAC addresses and store the Wi-Fi credentials and
`api_encryption_key` in `secrets.yaml`. The key must be a 32-byte base64 key, for example generated
with `openssl rand -base64 32`. An empty key is rejected since ESPHome 2026.9.0.

### Step 3: Flash

```bash
esphome run example.yaml
```

OTA update after first flash:

```bash
esphome run example.yaml --device 192.168.x.x
```

`encryption: {}` in the `ota` block encrypts the upload with the `api` key, a separate OTA password
is not needed. If the ESP32 still runs a firmware built with ESPHome before 2026.9.0 or without an
`api` key, the update aborts with `the device did not offer encryption`. In that case install once
without the `encryption` block (with the previous `password` if the old firmware had an OTA password),
then put `encryption: {}` back.

### Web server (optional)

The `web_server` block is commented out in [`example.yaml`](example.yaml). When enabled, the ESP32 serves its own
web UI on port 80 with all battery values, without Home Assistant. Without `auth` it is not
protected: anyone on the same Wi-Fi can view the values, restart the ESP and read the logs, for
example on campsites or in other foreign Wi-Fi networks. The `api` key only secures the connection
to Home Assistant, the web UI runs unencrypted over HTTP. If you want to use the web server,
uncomment the `auth` lines in the example as well and add `web_username` and `web_password` to
`secrets.yaml`. `type: digest` does not send the password in plain text, but the pages stay
unencrypted, so run the web server only in your own network.

---

## Example configuration

```yaml
external_components:
  - source:
      type: git
      url: https://github.com/havanti/esphome-bms-proxy
    components: [bms]
    refresh: always

esp32_ble_tracker:
  scan_parameters:
    interval: 320ms
    window: 300ms
    active: false
    continuous: true

bluetooth_proxy:
  active: false

ble_client:
  - mac_address: "XX:XX:XX:XX:XX:XX"  # MAC address of the BMS
    id: bms_ble
    auto_connect: true

bms:
  - ble_client_id: bms_ble
    soc:
      name: "State of Charge"
    voltage:
      name: "Voltage"
    current:
      name: "Current"
    power:
      name: "Power"
    cell_voltage_1:
      name: "Cell 1"
    cell_voltage_2:
      name: "Cell 2"
    cell_voltage_3:
      name: "Cell 3"
    cell_voltage_4:
      name: "Cell 4"
    temperature:
      name: "Temperature"
    delta_voltage:
      name: "Cell Delta"
    min_cell_voltage:
      name: "Cell Min"
    max_cell_voltage:
      name: "Cell Max"
    avg_cell_voltage:
      name: "Cell Average"
    capacity:
      name: "Capacity"
    cycles:
      name: "Charge Cycles"
    nominal_capacity: 200.0
    soh:
      name: "State of Health"
    battery_charging:
      name: "Charging"
    connected:
      name: "BLE Connected"
    cell_imbalance:
      name: "Cell Imbalance"
    cell_imbalance_threshold: 50
    runtime:
      name: "Runtime"
    remaining_ah:
      name: "Remaining Ah"
    remaining_wh:
      name: "Remaining Energy"
    charge_power:
      name: "Charge Power"
    discharge_power:
      name: "Discharge Power"
    link_quality:
      name: "Link Quality"
```

For multiple BMS units, add one entry per battery under `ble_client:` (MAC address and its own `id`) and
one under `bms:` (with the matching `ble_client_id`). The names must differ per battery, for example
"Battery 1 Voltage", otherwise ESPHome rejects the configuration. From four batteries on, also set
`max_connections` under `esp32_ble:` to the number of batteries (default 3, maximum 9).

---

## Configuration options

All options under `bms:` are optional. `ble_client_id` is only required when more than one `ble_client`
is configured.

| Option | Type | Description |
|---|---|---|
| `ble_client_id` | ID | `id` of the `ble_client` entry for this battery (required with more than one `ble_client`) |
| `soc` | Sensor | State of charge in % |
| `voltage` | Sensor | Total voltage in V |
| `current` | Sensor | Current in A (positive = charging, negative = discharging) |
| `power` | Sensor | Power in W |
| `cell_voltage_1`–`4` | Sensor | Individual cell voltages in V |
| `temperature` | Sensor | Temperature in °C |
| `avg_cell_voltage` | Sensor | Average cell voltage in V |
| `delta_voltage` | Sensor | Cell voltage delta in V |
| `min_cell_voltage` | Sensor | Lowest cell voltage in V |
| `max_cell_voltage` | Sensor | Highest cell voltage in V |
| `capacity` | Sensor | Measured capacity in Ah |
| `cycles` | Sensor | Number of charge cycles |
| `remaining_ah` | Sensor | Remaining charge in Ah |
| `remaining_wh` | Sensor | Remaining energy in Wh |
| `charge_power` | Sensor | Charge power in W (0 when discharging) |
| `discharge_power` | Sensor | Discharge power in W (0 when charging) |
| `runtime` | Sensor | Estimated runtime in minutes (discharge only) |
| `nominal_capacity` | Number (Ah) | Nameplate capacity for State of Health calculation, ≥ 0 (default: 0 = disabled) |
| `soh` | Sensor | State of Health in % (requires `nominal_capacity`) |
| `link_quality` | Sensor | BLE link quality in % (share of valid packets in the last 100 entries, ramps up after connecting) |
| `battery_charging` | Binary Sensor | `true` when the battery is charging |
| `connected` | Binary Sensor | `true` when BLE connection is active |
| `cell_imbalance` | Binary Sensor | `true` when cell delta exceeds the threshold |
| `cell_imbalance_threshold` | Number (mV) | Threshold for `cell_imbalance`, integer 1–1000 (default: 50 mV) |

### Cell imbalance thresholds

| Delta | Assessment |
|---|---|
| < 20 mV | Optimal |
| 20–30 mV | Normal — balancer active |
| 30–50 mV | Worth monitoring |
| 50–100 mV | Warning (default threshold) |
| > 100 mV | Critical |

---

## Feedback & Testing

If you give this component a try, your feedback is very welcome!

Please test it with your setup and let us know how it goes — whether everything works smoothly or you run into any issues. Feel free to open an [issue](../../issues) with your findings, bug reports, or suggestions for improvement. Every report helps make this project better for everyone.

---

## License

GPL-3.0, see [LICENSE](LICENSE).

## Trademark Notice

Ective, Wattstunde and Startcraft are trademarks of their respective owners. This project is an independent, community-driven open-source initiative and is neither affiliated with, endorsed by, nor supported by the trademark holders. The use of these brand names in this repository is solely for the purpose of technical identification and compatibility description.

## Disclaimer

Use of this project is entirely voluntary and at your own risk.

This software is provided "as is", without warranty of any kind, express or implied. The author(s) accept no liability whatsoever for any damage to persons, property, vehicles, battery systems, or any other assets arising from the use, misuse, or inability to use this software or the configurations provided herein. This includes, but is not limited to, damage resulting from incorrect configuration, unexpected device behaviour, software bugs, or hardware failure.

Before using this project with a battery system, ensure you understand the operation of your specific system and comply with all applicable safety regulations. Always test new configurations under supervised conditions.
