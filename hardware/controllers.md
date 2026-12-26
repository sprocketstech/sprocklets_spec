# Controllers

Controllers (`C-` boards) are the I2C bus master for a Sprocklet chain. They connect to a host platform (Wi-Fi MCU, Raspberry Pi, etc.), run integration firmware, and manage cog discovery and addressing at boot.

Surface-mount builds and boards are in [their own specification](surface-mount.md).

## Role

A controller board:

- Provides I2C pull-ups and acts as the sole bus master.
- Drives the `CPGM` line to bootstrap the daisy-chain address programming sequence.
- Runs host firmware that reads and writes cog registers (e.g. ESPHome on ESP8266).
- Passes `+5V` and `+3V3` from PWR In through to downstream cogs unchanged. The `+3V3` rail comes from the power board, or from the host module on a [USB-powered controller](#usb-powered-controllers).

A chain has exactly one controller. It is always the first logical board after any upstream power injection.

## Requirements

| Requirement | Detail |
|-------------|--------|
| I2C master | Must implement I2C in master mode on `SDA`/`SCL` |
| PGM output | Must drive `CPGM` (GPIO, open-drain or push-pull per design) |
| Address programming | Must implement the chain bootstrap sequence at startup |
| Monitoring | Must detect cogs that reset while running, address them again and restore their settings ([monitoring and recovery](../protocol/i2c.md#monitoring-and-recovery)) |
| Fault reporting | Must report faults and repeated resets to the host platform |
| Pull-ups | Must provide I2C pull-up resistors on `SDA` and `SCL`; on `C-RPI-01` the host's own pull-ups serve |
| Connectors | **Chain Out** socket (standard cog bus to first cog); **PWR In** socket (power/programming input) unless the controller is [USB-powered](#usb-powered-controllers) |
| Host interface | Must expose a connection to the host platform (Wi-Fi module, Pi header, etc.) |

Controllers do **not** use the cog `{N}su_wtiny` form factor. They are sized to fit their host module and connectors.

## USB-powered controllers

A controller whose host module has its own USB connector **may** power the chain from that connector instead of a power board.

| Requirement | Detail |
|-------------|--------|
| PWR In | **Must not** be fitted, so a power board can't be connected while USB is the source |
| `+5V` | From the module's 5 V pin through a resettable fuse: 1.1 A hold (`ptc_1a1`) |
| `+3V3` | From the module's own regulator. The 300 mA chain limit still applies and includes the module itself |
| Budget | **1 A** on `+5V` for the whole chain, module included, instead of 2 A |
| Supply | A USB source that can deliver at least 1.5 A at 5 V. A computer port may supply only 500 mA |

Traces stay at the 2 A class.

[`C-RPI-01`](#c-rpi-01--raspberry-pi-adapter) follows these rules with a Raspberry Pi as the host: `+5V` comes from the Pi's 5 V header pin through `ptc_1a1`, and `+3V3` from the Pi's 3.3 V header pin. The Pi's own supply (its USB-C power supply) **must** cover the Pi and the chain together.

## Modules with USB on a power-board chain

Many host modules connect their USB 5 V straight to their 5 V pin. When such a module is powered through PWR In, the controller **must** feed that pin from `+5V` through a series silicon diode (`1n4001`, cathode to the module), and **must not** have any other connection between the two. The module then runs from the power board until USB is plugged in. USB voltage is higher than the diode's output, so the diode blocks: USB runs the module, the power board runs the chain, and neither feeds the other.

With the power board on, the diode still leaves about 4.2 V on the module's USB connector. A computer that is switched off can draw a small current from it, and a USB-C to USB-C connection may not start. Use a USB-A to USB-C cable in that case.

## Address programming

At startup the controller runs `programAddresses()`:

1. Drive `CPGM` low for at least 10 ms, then high — resets the whole chain, then boots the first cog at I2C address `0x0A`.
2. For each configured cog (in `position` order):
   - Write the cog's address (`position + 0x10` unless [addresses are reserved](../protocol/i2c.md#reserved-addresses)) to register `0xff` at address `0x0A`, repeating every 5 ms until it is acknowledged (give up after 200 ms, see [the full sequence](../protocol/i2c.md#step-by-step)).
   - Check that the cog answers at its new address.
   - Read device ID at register 0 to verify the cog type matches configuration.
3. The addressed cog asserts `CPGM_OUT`, waking the next cog at `0x0A`.
4. Repeat until all configured cogs are addressed or no response is received.

Assigned addresses start at `0x10` (16 decimal). Position 0 → `0x10`, position 1 → `0x11`, etc., skipping [reserved addresses](../protocol/i2c.md#reserved-addresses).

The host configuration (e.g. ESPHome YAML) must list cogs in the same order they are physically plugged into the chain.

## Fault sensors

An ESPHome controller exposes the conditions in [fault reporting](../protocol/i2c.md#fault-reporting) as entities of the `sprocklet` component. All are optional in the YAML.

| Key | Entity | Reports |
|-----|--------|---------|
| `fault` | Binary sensor, device class `problem` | A cog is offline, or held in its load-off state after a reset loop |
| `unstable` | Binary sensor, device class `problem` | Resets in the last hour reached `reset_threshold` |
| `resets_last_hour` | Sensor, diagnostic | Number of reset events in the last hour |
| `fault_detail` | Text sensor, diagnostic | Position and cause of the latest problem, e.g. `cog 3: offline`, `cog 3: reset loop`, `cog 3: wrong device`, `cog 3: unsupported version 4`, `cog 3: repeated resets` (only `unstable` is on); `OK` when both binary sensors are off |

```yaml
sprocklet:
  reset_threshold: 3        # resets per hour that count as unstable
  fault:
    name: "Sprocklet fault"
  unstable:
    name: "Sprocklet unstable"
  resets_last_hour:
    name: "Sprocklet resets"
  fault_detail:
    name: "Sprocklet fault detail"
```

The number is the cog's `position`, which starts at 0 for the cog plugged into the controller. Positions **must** have no gaps, because a cog after a missing one can't be addressed.

The count lives in RAM and starts at 0 when the controller restarts. Entities of an offline cog keep their last value; `fault` is what shows that it is stale.

## Other I2C devices in ESPHome

The `sprocklet` component is also an ESPHome I2C bus, so stock components can use devices on the chain, connected through [`G-I2C-01`](connector-and-bus.md#g-i2c-01--i2c-breakout). Their addresses are reserved automatically. List in `reserved_addresses` the devices that ESPHome has no component for:

```yaml
i2c: []                       # ESPHome's I2C support, without a second bus

sprocklet:
  id: mainboard
  reserved_addresses: [0x23]

sensor:
  - platform: bme280_i2c
    i2c_id: mainboard         # on the chain
    address: 0x76
```

## Reference designs

### `C-ESP-12` and `C-ESP-12P` — ESP8266 controllers

Two boards with the same host module, pin assignment, firmware and GPIO header. They differ in how they are powered:

| Board | Power | Mounting holes |
|-------|-------|----------------|
| `C-ESP-12` | The module's USB connector ([USB-powered](#usb-powered-controllers)); no PWR In | Two, at the USB end |
| `C-ESP-12P` | PWR In, from `P-USB-CP` or `P-PGM-FT`. Use this board for modules without a USB connector | None: the power board has them |

| Property | Value |
|----------|-------|
| Host MCU | ESP8266 (ESP-12 module) on a WeMos D1 mini or compatible board (`wemos_d1_mini`) |
| Integration | ESPHome via `esphome-sprocklets` |
| Default I2C pins | SDA=GPIO4 (`D2`), SCL=GPIO5 (`D1`), PGM=GPIO2 (`D4`). `SDA` and `SCL` are the pins marked so on the module. The ESP8266 does I2C in software on any pin |
| GPIO header | J5, 2×5 ([pinout](#gpio-header)) |
| Chain Out | Standard cog bus socket to first downstream cog |

The ESP8266 runs ESPHome firmware with the `sprocklet` external component. Child components (`sprocklet_led5v`, `sprocklet_ledws`, etc.) map to physical cogs by `position` and device ID.

| Part | Board | Function |
|------|-------|----------|
| F1 | `C-ESP-12` | Resettable fuse from the module's 5 V pin to `+5V`. Carries the whole chain |
| D1 | `C-ESP-12P` | Diode from `+5V` to the module's 5 V pin. Isolates the power board from module USB ([why](#modules-with-usb-on-a-power-board-chain)) |
| R2, R3 | Both | I2C pull-ups to `+3V3` |
| R4 | `C-ESP-12P` | 1 kΩ between PWR In `RX` and the module `RX`. Limits the current when the module's USB-serial chip drives the same pin |

On `C-ESP-12` the module's 3.3 V output supplies `+3V3`. On `C-ESP-12P` that pin **must** stay unconnected, so the module's regulator and the power board's never drive the same rail.

A module with a USB-serial chip is programmed over its own USB connector; its chip overrides PWR In `RX`. Programming through PWR In works only on modules without one.

On `C-ESP-12P`, `A0` is connected to PWR In `ADC`. The D1 mini has its own divider on `A0` (220 kΩ / 100 kΩ), so a 0–1 V signal on PWR In `ADC` reads about 0.31 times its value.

#### Connectors

| Connector | Type | Pins | Pinout | Connects to |
|-----------|------|------|--------|-------------|
| PWR In (`C-ESP-12P`) | Socket (`SSW-108-02-G-S-RA`) | 8 | [Controller power](connector-and-bus.md#controller-power--pwr-in-socket-female-8-pin) | `P-USB-CP`, `P-PGM-FT` |
| Chain Out | Socket (`SSW-106-02-G-S-RA`) | 6 | [Chain bus Out](connector-and-bus.md#chain-bus--out-socket-female) | First cog In plug |

The PWR In socket does **not** use the cog chain pinout. Power boards plug in here; cogs plug into Chain Out.

See [controller PCB layout](connector-and-bus.md#controller-pcb-layout-c-esp-12) for placement rules.

### `C-ESP-H2` — ESP32-H2 controller

| Property | Value |
|----------|-------|
| Host MCU | ESP32-H2 on a Waveshare ESP32-H2-Zero (`esp32_h2_zero`), fitted on 2.54 mm headers |
| Radio | Bluetooth LE, Zigbee and Thread. The ESP32-H2 has **no Wi-Fi** |
| I2C and PGM pins | SDA=GPIO10, SCL=GPIO11, PGM=GPIO12. The chip's hardware I2C works on any GPIO |
| GPIO header | J1, 2×8 ([pinout](#gpio-header)) |
| Power | The module's USB-C connector only ([USB-powered](#usb-powered-controllers)); no PWR In |
| Chain Out | Standard cog bus socket to first downstream cog |

The three bus pins are adjacent on the module and avoid its strapping pins (GPIO8, GPIO9, GPIO25) and USB pins (GPIO26, GPIO27). Keep copper out from under the module's antenna end, and place that end at a board edge where possible.

The board runs ESPHome (ESP-IDF framework) with the same `sprocklet` component as `C-ESP-12`. Any network that ESPHome supports on the ESP32-H2 may be used:

| Network | Needs | Limits (ESPHome 2026.12) |
|---------|-------|--------------------------|
| Zigbee | A Zigbee coordinator (ZHA or Zigbee2MQTT) | Switches, numbers, sensors and binary sensors only. Lights and text sensors are not exposed, so on/off and brightness go through a template switch and number; effects and per-LED colour are not available |
| Thread | A Thread border router | None known: lights work as over Wi-Fi |

The controller is always powered, so on Zigbee it **should** run as a router.

### `C-RPI-01` — Raspberry Pi adapter

| Property | Value |
|----------|-------|
| Host | Any Raspberry Pi with the 40-pin GPIO header |
| Integration | `sprocklet_pi` (Python package and `sprocklet` command) |
| I2C and PGM pins | SDA=GPIO2 (pin 3), SCL=GPIO3 (pin 5), PGM=GPIO4 (pin 7); I2C bus 1 (`/dev/i2c-1`) at 100 kHz |
| Power | From the Pi ([USB-powered](#usb-powered-controllers)): `+5V` from pin 4 through F1, `+3V3` from pin 1; no PWR In |
| Host connector | J1, shrouded 2×4 header (`pi_header_2x4`), joined to Pi pins 1–8 by a 2×4 IDC cable (`pi_cable_2x4`) |
| Chain Out | Standard cog bus socket to first downstream cog |

The cable is wired pin *n* ↔ pin *n*, so J1 pin *n* is Pi header pin *n*:

| J1 / Pi pin | Pi signal | Net |
|-------------|-----------|-----|
| 1 | 3V3 | `+3V3` |
| 2 | 5V | not connected |
| 3 | GPIO2 (SDA1) | `SDA` |
| 4 | 5V | through F1 to `+5V` |
| 5 | GPIO3 (SCL1) | `SCL` |
| 6 | GND | `GND` |
| 7 | GPIO4 | `CPGM_OUT` (Chain Out pin 6) |
| 8 | GPIO14 (TXD) | not connected |

| Part | Function |
|------|----------|
| J1 | Host connector. The shroud keys the cable at the board end |
| F1 | Resettable fuse (`ptc_1a1`) from Pi 5 V to `+5V`. Keeps a chain fault from pulling down the Pi's supply |
| J2 | Chain Out |
| W1 | The cable, on the parts list only |

- **Pull-ups:** the Pi has fixed 1.8 kΩ pull-ups to 3.3 V on GPIO2 and GPIO3. They are the bus pull-ups, so `C-RPI-01` has none of its own.
- **`+3V3` budget:** Raspberry Pi doesn't publish a current limit for the 3.3 V header pins; 50 mA is the figure usually quoted. The chain's `+3V3` load (about 10 mA per cog) **should** stay within it. Chains with more cogs, or with `+3V3` loads, need a controller with a power board.
- **Cable orientation:** the Pi's header has no shroud, so the cable's Pi end fits rotated or shifted. Its pin 1 (striped wire) **must** go on Pi pin 1. A rotated or shifted cable puts 5 V on Pi GPIO pins and can damage the Pi.
- **GPIO4:** it is also the default pin of the Pi's 1-Wire overlay (`w1-gpio`), which **must not** be enabled with `C-RPI-01`.

## GPIO header

`C-ESP-12`, `C-ESP-12P` and `C-ESP-H2` bring the module's free GPIO out on a standard male 2.54 mm pin header, two rows, vertical. Power sits where it does on a Raspberry Pi header: pin 1 is 3.3 V, pins 2 and 4 are 5 V, pin 6 is `GND`. The chain's `SDA`, `SCL` and `CPGM` are not on it. `C-RPI-01` has no GPIO header, because the Pi's own is accessible.

The silkscreen **must** label each pin with its GPIO number (or `3V3`, `5V`, `GND`), not with a function.

`C-ESP-12` and `C-ESP-12P` J5 (`pin_header_2x5`):

| Pin | Label | Pin | Label |
|-----|-------|-----|-------|
| 1 | 3V3 | 2 | 5V |
| 3 | GPIO14 (`D5`) | 4 | 5V |
| 5 | GPIO12 (`D6`) | 6 | GND |
| 7 | GPIO13 (`D7`) | 8 | GPIO1 (`TX`) |
| 9 | GPIO15 (`D8`) | 10 | GPIO16 (`D0`) |

- GPIO14, 12, 13 and 15 are the hardware SPI pins (clock, MISO, MOSI, chip select). GPIO13 and GPIO15 can also carry UART0 (RX, TX).
- **GPIO15** must be low at boot. The module pulls it down with 12 kΩ.
- **GPIO1** is an output only: it is net `TX`, shared with the module's USB-serial chip (and PWR In on `C-ESP-12P`), and prints boot messages. It must not be held low at power-up.
- **GPIO16** has no interrupt, PWM, I2C or 1-Wire.
- GPIO3 (`RX`) is left out, because the module's USB-serial chip drives it.

`C-ESP-H2` J1 (`pin_header_2x8`):

| Pin | Label | Pin | Label |
|-----|-------|-----|-------|
| 1 | 3V3 | 2 | 5V |
| 3 | GPIO0 | 4 | 5V |
| 5 | GPIO1 | 6 | GND |
| 7 | GPIO2 | 8 | GPIO24 (`TX`) |
| 9 | GPIO3 | 10 | GPIO23 (`RX`) |
| 11 | GPIO4 | 12 | GPIO5 |
| 13 | GPIO13 | 14 | GPIO14 |
| 15 | GPIO22 | 16 | GPIO25 |

- SPI, I2S, UART and a second I2C bus can use any of these pins. GPIO1–GPIO5 are also ADC inputs.
- **GPIO25** is a strapping pin (JTAG source).

These headers take 5 V from the chain's `+5V`, after the fuse, and 3.3 V from `+3V3`. What they feed counts inside the [power budget](power.md). All GPIO is 3.3 V only: 5 V on a GPIO pin can destroy the module.

## Design guidelines

When designing a new controller:

1. **I2C pull-ups** — 5.1 kΩ to `+3V3` on both `SDA` and `SCL` is the reference value (see [standard components](components.md)).
2. **PGM drive** — Must be able to hold `CPGM` low during chain reset and drive high to boot the first cog.
3. **Power budget** — Size the `+5V`/`GND` pass-through for the 2 A chain maximum (2 A net class), also on USB-powered controllers, and account for the controller's own draw within that budget.
4. **Breakouts** — Bring the host's free GPIO out on a [GPIO header](#gpio-header). Don't put the chain's `SDA`/`SCL` on it: I2C devices join the chain through [`G-I2C-01`](connector-and-bus.md#g-i2c-01--i2c-breakout).
5. **Firmware contract** — Publish the pin map and any host-specific setup instructions alongside the board design.

## Firmware and configuration

| Board | Host firmware | Configuration |
|-------|---------------|---------------|
| `C-ESP-12`, `C-ESP-12P` | ESPHome + `esphome-sprocklets` | YAML with `sprocklet:` controller and typed child components |
| `C-ESP-H2` | ESPHome + `esphome-sprocklets` | As `C-ESP-12`, plus `zigbee:` or `openthread:` |
| `C-RPI-01` | `sprocklet_pi` (Python, Linux `i2c-dev` and GPIO character device) | YAML file listing the cogs in plug order, or the Python API |

See the [I2C protocol](../protocol/i2c.md) for register layout and sprk device definitions consumed by host integrations.
