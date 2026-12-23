# Connector and Bus

All Sprocklet boards share a chainable interconnect on a [sprocklet-unit grid](mechanical.md). Interconnect uses **Samtec right-angle pin headers** in two sizes — **6-pin for the chain bus** and **8-pin for controller power** — so power boards cannot be misplugged into the cog chain.

## Connectors

Sprocklets use standard Samtec through-hole, right-angle, board-to-board headers. Gold (`-G-`) and tin (`-T-`) plating are both acceptable; only the plating differs.

### Chain bus (6-pin)

Used on cog In/Out, controller Chain Out, and structure boards.

| Side | Role on board | Samtec part | Positions |
|------|---------------|-------------|-----------|
| Male (pins) | In / upstream | `TSW-106-16-G-S-RA` | 6 |
| Female (socket) | Out / downstream | `SSW-106-02-G-S-RA` | 6 |

Tin-plated equivalents: `TSW-106-16-T-S-RA`, `SSW-106-02-T-S-RA`.

### Controller power (8-pin)

Used only between power boards (`P-`) and the controller **PWR In**. Physically larger than the chain connector — **will not mate with a 6-pin header**.

| Side | Role on board | Samtec part | Positions |
|------|---------------|-------------|-----------|
| Male (pins) | Power board Out | `TSW-108-16-G-S-RA` | 8 |
| Female (socket) | Controller PWR In | `SSW-108-02-G-S-RA` | 8 |

Tin-plated equivalents: `TSW-108-16-T-S-RA`, `SSW-108-02-T-S-RA`.

### Orientation

Cog boards place the **male plug on the In edge** and the **female socket on the Out edge**. When chaining boards, the female Out socket of the upstream board receives the male In plug of the downstream board.

The male and female headers use the **same pin numbering**, so power and bus signals align when connectors mate pin for pin. Only pin 6 differs: `CPGM` on In, `CPGM_OUT` on Out.

## Pinouts

Sprocklets use **two separate connectors** with **different pin counts and signal maps**:

| Connector | Pins | Where | Purpose |
|-----------|------|-------|---------|
| **Chain bus** | 6 | Cog In/Out, controller Chain Out | I2C, power, address programming |
| **Controller power** | 8 | Controller PWR In, power board Out | Power, UART, ADC, and ESP8266 boot/reset |

An 8-pin power plug cannot physically connect to a 6-pin chain socket, preventing accidental misconnection.

### Chain bus — In plug (male)

Used on cog In edges, structure boards, and the upstream-facing side of chain segments.

| Pin | Signal | Description |
|-----|--------|-------------|
| 1 | `+5V` | 5 V power rail |
| 2 | `GND` | Ground |
| 3 | `SDA` | I2C data |
| 4 | `SCL` | I2C clock |
| 5 | `+3V3` | 3.3 V power rail (cog logic supply) |
| 6 | `CPGM` | Chain program input |

### Chain bus — Out socket (female)

Used on cog Out edges, structure boards, and the **controller Chain Out** connector.

| Pin | Signal | Description |
|-----|--------|-------------|
| 1 | `+5V` | 5 V power rail |
| 2 | `GND` | Ground |
| 3 | `SDA` | I2C data |
| 4 | `SCL` | I2C clock |
| 5 | `+3V3` | 3.3 V power rail |
| 6 | `CPGM_OUT` | Chain program output to next cog |

When two boards mate, Out pin *n* meets In pin *n*: both Samtec right-angle parts sit on the top side, facing out of opposite edges, so their pad rows run the same way along the edge and each contact passes straight through. `CPGM_OUT` on the upstream Out socket (pin 6) therefore connects to `CPGM` on the downstream In plug (pin 6), and `+5V`, `GND`, `SDA`, `SCL` and `+3V3` meet the same pin numbers.

The Out pinout is the In pinout with pin 6 driven by the cog (`CPGM_OUT`) instead of received (`CPGM`). (Until 2026-11 the Out socket was numbered in reverse, Out pin *n* ↔ In pin 7−*n*, inherited from the legacy 9159 connectors. With the Samtec TSW/SSW pair that reversal can't happen physically, so boards drawn to it would put `CPGM_OUT` on the next cog's `+5V`.)

### Controller power — PWR In socket (female, 8-pin)

Used on `C-ESP-12P` and other controllers powered by a power board. [USB-powered controllers](controllers.md#usb-powered-controllers) don't have this socket. Accepts connection from `P-USB-CP` or `P-PGM-FT` only.

| Pin | Signal | Description |
|-----|--------|-------------|
| 1 | `+5V` | 5 V power input |
| 2 | `GND` | Ground |
| 3 | `+3V3` | 3.3 V rail |
| 4 | `TX` | ESP8266 UART `TXD` — data **out of** the controller (module → host) |
| 5 | `RX` | ESP8266 UART `RXD` — data **into** the controller (host → module) |
| 6 | `GPIO0` | ESP8266 boot strap (`BOOT`; hold low during reset to enter UART download mode) |
| 7 | `RST` | ESP8266 reset / `CH_PD` (active low; hold low to reset) |
| 8 | `ADC` | ESP8266 `A0` — analog input (0–1 V at pin; supply monitoring, sensors) |

UART signal names are from the **controller's** side. A power board carrying UART crosses over: the host's RX listens on pin 4 (`TX`) and the host's TX drives pin 5 (`RX`).

Pins 1–3 are power, pins 4–6 are UART and boot strap, and pins 7–8 are reset and analog.

Pin 6 (`GPIO0`) completes the standard ESP8266 serial programming set alongside `TX`, `RX`, and `RST`. When routed from an FTDI adapter (`P-PGM-FT`), tie `DTR` → `GPIO0` and `RTS` → `RST` with appropriate series resistors so esptool and PlatformIO can auto-enter flash mode without a button.

Power-only boards leave pins 4–8 unconnected unless a specific function (e.g. supply sense on `ADC`) is implemented.

### Power board — Out plug (male, 8-pin)

Power boards connect to the controller **PWR In** socket. **Every power board uses the same Out pinout**, and it matches the controller socket pin for pin (pin 1 to pin 1). A power board populates only the pins its function needs and leaves the rest NC. A pin **must not** carry any signal other than the one assigned below.

| Pin | Signal | Description |
|-----|--------|-------------|
| 1 | `+5V` | 5 V output |
| 2 | `GND` | Ground |
| 3 | `+3V3` | 3.3 V output, regulated on the power board |
| 4 | `TX` | Controller `TXD` → host RX (e.g. FTDI `RXD`) |
| 5 | `RX` | Host TX (e.g. FTDI `TXD`) → controller `RXD` |
| 6 | `GPIO0` | Boot strap (e.g. FTDI `DTR`) |
| 7 | `RST` | Reset (e.g. FTDI `RTS`) |
| 8 | `ADC` | Optional supply sense: divided `+5V` to the controller `ADC` (0–1 V at the ESP8266 pin) |

#### Pin usage by board

| Board | 1–3 power | 4–5 UART | 6–7 boot / reset | 8 `ADC` sense |
|-------|-----------|----------|------------------|---------------|
| `P-USB-CP` | Yes | NC | NC | Optional |
| `P-PGM-FT` | Yes | Yes (FTDI) | Yes (`DTR` → `GPIO0`, `RTS` → `RST`) | Optional |

### Controller PCB layout (`C-ESP-12`)

These rules apply to `C-ESP-12` and `C-ESP-12P`, except where a row names one of them.

| Placement rule | Detail |
|----------------|--------|
| Size | `C-ESP-12`: 5 su long × 2 su wide (63.5 × 25.4 mm). `C-ESP-12P`: 6 su × 2 su (76.2 × 25.4 mm). |
| PWR In | `C-ESP-12P`: left board edge, pins centred on the width. Female socket `SSW-108-02-G-S-RA`. |
| Chain Out | Right board edge, pins centred on the width. Female socket `SSW-106-02-G-S-RA`. |
| D1 mini | Along the chain, USB toward the left edge and antenna toward Chain Out. Its pin rows are 22.86 mm apart, 1.27 mm from each long edge, and the module overhangs each edge by 0.1 mm. Use the `WEMOS_D1_mini_2su` footprint: its smaller pads keep the 0.5 mm copper-to-edge rule. |
| Sockets | The module **must** stand on two 1×8 sockets (`socket_8`). They lift its USB plug clear of the screw heads (`C-ESP-12`) or PWR In (`C-ESP-12P`), and let it be replaced. |
| Parts under the module | None, PWR In included. Tracks **may** pass under it, except in the antenna area. The other parts sit around the GPIO header and beside Chain Out, past the module's antenna end. |
| Antenna | No copper under the middle 16 mm of the antenna area. Tracks to Chain Out and the GPIO header pass on both sides of it. |
| GPIO header | J5 between the antenna end of the module and Chain Out, clear of the module, pin labels on both sides. |
| Mounting holes | `C-ESP-12`: two, in the corners at the USB end ([position](mechanical.md#mounting-holes)). The module sits far enough from that edge to leave both screws reachable. `C-ESP-12P`: none. |
| Power path | `+5V` and `GND` from the source (F1 or PWR In) to Chain Out at the 2 A class, as tracks, not only through pours. `+5V` changes layer only at through-hole pins, never through a via. |

PWR In connections exist only on `C-ESP-12P`; on `C-ESP-12` pads 1, 2, 12 and 15 are not connected.

| Module pad | Signal | Routes to |
|------------|--------|-----------|
| 13 (`D2`, GPIO4) | `SDA` | Chain Out 3 |
| 14 (`D1`, GPIO5) | `SCL` | Chain Out 4 |
| 11 (`D4`, GPIO2) | `CPGM_OUT` | Chain Out 6 |
| 12 (`D3`, GPIO0) | `GPIO0` | PWR In 6 |
| 1 (`RST`) | `RST` | PWR In 7 |
| 2 (`A0`) | `ADC` | PWR In 8 |
| 16 (`TX`) | `TX` | PWR In 4, GPIO header 8 |
| 15 (`RX`) | module side of R4 | PWR In 5, through R4 |

## Bus signals

### Power rails

| Rail | Typical use |
|------|-------------|
| `+5V` | High-side loads (LEDs, WS2812 strips, relay coils) |
| `+3V3` | Controller and cog MCU logic (ATtiny85 VCC), I2C pull-up reference. 300 mA continuous maximum for the whole chain |
| `GND` | Common ground |

The whole chain is limited to **2 A** on `+5V`, or 1 A when a [USB-powered controller](controllers.md#usb-powered-controllers) supplies it (see [power budget](power.md#power-budget)). Every board passes the downstream current through, so `+5V` and `GND` pass-through traces on every board use the 2 A class below.

`+3V3` is regulated **only on the power board** (`P-*`). The controller and every cog pass it through unchanged on the bus; controllers and cogs **must not** carry their own `+3V3` regulator. Exception: a controller powered from its module's own USB connector takes `+3V3` from the module's regulator, and `C-RPI-01` takes it from the Raspberry Pi's ([USB-powered controllers](controllers.md#usb-powered-controllers)).

### I2C

| Property | Value |
|----------|-------|
| Speed | 100 kHz (standard mode) |
| Pull-ups | Provided by the controller board |
| Addressing | Assigned at boot by the controller (see [I2C protocol](../protocol/i2c.md)) |

Default controller pin assignment (ESP8266 / `C-ESP-12`, `C-ESP-12P`):

| Function | GPIO |
|----------|------|
| SDA | 4 |
| SCL | 5 |
| PGM | 2 |

### Chain programming (`CPGM` / `CPGM_OUT`)

Address programming uses a dedicated daisy-chain signal separate from I2C:

1. Controller asserts `CPGM` high → first cog boots and listens at I2C address `0x0A`.
2. Controller writes the cog's permanent address to register `0xff`.
3. Cog adopts the address and asserts `CPGM_OUT` high → next cog boots at `0x0A`. The controller retries until it answers.
4. Repeat until all cogs are addressed.

Every cog **must** pull its `CPGM_OUT` to `GND` with 5.1 kΩ (`R10`, part of `cog_base`). A cog in reset lets its pins float, and the next ATtiny85's internal reset pull-up (30–60 kΩ) would otherwise let that cog boot too early. With the resistor the line stays below about 0.5 V, under the reset threshold of 0.2 × VCC (0.66 V). It also means that pulling `CPGM` low at the controller resets the whole chain, not just the first cog. The resistor belongs on the Out side only: on `CPGM` it would load the controller's pin, and GPIO2 on an ESP8266 must be high at boot.

On ATtiny85 cogs, the standard pin mapping is:

| ATtiny pin | Bus signal | Direction |
|------------|------------|-----------|
| PB5 (`~RESET`) | `CPGM` | Input |
| PB1 | `CPGM_OUT` | Output |
| PB0 | `SDA` | I2C |
| PB2 | `SCL` | I2C |

## Structure boards

Structure boards have no MCU and use the **6-pin** chain connector only. Corners (`S-CRN`) and spacers (`S-SPC`) change the chain's geometry and pass all six bus signals straight through. Terminators (`S-TRM`) end the chain mechanically: they have only a Chain In plug, with `GND` connected and the other five pins left open.

## `G-I2C-01` — I2C breakout

A passive cog that brings the chain's I2C bus out for third-party devices. It passes all six signals through, has no MCU and no address, and may sit anywhere in the chain. The host configuration doesn't list it.

| Connector | Type | Pinout |
|-----------|------|--------|
| J3 | Male 2.54 mm pin header, 1×5 (`pin_header_1x5`) | 1 `+3V3` · 2 `+5V` · 3 `GND` · 4 `SDA` · 5 `SCL` |
| J4 | Qwiic / STEMMA QT socket (`qwiic`) | 1 `GND` · 2 `+3V3` · 3 `SDA` · 4 `SCL` |

- Devices **must** follow the rules for [other devices on the chain bus](../protocol/i2c.md#other-devices-on-the-chain-bus).
- `SDA` and `SCL` are 3.3 V. A device powered from `+5V` **must not** pull them up to 5 V.
- The board has no pull-ups: the controller's serve.
- It is 2 su long and has no mounting holes.

## PCB trace classes

Every board uses these net classes:

| Class | Nets | Trace width | Vias (diameter / drill) |
|-------|------|-------------|-------------------------|
| Default | Signals: I2C, CPGM, board-local nets | 0.2 mm | 0.6 / 0.3 mm |
| 1 A | `+3V3` | 0.51 mm | 0.6 / 0.3 mm |
| 2 A | `+5V`, `GND` | 1.34 mm | 0.6 / 0.3 mm |

Signal traces **should** be 0.2 mm. A signal trace **must not** be narrower than 0.1524 mm (6 mil, the OSH Park 2-layer minimum) anywhere, even where it necks down to reach a fine-pitch pad. All boards must also meet the [fabrication rules](mechanical.md#fabrication-rules).

The 2 A class is the **minimum** for `+5V`/`GND` on every board on the power path, including pass-through on cogs, the controller, and structure boards, because those traces carry the whole downstream chain. Wider traces or pours are encouraged. A board's own load never justifies narrower power traces.
