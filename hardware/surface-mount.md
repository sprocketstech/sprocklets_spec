<!-- unpublished: the website leaves this file out, and every line that links to it -->
# Surface-mount builds and boards

This page holds everything that applies only to the `smt_0402` build and to the boards that exist only in surface-mount. For the rest, the other specifications apply unchanged. None of these boards has been built yet.

## The `smt_0402` build

The surface-mount build, for assembly by PCBWay. Everything is surface-mount, and as small as its job allows, except:

| Part | In the `smt_0402` build |
|------|-------------------------|
| Samtec chain and power connectors, terminal blocks | Through-hole, the same parts as on every build |
| Pin headers | Through-hole and **optional**: the footprint stays on the board, but the header is not on the parts list. This does not cover the programming header of `P-PGM-FT` and the shrouded host connector of `C-RPI-01`, which stay fitted |
| DHT22 on `G-DHT-01` | Through-hole, soldered by hand after assembly; not on the parts list |
| IC sockets | Not used |

Resistors and capacitors are 0402. The 10 µF capacitor stays 0805, because a 0402 loses much of its capacitance under DC bias and the AZ1117C needs 10 µF. The 220 Ω resistor is a 0.2 W type, for the LED current it carries.

`P-USB-CP` differs from its `tht` build in two more ways:

- Its mounting holes are 3.8 mm from the long edges.
- Its USB-C connector meets all the [fabrication rules](mechanical.md#fabrication-rules), so the [exception](mechanical.md#fabrication-exceptions) for J2 applies to the `tht` build only.

## Parts

The rules of [standard components](components.md) apply, with one manufacturer part number per value for this build too. Parts not listed here are the same as on the other builds.

| Value or function | Catalog name | `smt_0402` | Use, where it differs |
|-------------------|--------------|------------|-----------------------|
| 220 Ω | `220resistor` | Panasonic ERJ-PA2F2200X (0.2 W) | |
| 1 kΩ | `1kresistor` | Yageo RC0402FR-071KL | |
| 5.1 kΩ | `5k1resistor` | Yageo RC0402FR-075K1L | Also the sensor bus pull-ups on `G-SHT-01` |
| 10 kΩ | `10kresistor` | Yageo RC0402FR-0710KL | Also the boot pins of the ESP modules |
| 100 nF | `100nfcapacitor` | Samsung CL05B104KO5NNNC | |
| 1 µF ceramic | `1ufcapacitor` | Samsung CL05A105KA5NQNC | Reset delay on the ESP32-H2's `EN` pin (`C-ESP-H2P`). Espressif asks for 1 µF with 10 kΩ; 100 nF and 10 µF are both too far off |
| 10 µF ceramic | `10ufcapacitor` | As `smt_0805` | Also the supply of the ESP modules on `C-ESP-12F` and `C-ESP-H2P` |
| 10 µF tantalum | `10uftantalum` | As `10ufcapacitor` | |
| 100 µF electrolytic | `100ufcapacitor` | Panasonic EEE-FK1C101P (6.3 × 5.8 mm) | |
| Resettable fuse, 1.1 A hold | `ptc_1a1` | Bourns MF-NSMF125/8X-2 (1206, 1.25 A hold) | |
| Resettable fuse, 2.5 A hold | `ptc_2a5` | Bourns MF-MSMF250/16X-2 (1812, 2.5 A hold) | |
| ESP8266 host | `esp_12f` | Ai-Thinker ESP-12F, soldered flat | `C-ESP-12F` |
| ESP32-H2 host | `esp32_h2_mini_1` | Espressif ESP32-H2-MINI-1-H4S, soldered flat | `C-ESP-H2P` |
| NPN switch | `2222a` | Diodes MMBT2222ALP4-7B (DFN1006-3) | Pin-compatible by pad name (`E`/`B`/`C`) |
| 3.3 V to 5 V buffer | `tc4427a` | Microchip TC4427AEUA (MSOP-8) | Pin-compatible with the DIP-8, so it shares the `tht` schematic |
| Dual optocoupler | `ltv827` | Lite-On LTV-827S-TA1 (SMD-8, gull wing) | Pin-compatible with the DIP-8, so it shares the `tht` schematic. `G-RLY-01` keeps its 4 mm [isolation distance](drivers.md#isolation) |
| Temperature and humidity | `sht40` | Sensirion SHT40-AD1B-R2, 1.5 × 1.5 mm, I2C address `0x44` | `G-SHT-01` |
| USB-C power input | `usb_c_tht` | GCT USB4105-GF-A, SMD contacts with through-hole shell tabs | `P-USB-CP` |
| GPIO header | `pin_header_2x5`, `pin_header_2x8` | As on the other builds, optional | Also `C-ESP-12F` (2×5) and `C-ESP-H2P` (2×8) |

KiCad's stock `C_0402_1005Metric` and `R_0402_1005Metric` footprints serve the 0402 parts.

## `C-ESP-12F` and `C-ESP-H2P` — surface-mount controllers

Both boards are 4 su long (50.8 mm). None has been built yet.

The surface-mount counterparts of the ESP controllers, with the bare radio module soldered to the board. Both take `+5V` and `+3V3` from a power board through PWR In, so they have no USB connector, regulator or fuse.

| Property | `C-ESP-12F` | `C-ESP-H2P` |
|----------|-------------|-------------|
| Host module | Ai-Thinker ESP-12F (`esp_12f`), ESP8266 | Espressif ESP32-H2-MINI-1 (`esp32_h2_mini_1`) |
| Replaces | `C-ESP-12` and `C-ESP-12P` | `C-ESP-H2` |
| I2C and PGM pins | SDA=GPIO4, SCL=GPIO5, PGM=GPIO2 | SDA=GPIO10, SCL=GPIO11, PGM=GPIO12 |
| GPIO header (optional) | J5, 2×5, the pinout of `C-ESP-12` | J3, 2×8, the pinout of `C-ESP-H2` |
| Host firmware | As `C-ESP-12` | As `C-ESP-H2` |

PWR In connections:

| PWR In | `C-ESP-12F` | `C-ESP-H2P` |
|--------|-------------|-------------|
| 4 `TX` | TXD (GPIO1) | TXD (GPIO24) |
| 5 `RX` | RXD (GPIO3) | RXD (GPIO23) |
| 6 `GPIO0` | GPIO0 | **GPIO9**, the ESP32-H2's boot select pin |
| 7 `RST` | RST | EN |
| 8 `ADC` | ADC, 0–1 V, no divider | not connected |

| Part | Board | Function |
|------|-------|----------|
| R2, R3 / R1, R2 | `C-ESP-12F` / `C-ESP-H2P` | 5.1 kΩ I2C pull-ups to `+3V3` |
| R1, R4, R5, R6 | `C-ESP-12F` | 10 kΩ pull-ups on EN, RST, GPIO0 and GPIO2, for a normal start |
| R7 | `C-ESP-12F` | 10 kΩ from GPIO15 to `GND`, which the module needs at boot |
| R3, C3 | `C-ESP-H2P` | 10 kΩ and 1 µF on EN: holds the module in reset until its supply is stable |
| R4 | `C-ESP-H2P` | 10 kΩ pull-up on GPIO8, needed for serial download |
| C1, C2 | Both | 100 nF and 10 µF from `+3V3` to `GND`, next to the module's supply pin |

- **Programming:** with `P-PGM-FT` on PWR In. After the first time, `C-ESP-12F` can be updated over Wi-Fi.
- **Shared pins:** `TX` of both boards and `RX` of `C-ESP-H2P` are also on the GPIO header. Leave those header pins free while programming.
- **Module supply:** the ESP32-H2 module asks for a 3.3 V supply that can deliver 0.35 A for short peaks. The 300 mA limit on `+3V3` is a continuous, thermal one, so it still applies.
- **Antenna:** the antenna end **must** be at a board edge, with no copper under it on either layer. On `C-ESP-H2P`, also keep copper away beside it: 15 mm is ideal, and the 6.3 mm of this board is what the chain connectors leave.
- **ESP32-H2:** no Wi-Fi, see [`C-ESP-H2`](controllers.md#c-esp-h2--esp32-h2-controller). Its USB pins (GPIO26, GPIO27) are not connected.
- **Pull-down on GPIO15:** R7 on `C-ESP-12F` does what the D1 mini does with its own 12 kΩ. The names in brackets in the [GPIO header](controllers.md#gpio-header) table are the D1 mini's.
- **GPIO3 (`RX`)** is not on the `C-ESP-12F` header, because the programmer on PWR In drives it.
- **Mounting holes:** none needed, because the power board has them.

## `G-SHT-01` — temperature and humidity, surface-mount

In development: board and firmware are done, but none has been built, and there is no host support yet.

| Property | Value |
|----------|-------|
| Device ID | See [device ID registry](../protocol/device-ids.md) |
| Device version | `0x0001` |
| Function | Reads a Sensirion SHT40 and reports temperature and humidity |
| Form | `2su_wtiny` |
| Board source | `boards/cogs/G-SHT-01/G-SHT-01.sboard` |
| Parts delta | `sht40`, 2 × `5k1resistor` (sensor bus pull-ups), `100nfcapacitor` |

The SHT40 has a fixed I2C address (`0x44`) inside the range of assigned cog addresses, and the chain may hold several of these cogs. So it **must not** be on the chain bus: the cog reads it over a bus of its own, driven in software.

| Signal | U2 (SHT40) pin | ATtiny85 |
|--------|----------------|----------|
| `SDA` of the sensor | 1 | PB3, 5.1 kΩ pull-up (R1) |
| `SCL` of the sensor | 2 | PB4, 5.1 kΩ pull-up (R2) |
| `+3V3` | 3 | — |
| `GND` | 4 | — |

- **Heat:** the sensor measures the board as much as the air. Place it at a long edge, away from the ATtiny85 and the `+5V` track, with no copper pour under it.
- **Assembly:** the sensor's opening **must** stay free of flux, coating and cleaning liquid. Don't wash the board after the sensor is soldered.

| Register | Name | Access | Meaning |
|----------|------|--------|---------|
| 5 | `interval` | read/write | Seconds between readings, 1–255, default 10. 0 counts as 1 |
| 6 | `status` | read-only | 0 = no reading yet, 1 = the values are valid, 2 = the sensor doesn't answer, 3 = bad data (checksum) |
| 7 | `readCount` | read-only | Goes up with every good reading, wrapping from 255 to 0 |
| 8 | `temperature` | read-only | `int16`, 0.01 °C |
| 10 | `humidity` | read-only | `uint16`, 0.01 % relative humidity, limited to 0–100 % |

- The first reading comes about 25 ms after the cog gets its address.
- **Errors:** a failed reading is repeated after 1 s. `status` shows an error after 3 failures in a row; the values then keep the last good reading, and the host **must not** report them as current.
- A new `interval` applies after the next reading.
- **Consistent values:** as on `G-DHT-01`, the host reads `readCount` before and after the values, and repeats if it changed.
- Interrupts stay on while the sensor is read, so the cog doesn't hold up the chain bus.

ESPHome integration: not written yet.
