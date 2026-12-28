# Cog Firmware (ATtiny85)

All MCU chain boards are **cogs** (`G-` prefix) — small boards built around an ATtiny85 that run Sprocklet firmware and communicate as I2C slaves on the chain bus. Output and input functions are documented separately in [drivers](../hardware/drivers.md) and [sensors](../hardware/sensors.md). This document covers how cogs work, how their pins are shared between runtime and programming, and how firmware is built and flashed.

## Overview

| Property | Value |
|----------|-------|
| MCU | ATtiny85-20SU |
| Clock | 8 MHz internal oscillator |
| Framework | None: avr-libc and `SprockletCore` (in `firmware/common/libraries/`), built with PlatformIO |
| I2C library | `SprockletWire` (slave mode, in `firmware/common/libraries/`) |
| Runtime | `sprocklet` shared library |
| Device contract | `.sprk` → generated registers + JSON schema |
| Form factor | `{N}su_wtiny`: 2 su wide (25.4 mm), *N* su long (as long as the circuit needs). 1 su = 0.5 in / 12.7 mm |

Each cog exposes a register map defined in **sprk** (Sprocklet register map). The controller reads and writes those registers at runtime. Before a cog can join a chain, it must be flashed with firmware and then assigned an I2C address by the controller.

## Lifecycle

```
┌─────────────┐    ISP flash     ┌──────────────┐   address prog   ┌─────────────┐
│  Blank MCU  │ ───────────────► │  Firmware    │ ───────────────► │  On-chain   │
│  (or repro) │  (both connectors)│  @ 0x0A      │  (controller)    │  @ 0x10+    │
└─────────────┘                  └──────────────┘                  └─────────────┘
```

1. **Manufacturing / development** — flash firmware over ISP using both sides of the cog's 6-pin chain connectors (see [ISP programming](isp-programming.md)).
2. **Chain bootstrap** — controller drives `CPGM`, assigns permanent addresses starting at `0x10` (see protocol spec).
3. **Runtime** — cog responds to I2C reads/writes on its assigned address; `onLoop()` handles local logic (effects, sampling, debouncing).

## Pin multiplexing

The ATtiny85 has few pins. Sprocklets deliberately reuse the chain bus pins for both **I2C runtime** and **ISP programming**. The mapping is fixed across all cogs:

| ATtiny pin | ISP function | Runtime function | Chain connection |
|------------|--------------|------------------|------------------|
| PB5 (`~RESET`) | `RESET` | `CPGM` input | In plug pin 6 |
| PB0 | `MOSI` | `SDA` | In plug pin 3 |
| PB2 | `SCK` | `SCL` | In plug pin 4 |
| PB1 | `MISO` | `CPGM_OUT` output | **Out socket pin 6** |
| VCC | power | `+3V3` logic | In plug pin 5 |
| GND | ground | `GND` | In plug pin 2 |

The ATtiny85 runs from `+3V3` (In plug pin 5). The cog has no regulator, so an ISP programmer supplies target VCC on that pin: 3.3 V, or 5 V with the cog [disconnected from the chain](isp-programming.md#in-side-adapter-v-cog-p1).

### Why both connectors are needed for programming

ISP requires four data lines: `RESET`, `MOSI`, `MISO`, and `SCK`.

Three of them — `RESET`, `MOSI`, and `SCK` — are routed to the **In plug** (as `CPGM`, `SDA`, and `SCL`). But `MISO` lands on **PB1**, which is wired to `CPGM_OUT` on the **Out socket** (pin 6), not the In plug.

At runtime, `CPGM_OUT` daisy-chains address programming to the next cog. During firmware flashing, that same pin is the ISP `MISO` line. A programmer must contact **both sides** of the cog:

| Connector | Programmer mates | ISP signals |
|-----------|------------------|-------------|
| **In** (male plug) | Fixture socket | `RESET`, `MOSI`, `SCK`, `VCC` (`+3V3`), `GND` |
| **Out** (female socket) | Fixture plug | `MISO` |

No extra programming header is needed on the cog PCB — the chain connectors *are* the programming interface. That is the clever part: six bus pins at runtime, full ISP when you access both edges.

See [ISP programming](isp-programming.md) for fixture details and signal tables.

## Runtime behavior

### Boot and address programming

On power-up, `_Sprocklet::setup()` in the shared runtime:

1. Starts the [watchdog](#watchdog).
2. Clears the register file.
3. Drives `CPGM_OUT` (PB1) low.
4. Calls the board's `onBoot()`.
5. Starts `SprockletWire` at address `0x0A` — the **unaddressed** state. This comes last, because the controller is already polling that address.

The cog stays in address-programming mode until the controller writes a permanent address to register `0xff`. When that happens:

1. The cog adopts the new I2C address.
2. `CPGM_OUT` goes high, booting the next cog in the chain.
3. `onSetup()` and `onLoop()` begin running.

Until addressing completes, only register `0xff` is writable; other registers are ignored.

### Watchdog

The runtime enables the ATtiny's watchdog with a 1 s timeout and resets it on every `loop()`. Firmware that freezes can still answer I2C reads from its interrupt, so the controller wouldn't notice. The watchdog resets the cog instead, and the controller [addresses it again](../protocol/i2c.md#monitoring-and-recovery).

Board code **must not** block for 1 s or more in any callback. Use `sprocket_delay()` for a long wait: it keeps the watchdog and the I2C bus served.

### Register access

After addressing, the cog implements standard I2C slave behavior:

- First byte of a write sets the active register; subsequent bytes write with auto-increment.
- Reads return the current register byte and auto-increment.
- Register `0xff` read returns the cog's current address (used by the controller to confirm programming).

Standard header registers (from sprk):

| Register | Content |
|----------|---------|
| 0 | Device ID (`uint16`) |
| 2 | Device version (`uint16`) |
| 4 | Assigned I2C address (`uint8`) |
| 5+ | Device-specific registers |

### Local logic

Board firmware subclasses `Sprocklet<N>` and implements:

| Callback | When |
|----------|------|
| `onBoot()` | Once at power-on, before addressing |
| `onSetup()` | Once after permanent address is assigned |
| `onLoop()` | Every `loop()` tick while addressed |
| `onRegisterUpdate(reg)` | After a host write to `reg` |

Output cogs typically run effects and debounce switches in `onLoop()`. Input cogs sample physical signals and update readonly registers.

## Firmware build

Each cog has a PlatformIO project under `boards/cogs/{BOARD}/firmware/` in the `sprocklets` repo.

### Toolchain

| Tool | Purpose |
|------|---------|
| [PlatformIO](https://platformio.org/) | Build and upload (`attiny85` environment) |
| **sprkc** (in-repo) | Generate `registers.h`, `init.cpp`, JSON from `.sprk` |

### Build pipeline

```
boards/cogs/{BOARD}/firmware/{BOARD}.sprk
    │
    ├─► sprkc + registers.tmpl  →  registers.h
    ├─► sprkc + board_init.tmpl →  init.cpp
    ├─► sprkc + json.tmpl       →  bin/{BOARD}/{BOARD}.json
    │
    └─► pio run -e attiny85     →  bin/{BOARD}/firmware.hex (+ firmware.manifest)
```

Example codegen:

```bash
sprkc generate registers \
  -include firmware/lib/definitions \
  -t firmware/lib/templates/registers.tmpl \
  -o boards/cogs/G-LED-5V/firmware/lib/gled5v/registers.h \
  boards/cogs/G-LED-5V/firmware/G-LED-5V.sprk

# or all codegen for a board:
sprkc build boards/cogs/G-LED-5V/firmware
```

Templates live in `firmware/lib/templates/`.

### Fuse settings

Reference fuse values from `boards/cogs/G-LED-5V/firmware/platformio.ini`:

| Fuse | Value | Effect |
|------|-------|--------|
| `lfuse` | `0xD2` | 8 MHz internal oscillator, no clock divide, 4 ms start-up delay (keeps [address programming](../protocol/i2c.md#address-programming-bootstrap) fast) |
| `hfuse` | `0xDD` | SPI programming enabled, reset pin enabled, brown-out detection at 2.7 V. Never program `RSTDISBL` (bit 7): it disables the reset pin, and with it `CPGM` and ISP |
| `efuse` | `0xFF` | Default |

### Unit tests

Cog projects include a `desktop` PlatformIO environment using GoogleTest and `SprockletMocks`. Tests simulate I2C address programming and register access without hardware.

## sprk device definition

Each cog declares its identity and register map in a `.sprk` file. Example (`G-LED-5V`):

```sprk
<<sprocklet>>
entity DLED5V (device_id = 0xdead, device_version = 0x0001)
{
    ledState: boolean = 1 (friendly="led_state", ...);
    ledEffect: DLED5V_EFFECTS = DLED5V_EFFECT_STATIC (...);
    ...
}
```

Attributes get consecutive registers from 5 on. The `register = N` option pins one to register `N`; the registers it skips are reserved for later use. `readonly` and `command` tell hosts how to treat a register (see the [I2C protocol](../protocol/i2c.md#readonly-registers)).

Board `.sboard` files link the sprk source with a path relative to the `.sboard`: `firmware sprk "firmware/G-LED-5V.sprk"`.

Shared definitions live under `firmware/lib/definitions/` (`sprocklet.sprk`, `sprocklet_switch.sprk`).

Generated artifacts feed three consumers:

| Output | Consumer |
|--------|----------|
| `registers.h` + `init.cpp` | Cog firmware |
| JSON schema | Host integrations, documentation |
| SDK headers (`firmware/sdk/sprocklets/`, via `sprkc sdk`) | ESPHome / controller code |

## Related documents

- [ISP programming](isp-programming.md) — flashing firmware via both connectors
- [Connector and bus](../hardware/connector-and-bus.md) — chain pinout
- [Output cogs](../hardware/drivers.md) / [Input cogs](../hardware/sensors.md) — functional categories
- [I2C protocol](../protocol/i2c.md) — register map, address programming, read/write semantics
- [Controllers](../hardware/controllers.md) — controller bootstrap implementation
