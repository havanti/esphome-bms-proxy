# Changelog

[🇩🇪 Deutsch](CHANGELOG.md) | 🇬🇧 English

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## Compatibility Status

Tested against:
- ESPHome **2026.12.3** — ESP-IDF ✅

---

## [1.3.8] — 2027-01-02 — Frost and cell limits

### Changed
- The temperature is shown below 0 °C as well, down to −40 °C. Until now the last value above 0 °C stayed.
  Not confirmed yet.
- Cell voltages are shown from 1.0 to 5.0 V instead of 2.5 to 4.2 V. With one cell outside, voltage and cell
  values stayed where they were. Not confirmed yet.


## [1.3.7] — 2026-11-01 — Startcraft: current

### Changed
- The current of Startcraft batteries is read, and with it power, charging and runtime. According to feedback
  in issue #1 charging shows a positive power, discharging is not confirmed yet.
- The debug log shows the raw data of unknown packets.


## [1.3.6] — 2026-09-30 — Code cleanup

### Changed
- Current readings beyond ±1000 A are dropped as corrupt packets before they reach the smoothing
  for the runtime estimate, where a single outlier would have lingered for many cycles.
- The cycle count is only published up to 20 000, in line with the existing limits for capacity,
  SoC and temperature.
- Multi-byte fields are read with little-endian helpers throughout instead of partly `memcpy`,
  partly bit shifts. The result on the ESP32 is the same.
- Cell count, packet lengths and field offsets are named constants (`NUM_CELLS` instead of `4`
  etc.), the log tag length is guarded by a `static_assert`.

Built with ESPHome 2026.9.1, not tested on a battery.


## [1.3.5] — 2026-09-30 — Web server optional

### Changed
- `example.yaml`: the `web_server` block is commented out and marked as optional. Without `auth`
  anyone on the same Wi-Fi could view the values and restart the ESP over port 80. The commented
  block contains `auth` with `type: digest` and credentials from `secrets.yaml`.

### Documentation
- README: new section "Web server (optional)" on the risks without login and how to protect it.


## [1.3.4] — 2026-09-30 — Build without warnings

### Changed
- `example.yaml`: `api: encryption: key` now comes from `!secret api_encryption_key`. The empty key
  `""` is rejected since ESPHome 2026.9.0, so the example did not build as shipped.
- `example.yaml`: `ota` uses `encryption: {}` with the `api` key instead of a placeholder password.
  ESPHome warned that the password only costs flash and RAM next to the `api` key. Migrating from
  firmware with an OTA password: see README, step 3.
- `example.yaml`: BLE scan window from 1100 ms to `interval: 320ms`/`window: 300ms`. ESPHome warns
  that long windows can cause WiFi disconnects while WiFi is active. Not yet tested on the proxy.
- `dump_config()`: braces around the two `ESP_LOGCONFIG` branches. At logger level INFO the calls
  compile to nothing, and the empty `else` branch triggered `-Wempty-body`.

### Documentation
- README: steps 2 and 3 and the configuration example updated to match `example.yaml`.


## [1.3.3] — 2026-04-29 — Cross-task synchronisation

### Changed
- `connected_` and `last_heartbeat_ms_` converted to `std::atomic` — prevents race conditions between the BLE GATT task and the main loop

### Documentation
- Thread-safety comment on the `link_quality_*` ring buffer (deliberately not mutex-protected — torn updates only cause minor sample loss, no crash)


## [1.3.2] — 2026-04-23 — Link-quality fixes

### Fixed
- `link_quality`: timeout now counts missed cycles at the expected packet rate (~1 failure per 1 s of silence instead of 1 per 15 s) — metric degrades faster on link loss
- `link_quality`: current and temperature packets now also reset the heartbeat (previously only cell-voltage packets did) — prevents incorrectly low readings when only certain packet types arrive
- `link_quality`: publishes `NAN` on disconnect instead of `0` — distinguishes "no signal" from "poor signal"
- Temperature range check is now inclusive (`>=` / `<=`) — boundary values 2732 K and 3983 K are now correctly accepted
- Corrected log prefix for Ective current packets (`"^:"` → `"0x5E:"`)

---

## [1.3.1] — 2026-04-21 — Link-quality & charging-sensor fixes

### Fixed
- `link_quality`: heartbeat clock is now seeded on GATT connect so the 15 s
  timeout arms even when the BMS never delivers cell-voltage packets
  (previously the metric stayed silent on half-working links)
- `battery_charging`: added ±200 mA hysteresis and based the decision on the
  signed current value — eliminates sensor flapping around the zero-current
  point

---

## [1.2.0] — 2026-04-12 — Cleanup & Documentation

### Changed
- Removed `notify_handle_` member, use constant `NOTIFY_HANDLE` directly
- `NOTIFY_HANDLE` changed from `static const` to `static constexpr`
- Various stale and incorrect comments corrected

### Documentation
- README (DE + EN): Complete rewrite — consistent structure

---

## [1.1.1] — 2026-04-05 — Fixes

### Fixed
- Pinned ESP-IDF to recommended version (`recommended`) — prevents build issues with newer ESP-IDF releases
- Corrected repository URL in `example.yaml` to Codeberg

---

## [1.0.0] — 2026-03-29 — Initial Release

### Added
- Component `bms` for Topband BMS over BLE (tested with Ective and Wattstunde 200 Ah LiFePO4)
- Sensors: `soc`, `voltage`, `current`, `power`, `cell_voltage_1..4`, `temperature`, `capacity`, `cycles`, `delta_voltage`, `avg/min/max_cell_voltage`, `runtime`, `remaining_wh`, `remaining_ah`, `charge_power`, `discharge_power`, `soh`, `link_quality`
- Binary sensors: `connected`, `battery_charging`, `cell_imbalance`
- BLE GATT: service `0xFFE0`, notify characteristic `0xFFE4` (handle `0x0016`)
- Fully developed through reverse engineering of HCI snoop logs — packet parser by length/content
