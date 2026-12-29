# Standard components

Every board draws from this one list, so a value is the same orderable part on every board. The catalog entry in the `sprocklets` repo (`components/<name>.part`) holds the footprint and distributor fields; this page decides which parts to use.

## Rules

1. Boards **must** use a listed part when its value or function fits. Round to a listed value before adding a new one.
2. A new value **must** be added here first, with the reason no listed value works.
3. Each value has exactly **one** manufacturer part number per build (`tht`, `smt_0805`).
4. A part's builds **should** be pin-compatible: same pin numbers and functions in every package. One schematic can then serve every build, with only footprints and part numbers changing.

Surface-mount builds and boards are in [their own specification](surface-mount.md).

## Passives

| Value | Catalog name | `tht` | `smt_0805` | Use |
|-------|--------------|-------|------------|-----|
| 220 Ω | `220resistor` | Yageo CFR-25JB-52-220R | Vishay CRCW0805220RFKEA | LED load current, optocoupler LEDs on `G-RLY-01`, WS2812 data line, I/O protection on `G-GPIO-01` and `G-DST-01` |
| 1 kΩ | `1kresistor` | Yageo CFR-25JB-52-1K | Vishay CRCW08051K00FKEAC | Transistor base, indicator LEDs, series resistors on `DTR`/`RTS` of `P-PGM-FT` |
| 5.1 kΩ | `5k1resistor` | Yageo CFR-25JB-52-5K1 | Yageo RC0805FR-075K1L | USB-C `CC1`/`CC2` pull-downs, I2C pull-ups, `CPGM_OUT` pull-down on every cog, data line pull-up on `G-DHT-01` and `G-DST-01` |
| 10 kΩ | `10kresistor` | Yageo CFR-25JB-52-10K | Yageo RC0805FR-0710KL | Logic pull-ups and pull-downs, including the WS2812 data line |
| 100 nF | `100nfcapacitor` | KEMET C320C104K5R5TA | KEMET C0805C104K5RACTU | IC decoupling |
| 10 µF ceramic | `10ufcapacitor` | TDK FG26X7R1E106KRT00 | Murata GRM21BR61E106KA73L | Regulator input; regulator output on SMD builds |
| 10 µF tantalum | `10uftantalum` | KEMET T350E106K016AT | not used | LM1086 output only, which needs capacitor ESR |
| 100 µF electrolytic | `100ufcapacitor` | Panasonic EEU-FR1C101 | not used | Optional bulk capacitor on `+5V` at WS2812 outputs |

USB-C requires 5.1 kΩ on `CC1`/`CC2`, so that value is fixed and the I2C pull-ups share it. At 100 kHz (1000 ns maximum rise time) 5.1 kΩ allows about 230 pF of bus capacitance, against about 250 pF with 4.7 kΩ.

Not used in new designs: 470 Ω (use 1 kΩ), 4.7 kΩ (use 5.1 kΩ), 4.7 µF (use 10 µF).

## Protection and modules

| Function | Catalog name | Part | Use |
|----------|--------------|------|-----|
| Resettable fuse, 1.1 A hold | `ptc_1a1` | Bourns MF-R110, through-hole | `+5V` from the module on USB-powered controllers, and from the Pi on `C-RPI-01` |
| Resettable fuse, 2.5 A hold | `ptc_2a5` | Bourns MF-R250, through-hole | `+5V` input of through-hole power boards (`P-USB-CP`). Holds 2.08 A at 40 °C and 1.93 A at 50 °C, so the 2 A chain budget fits at room temperature. `ptc_1a1` holds too little |
| Supply isolation diode | `1n4001` | Vishay 1N4001-E3/54, through-hole | `+5V` to a module that has its own USB connector. Its forward drop keeps the feed below USB voltage, which a Schottky diode might not |
| Module socket, 1×8 | `socket_8` | Samtec SSW-108-01-T-S, two per board | Carries the D1 mini above the parts on `C-ESP-12` and `C-ESP-12P` |
| IC socket, DIP-8 | `dip8_socket` | Preci-Dip 115-87-308-41-003101, through-hole builds only | Carries the DIP-8 ATtiny85 and TC4427A. On the parts list, not a separate PCB footprint. Its 0.78 mm pins need 1.0 mm finished holes |
| ESP8266 host | `wemos_d1_mini` | WeMos D1 mini | `C-ESP-12`, `C-ESP-12P` |
| ESP32-H2 host | `esp32_h2_zero` | Waveshare ESP32-H2-Zero-M | `C-ESP-H2` |

## Semiconductors

| Function | Catalog name | `tht` | SMD builds | Pin-compatible |
|----------|--------------|-------|------------|----------------|
| Cog MCU | `attiny85` | ATTINY85-20PU (DIP-8) | ATTINY85-20SU (SOIC-8, 5.3 mm body) | Yes |
| NPN switch | `2222a` | PN2222A (TO-92) | MMBT2222A (SOT-23) | Yes, by pad name (`E`/`B`/`C`) |
| 3.3 V to 5 V buffer | `tc4427a` / `lv1t34` | Microchip TC4427ACPA (DIP-8) | Nexperia 74LV1T34GV-Q100H (SOT753) | No: each build needs its own schematic. Used for WS2812 data |
| Dual optocoupler | `ltv827` | Lite-On LTV-827 (DIP-8), any gain rank | — | Used on `G-RLY-01`. Outputs: 35 V maximum, polarized |
| `+3V3` regulator | `lm1086` / `az1117c` | TI LM1086CT-3.3 (TO-220) | Diodes AZ1117CH-3.3TRG1 (SOT-223) | Yes: 1 `GND`, 2 `VOUT` (tab), 3 `VIN` |

See [power](power.md) for regulator capacitors and thermal limits.

## Sensors

| Function | Catalog name | Part (all builds) |
|----------|--------------|-------------------|
| Temperature and humidity | `dht22` | Aosong DHT22 (AM2302), through-hole, 4 pins at 2.54 mm (`G-DHT-01`). A DHT11 fits the same holes |

## Connectors

| Function | Catalog name | Part (all builds) |
|----------|--------------|-------------------|
| Chain In | `cog_in` | Samtec TSW-106-16-G-S-RA |
| Chain Out | `cog_out` | Samtec SSW-106-02-G-S-RA |
| Power Out (`P-*`) | `pwr_out_8` | Samtec TSW-108-16-G-S-RA |
| PWR In (`C-*`) | `pwr_in_8` | Samtec SSW-108-02-G-S-RA |
| USB-C power input | `usb_c_tht` | GCT USB4085-GF-A, through-hole ([fabrication exception](mechanical.md#fabrication-exceptions)) |
| Raspberry Pi host connector | `pi_header_2x4` | Samtec TST-104-01-G-D, shrouded 2×4 header, 2.54 mm, vertical (`C-RPI-01` J1) |
| GPIO header, `C-ESP-12` and `C-ESP-12P` | `pin_header_2x5` | Würth 61301021121, or any standard 2×5 male pin header, 2.54 mm, vertical |
| GPIO header, `C-ESP-H2` | `pin_header_2x8` | Würth 61301621121, or any standard 2×8 male pin header, 2.54 mm, vertical |
| I2C header, `G-I2C-01` | `pin_header_1x5` | Würth 61300511121, or any standard 1×5 male pin header, 2.54 mm, vertical |
| Sensor module header, `G-DHT-01` | `pin_header_1x3` | Würth 61300311121, or any standard 1×3 male pin header, 2.54 mm, vertical |
| Qwiic / STEMMA QT | `qwiic` | JST SM04B-SRSS-TB(LF)(SN), 4-pin, 1 mm, SMD (`G-I2C-01` J4) |
| Raspberry Pi cable | `pi_cable_2x4` | Samtec IDSD-04-D-10.00, 2×4 IDC ribbon, socket to socket, 254 mm; parts list only (`C-RPI-01` W1) |
