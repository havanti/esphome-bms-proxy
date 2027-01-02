# Changelog

🇩🇪 Deutsch | [🇬🇧 English](CHANGELOG.en.md)

Alle wesentlichen Änderungen an diesem Projekt werden in dieser Datei dokumentiert.

Das Format basiert auf [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## Kompatibilitätsstatus

Getestet mit:
- ESPHome **2026.12.3** — ESP-IDF ✅

---

## [1.3.8] — 2027-01-02 — Frost und Zellgrenzen

### Geändert
- Die Temperatur wird auch unter 0 °C angezeigt, bis −40 °C. Bisher blieb der letzte Wert über 0 °C stehen.
  Noch nicht bestätigt.
- Zellspannungen werden von 1,0 bis 5,0 V angezeigt statt von 2,5 bis 4,2 V. Lag eine Zelle außerhalb, blieben
  Spannung und Zellwerte stehen. Noch nicht bestätigt.


## [1.3.7] — 2026-11-01 — Startcraft: Strom

### Geändert
- Der Strom von Startcraft-Akkus wird gelesen, damit auch Leistung, Laden und Restlaufzeit. Laut Rückmeldung
  aus Issue #1 kommt beim Laden eine positive Leistung an, das Entladen ist noch nicht bestätigt.
- Das Debug-Log zeigt bei unbekannten Paketen die Rohdaten.


## [1.3.6] — 2026-09-30 — Code aufgeräumt

### Geändert
- Stromwerte außerhalb von ±1000 A werden als fehlerhafte Pakete verworfen, bevor sie in die
  Glättung für die Restlaufzeit gehen. Dort hätte ein einzelner Ausreißer viele Zyklen nachgewirkt.
- Die Zyklenzahl wird nur bis 20 000 veröffentlicht, passend zu den bestehenden Grenzen für
  Kapazität, SoC und Temperatur.
- Mehrbyte-Felder werden einheitlich per Little-Endian-Helfer gelesen statt teils per `memcpy`,
  teils per Bit-Shift. Das Ergebnis ist auf dem ESP32 dasselbe.
- Zellenzahl, Paketlängen und Feld-Offsets sind benannte Konstanten (`NUM_CELLS` statt `4` usw.),
  die Länge des Log-Tags ist per `static_assert` abgesichert.

Gebaut mit ESPHome 2026.9.1, an einem Akku nicht getestet.


## [1.3.5] — 2026-09-30 — Webserver optional

### Geändert
- `example.yaml`: Der `web_server`-Block ist auskommentiert und als optional gekennzeichnet. Ohne
  `auth` konnte jeder im selben WLAN über Port 80 die Werte sehen und den ESP neu starten. Der
  auskommentierte Block enthält `auth` mit `type: digest` und Zugangsdaten aus `secrets.yaml`.

### Dokumentation
- README: neuer Abschnitt „Webserver (optional)“ zu den Risiken ohne Anmeldung und zur Absicherung.


## [1.3.4] — 2026-09-30 — Build ohne Warnungen

### Geändert
- `example.yaml`: `api: encryption: key` kommt jetzt aus `!secret api_encryption_key`. Der leere
  Schlüssel `""` wird seit ESPHome 2026.9.0 abgelehnt, das Beispiel ließ sich so nicht bauen.
- `example.yaml`: `ota` nutzt `encryption: {}` mit dem `api`-Schlüssel statt eines
  Platzhalter-Passworts. ESPHome warnte, dass das Passwort neben dem `api`-Schlüssel nur Flash und
  RAM kostet. Umstieg von einer Firmware mit OTA-Passwort: siehe README, Schritt 3.
- `example.yaml`: BLE-Scanfenster von 1100 ms auf `interval: 320ms`/`window: 300ms`. ESPHome
  warnt, dass lange Fenster bei gleichzeitigem WLAN zu Verbindungsabbrüchen führen können. Am
  Proxy noch nicht getestet.
- `dump_config()`: Klammern um die beiden `ESP_LOGCONFIG`-Zweige. Beim Logger-Level INFO fallen die
  Aufrufe weg, der leere `else`-Zweig löste `-Wempty-body` aus.

### Dokumentation
- README: Schritte 2 und 3 sowie das Konfigurationsbeispiel an `example.yaml` angepasst.


## [1.3.3] — 2026-04-29 — Cross-Task-Synchronisation

### Geändert
- `connected_` und `last_heartbeat_ms_` auf `std::atomic` umgestellt — verhindert Race Conditions zwischen BLE-GATT-Task und main loop

### Dokumentation
- Thread-Safety-Kommentar zum `link_quality_*`-Ringpuffer (bewusst nicht mutex-geschützt — torn updates verursachen nur kleinen Sample-Verlust, keinen Crash)


## [1.3.2] — 2026-04-23 — Link-Quality-Fixes

### Behoben
- `link_quality`: Timeout zählt jetzt gemäß erwarteter Paketrate (~1 Ausfall pro 1 s Stille statt 1 pro 15 s) — Metrik reagiert schneller auf Verbindungsabbruch
- `link_quality`: Strom- und Temperaturpakete zählen jetzt ebenfalls als Heartbeat (bisher nur Zellenspannungspakete) — verhindert falsch niedrige Werte wenn nur bestimmte Pakettypen ankommen
- `link_quality`: veröffentlicht `NAN` beim Trennen statt `0` — unterscheidet „kein Signal" von „schlechtes Signal"
- Temperaturbereich-Prüfung inklusiv (`>=` / `<=`) — Grenzwerte 2732 K und 3983 K werden jetzt korrekt akzeptiert
- Log-Prefix für Ective-Strompakete korrigiert (`"^:"` → `"0x5E:"`)

---

## [1.3.1] — 2026-04-21 — Link-Quality & Charging-Sensor-Fixes

### Behoben
- `link_quality`: Heartbeat-Uhr wird beim GATT-Connect gesetzt, damit der
  15-s-Timeout auch dann greift, wenn das BMS keine Zellenspannungs-Pakete
  liefert (vorher blieb die Metrik stumm)
- `battery_charging`: ±200 mA Hysterese hinzugefügt und Entscheidung auf den
  vorzeichenbehafteten Stromwert umgestellt — verhindert das Flackern des
  Binary-Sensors am Nulldurchgang

---

## [1.2.0] — 2026-04-12 — Aufräumen & Dokumentation

### Geändert
- `notify_handle_`-Member entfernt, Konstante `NOTIFY_HANDLE` direkt verwendet
- `NOTIFY_HANDLE` von `static const` auf `static constexpr` geändert
- Diverse veraltete und falsche Kommentare korrigiert

### Dokumentation
- README (DE + EN): Vollständig überarbeitet — einheitliche Struktur

---

## [1.1.1] — 2026-04-05 — Fixes

### Behoben
- ESP-IDF auf empfohlene Version gepinnt (`recommended`) — verhindert Build-Probleme mit neueren ESP-IDF-Releases
- Repo-URL in `example.yaml` auf Codeberg korrigiert

---

## [1.0.0] — 2026-03-29 — Erstveröffentlichung

### Hinzugefügt
- Komponente `bms` für Topband BMS via BLE (getestet mit Ective und Wattstunde 200 Ah LiFePO4)
- Sensoren: `soc`, `voltage`, `current`, `power`, `cell_voltage_1..4`, `temperature`, `capacity`, `cycles`, `delta_voltage`, `avg/min/max_cell_voltage`, `runtime`, `remaining_wh`, `remaining_ah`, `charge_power`, `discharge_power`, `soh`, `link_quality`
- Binary Sensors: `connected`, `battery_charging`, `cell_imbalance`
- BLE GATT: Service `0xFFE0`, Notify-Characteristic `0xFFE4` (Handle `0x0016`)
- Vollständig per Reverse-Engineering aus HCI-Snoop-Logs entwickelt — Packet-Parser per Länge/Inhalt
