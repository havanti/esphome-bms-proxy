<div align="center">

# ESPHome BMS Proxy

[![Release](https://img.shields.io/github/v/release/havanti/esphome-bms-proxy?style=flat-square&color=blue)](https://github.com/havanti/esphome-bms-proxy/releases) [![Stars](https://img.shields.io/github/stars/havanti/esphome-bms-proxy?style=flat-square&color=yellow)](https://github.com/havanti/esphome-bms-proxy) [![ESPHome](https://img.shields.io/badge/ESPHome-%E2%89%A52026.12.3-blue?style=flat-square)](https://esphome.io) [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg?style=flat-square)](LICENSE)

[Funktionen](#was-dieses-projekt-macht) • [Installation](#installation) • [Konfiguration](#konfigurationsoptionen) • [Feedback](#feedback--tests) • [Changelog](CHANGELOG.md)

🇩🇪 Deutsch | [🇬🇧 English](README.en.md)

*Beiträge willkommen, bitte als [Issue](../../issues) melden. Pull Requests können nur Collaborators öffnen.*

</div>

---

## Was dieses Projekt macht

Integriert **LiFePO4-Batteriemanagement-Systeme (BMS)** von Ective und Wattstunde in Home Assistant — über einen ESP32 als ESPHome BLE-Proxy. Der ESP32 verbindet sich per BLE direkt mit dem BMS und liefert die Werte als Sensoren. Der `bluetooth_proxy`-Block im Beispiel ist optional.

Das BMS-Protokoll wurde vollständig per Reverse-Engineering aus HCI-Snoop-Logs entwickelt.

**Unterstützte Geräte:**

| Gerät | Status |
|---|---|
| Ective LC 200L BT+LT | getestet ✅ |
| Wattstunde LIX 200 LT | getestet ✅ |
| Startcraft LIT200 | teilweise ([Issue #1](../../issues/1)): Temperatur fehlt, Laden wird angezeigt (positive Leistung), Entladen und Genauigkeit noch nicht bestätigt |
| Andere 4S-12V-BMS mit Service-UUID `0xFFE0` | möglicherweise kompatibel |

**Technische Daten der getesteten Akkus:**

| Eigenschaft | Ective LC 200L | Wattstunde LIX 200 LT |
|---|---|---|
| Nennspannung | 12,8 V | 12,8 V |
| Nennkapazität | 200 Ah / 2560 Wh | 200 Ah / 2560 Wh |
| Gemessene Kapazität¹ | 201,4 Ah | 202,7 Ah |
| Entladestrom Dauer / Spitze | 150 A / 200 A (30 s) | 200 A (30 min) / ≤350 A (3 s) |
| Ladestrom empf. / max. | ≤80 A / 100 A | 100 A / 150 A |
| Ladespannung | 14,6 V | 14,6 V |
| Ladezyklen | ≥3000 (@90 % DoD) | ≥3000 (@90 % DoD) |
| Selbstentladung | <3 %/Monat | ≤1,5 %/Monat |
| Heizelement | vorhanden | vorhanden |
| Pol-Anschlüsse | M8 | M8 |
| Maße L×B×H (mm) | 485×170×240 | 484×170×241 |
| Gewicht | 25,2 kg | 25,0 kg |
| Schutzart | IP65 | IP65 |
| Zertifizierungen | CE / UN38.3 / RoHS | — |

¹ Vom BMS gemeldete Kapazität (Sensor `capacity`). Als `nominal_capacity` eingetragen zeigt `soh` schon kleine
Verluste. Mit dem Nennwert 200 bleibt `soh` bei 100 %, bis die Kapazität unter 200 Ah fällt.

---

## Voraussetzungen

- **ESP32** mit BLE — empfohlen: M5Stack Atom oder ESP32-S3 DevKitC-1
- **Framework**: ESP-IDF (kein Arduino)
- **ESPHome** ≥ 2026.12.3
- **MAC-Adresse** des BMS (einmalig mit nRF Connect ermitteln)

---

## Installation

### Schritt 1: Komponente einbinden

```yaml
external_components:
  - source:
      type: git
      url: https://github.com/havanti/esphome-bms-proxy
    components: [bms]
    refresh: always
```

### Schritt 2: Konfiguration erstellen

Die Datei [`example.yaml`](example.yaml) als Ausgangspunkt verwenden. MAC-Adressen eintragen, WLAN-Zugangsdaten und
`api_encryption_key` in `secrets.yaml` hinterlegen. Der Schlüssel muss ein 32-Byte-Base64-Schlüssel
sein, zum Beispiel erzeugt mit `openssl rand -base64 32`. Ein leerer Schlüssel wird seit ESPHome
2026.9.0 abgelehnt.

### Schritt 3: Flashen

```bash
esphome run example.yaml
```

OTA-Update nach dem Erstflash:

```bash
esphome run example.yaml --device 192.168.x.x
```

`encryption: {}` im `ota`-Block verschlüsselt die Übertragung mit dem `api`-Schlüssel, ein eigenes
OTA-Passwort ist nicht nötig. Läuft auf dem ESP32 noch eine Firmware, die mit ESPHome vor 2026.9.0 oder
ohne `api`-Schlüssel gebaut wurde, bricht das Update mit `the device did not offer encryption` ab. Dann
einmal ohne den `encryption`-Block installieren (mit dem bisherigen `password`, falls die alte Firmware
ein OTA-Passwort hatte) und danach `encryption: {}` wieder einfügen.

### Webserver (optional)

In [`example.yaml`](example.yaml) ist der `web_server`-Block auskommentiert. Eingeschaltet zeigt der ESP32 auf
Port 80 eine eigene Weboberfläche mit allen Akkuwerten, ohne Home Assistant. Ohne `auth` ist sie
nicht geschützt: Jeder im selben WLAN kann die Werte ansehen, den ESP neu starten und die Logs
mitlesen, etwa auf Campingplätzen oder in fremden WLANs. Der `api`-Schlüssel sichert nur die
Verbindung zu Home Assistant, die Weboberfläche läuft unverschlüsselt über HTTP. Wer den Webserver
nutzen will, kommentiert im Beispiel auch die `auth`-Zeilen ein und trägt `web_username` und
`web_password` in `secrets.yaml` ein. `type: digest` schickt das Passwort nicht im Klartext, die
Seiten bleiben aber unverschlüsselt, deshalb den Webserver nur im eigenen Netz betreiben.

---

## Beispielkonfiguration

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
  - mac_address: "XX:XX:XX:XX:XX:XX"  # MAC-Adresse des BMS
    id: bms_ble
    auto_connect: true

bms:
  - ble_client_id: bms_ble
    soc:
      name: "Ladezustand"
    voltage:
      name: "Spannung"
    current:
      name: "Strom"
    power:
      name: "Leistung"
    cell_voltage_1:
      name: "Zelle 1"
    cell_voltage_2:
      name: "Zelle 2"
    cell_voltage_3:
      name: "Zelle 3"
    cell_voltage_4:
      name: "Zelle 4"
    temperature:
      name: "Temperatur"
    delta_voltage:
      name: "Zell-Delta"
    min_cell_voltage:
      name: "Zelle Min"
    max_cell_voltage:
      name: "Zelle Max"
    avg_cell_voltage:
      name: "Zelle Ø"
    capacity:
      name: "Kapazität"
    cycles:
      name: "Ladezyklen"
    nominal_capacity: 200.0
    soh:
      name: "State of Health"
    battery_charging:
      name: "Laden"
    connected:
      name: "BLE Verbunden"
    cell_imbalance:
      name: "Zell-Ungleichgewicht"
    cell_imbalance_threshold: 50
    runtime:
      name: "Restlaufzeit"
    remaining_ah:
      name: "Restladung"
    remaining_wh:
      name: "Restenergie"
    charge_power:
      name: "Ladeleistung"
    discharge_power:
      name: "Entladeleistung"
    link_quality:
      name: "Verbindungsqualität"
```

Für mehrere BMS je Akku einen eigenen Eintrag unter `ble_client:` (MAC-Adresse und eigene `id`) und unter
`bms:` (mit der passenden `ble_client_id`) anlegen. Die Namen müssen sich je Akku unterscheiden, zum Beispiel
„Akku 1 Spannung“, sonst lehnt ESPHome die Konfiguration ab. Ab vier Akkus zusätzlich `max_connections`
unter `esp32_ble:` auf die Anzahl der Akkus setzen (Standard 3, höchstens 9).

---

## Konfigurationsoptionen

Alle Optionen unter `bms:` sind optional. `ble_client_id` muss nur angegeben werden, wenn mehr als ein
`ble_client` konfiguriert ist.

| Option | Typ | Beschreibung |
|---|---|---|
| `ble_client_id` | ID | `id` des `ble_client`-Eintrags für diesen Akku (Pflicht bei mehr als einem `ble_client`) |
| `soc` | Sensor | Ladezustand in % |
| `voltage` | Sensor | Gesamtspannung in V |
| `current` | Sensor | Strom in A (positiv = laden, negativ = entladen) |
| `power` | Sensor | Leistung in W |
| `cell_voltage_1`–`4` | Sensor | Einzelne Zellspannungen in V |
| `temperature` | Sensor | Temperatur in °C |
| `avg_cell_voltage` | Sensor | Durchschnittliche Zellspannung in V |
| `delta_voltage` | Sensor | Zelldifferenz in V |
| `min_cell_voltage` | Sensor | Niedrigste Zellspannung in V |
| `max_cell_voltage` | Sensor | Höchste Zellspannung in V |
| `capacity` | Sensor | Gemessene Kapazität in Ah |
| `cycles` | Sensor | Anzahl Ladezyklen |
| `remaining_ah` | Sensor | Verbleibende Ladung in Ah |
| `remaining_wh` | Sensor | Verbleibende Energie in Wh |
| `charge_power` | Sensor | Ladeleistung in W (0 beim Entladen) |
| `discharge_power` | Sensor | Entladeleistung in W (0 beim Laden) |
| `runtime` | Sensor | Geschätzte Restlaufzeit in Minuten (nur beim Entladen) |
| `nominal_capacity` | Zahl (Ah) | Nennkapazität für State-of-Health-Berechnung, ≥ 0 (Standard: 0 = deaktiviert) |
| `soh` | Sensor | State of Health in % (erfordert `nominal_capacity`) |
| `link_quality` | Sensor | BLE-Verbindungsqualität in % (Anteil gültiger Pakete in den letzten 100 Einträgen, steigt nach dem Verbinden erst an) |
| `battery_charging` | Binary Sensor | `true` wenn der Akku lädt |
| `connected` | Binary Sensor | `true` wenn BLE-Verbindung besteht |
| `cell_imbalance` | Binary Sensor | `true` wenn Zelldifferenz den Schwellwert überschreitet |
| `cell_imbalance_threshold` | Zahl (mV) | Schwellwert für `cell_imbalance`, ganzzahlig 1–1000 (Standard: 50 mV) |

### Zelldifferenz-Schwellwerte

| Delta | Bewertung |
|---|---|
| < 20 mV | Optimal |
| 20–30 mV | Normal — Balancer aktiv |
| 30–50 mV | Beobachten |
| 50–100 mV | Warnung (Standard-Schwellwert) |
| > 100 mV | Kritisch |

---

## Feedback & Tests

Wer diese Komponente ausprobiert, dessen Feedback ist sehr willkommen!

Bitte mit dem eigenen Setup testen und mitteilen, wie es läuft — ob alles reibungslos funktioniert oder Probleme auftreten. Einfach ein [Issue](../../issues) mit den Ergebnissen, Fehlerberichten oder Verbesserungsvorschlägen öffnen. Jeder Bericht hilft, dieses Projekt für alle besser zu machen.

---

## Lizenz

GPL-3.0, siehe [LICENSE](LICENSE).

## Markenhinweis

Ective, Wattstunde und Startcraft sind Marken ihrer jeweiligen Eigentümer. Dieses Projekt ist eine unabhängige, von der Community getriebene Open-Source-Initiative und steht in keiner Verbindung zu den Markeninhabern, wird von ihnen weder empfohlen noch unterstützt. Die Verwendung dieser Markennamen in diesem Repository dient ausschließlich der technischen Identifikation und Kompatibilitätsbeschreibung.

## Haftungsausschluss

Die Nutzung dieses Projekts erfolgt vollständig freiwillig und auf eigene Gefahr.

Diese Software wird „wie besehen“ ohne jegliche ausdrückliche oder stillschweigende Gewährleistung bereitgestellt. Die Autor(en) übernehmen keinerlei Haftung für Schäden an Personen, Eigentum, Fahrzeugen, Batteriesystemen oder sonstigen Vermögenswerten, die durch die Nutzung, missbräuchliche Verwendung oder Nichtnutzbarkeit dieser Software oder der hierin enthaltenen Konfigurationen entstehen. Dies schließt unter anderem Schäden ein, die auf fehlerhafte Konfiguration, unerwartetes Geräteverhalten, Software-Fehler oder Hardware-Ausfälle zurückzuführen sind.

Vor der Nutzung dieses Projekts mit einem Batteriesystem ist sicherzustellen, dass das betreffende System vollständig verstanden wird und alle geltenden Sicherheitsvorschriften eingehalten werden. Neue Konfigurationen immer unter Aufsicht testen.
