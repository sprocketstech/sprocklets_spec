# ISP Programming

Cog firmware is flashed to the ATtiny85 over **in-system programming (ISP)** using the same Samtec 6-pin chain connectors that carry the bus at runtime. No separate ICSP header is required — but the programmer must contact **both** the In plug and the Out socket on the cog.

## The dual-connector trick

A standard 6-pin ISP header provides `RESET`, `MOSI`, `MISO`, `SCK`, `+5V`, and `GND`. The Sprocklet chain bus only has six pins total, and those pins already serve double duty as I2C and `CPGM` signals at runtime.

The pin assignment solves this by splitting ISP across both connectors:

```mermaid
flowchart LR
    subgraph programmer [ISP Programmer]
        ISP[USBasp / 6-pin header]
    end

    subgraph cog [Cog board]
        IN[In plug]
        MCU[ATtiny85]
        OUT[Out socket]
    end

    ISP -->|"RESET, MOSI, SCK, VCC, GND"| IN
    ISP -->|MISO| OUT
    IN --> MCU
    OUT --> MCU
```

| ISP signal | ATtiny pin | Cog chain signal | Connector side |
|------------|------------|------------------|----------------|
| `RESET` | PB5 | `CPGM` | In plug, pin 6 |
| `MOSI` | PB0 | `SDA` | In plug, pin 3 |
| `SCK` | PB2 | `SCL` | In plug, pin 4 |
| `MISO` | PB1 | `CPGM_OUT` | **Out socket, pin 6** |
| `VCC` (3.3 V or 5 V) | VCC | `+3V3` | In plug, pin 5 |
| `GND` | GND | `GND` | In plug, pin 2 |

`MISO` is the reason both sides are needed. At runtime PB1 drives `CPGM_OUT` to wake the next cog in the chain. That signal only appears on the Out socket — there is no path to `MISO` through the In plug alone.

## Programmer fixture

Two adapters make up the two-sided approach. Their KiCad projects are in `boards/dev/` of the `sprocklets` repo, and the tables below define them:

### In-side adapter (`V-COG-P1`)

A 6-pin Samtec **socket** (`SSW-106-02-G-S-RA`) mates with the cog's **In plug**. A 2×3 ISP header connects to a USBasp (or compatible programmer):

| Fixture socket pin | ISP signal | Cog In plug pin |
|----------------|------------|-------------------|
| 1 | NC | 1 (`+5V`) |
| 2 | `GND` | 2 (`GND`) |
| 3 | `MOSI` | 3 (`SDA`) |
| 4 | `SCK` | 4 (`SCL`) |
| 5 | `VCC` | 5 (`+3V3`) |
| 6 | `RESET` | 6 (`CPGM`) |

Fixture socket pin *n* mates with cog In plug pin *n*, like any Out socket. The cog has no regulator: the ATtiny85 is powered from `+3V3`, so the programmer **must** supply target VCC on fixture pin 5. Either 3.3 V or 5 V works.

With a 5 V programmer, the cog's `+3V3` rail and its `SDA`, `SCL` and `CPGM` lines are at 5 V, and `+3V3` and the I2C lines are also on its Out socket. The cog **must** therefore be disconnected from the chain, and any 3.3 V device wired to it (`G-GPIO-01` and `G-DST-01` terminals, `G-DHT-01` module header) **must** be removed first.

The 2×3 header pinout on `V-COG-P1`:

| Header pin | Signal |
|------------|--------|
| 1 | `MISO` (routed to Out-side tap) |
| 2 | `VCC` (3.3 V or 5 V) |
| 3 | `SCK` |
| 4 | `MOSI` |
| 5 | `RESET` |
| 6 | `GND` |

### Out-side adapter (`V-COG-P2`)

A 6-pin Samtec **plug** (`TSW-106-16-G-S-RA`) mates with the cog's **Out socket** to tap `MISO`:

| Cog Out socket pin | Chain signal | Fixture plug pin |
|------------------|--------------|-------------------|
| 6 | `CPGM_OUT` / `MISO` | 6 |

`V-COG-P2` routes socket pin 6 to a single-pin header that joins the `MISO` line from the In-side adapter.

### Combined programming session

To flash a cog:

1. Disconnect the cog from the chain, and from any 3.3 V device wired to it.
2. Connect the **In-side adapter** socket to the cog's In plug.
3. Connect the **Out-side adapter** plug to the cog's Out socket.
4. Join the `MISO` lines from both adapters (or use a unified fixture that includes both connectors).
5. Connect the ISP header to a USBasp.
6. Run `scripts/flash-firmware <BOARD>` (or `scripts/flash-firmware.ps1`) from the `sprocklets` repo root.

A production fixture would integrate both adapters into a single jig that sandwiches the cog — plug on one face, socket on the other — with one ISP header out.

## PlatformIO upload

Firmware projects use PlatformIO's `attiny85` environment with AVR ISP upload:

```ini
[env:attiny85]
platform = atmelavr
board = attiny85
board_fuses.lfuse = 0xD2
board_fuses.hfuse = 0xDD
board_fuses.efuse = 0xFF
board_build.f_cpu = 8000000L
```

Repository scripts (run from the `sprocklets` repo root; PowerShell versions end in `.ps1`) wrap sprkc, PlatformIO, and avrdude:

| Script | Action |
|--------|--------|
| `scripts/build-firmware <BOARD>` | sprkc codegen + PlatformIO build → `bin/<BOARD>/firmware.hex` + `firmware.manifest` |
| `scripts/flash-firmware <BOARD>` | Program fuses from the manifest, then flash `firmware.hex` (`--skip-fuses` to flash only) |

Set `AVRDUDE_PORT` or `UPLOAD_PORT` for your USBasp device.

## Not the same as controller programming

`P-PGM-FT` is an FTDI adapter for flashing the **ESP8266 controller** via the controller's PWR In socket. It does not program ATtiny85 cogs.

| Board | Programs | Connector | Protocol |
|-------|----------|-----------|----------|
| `P-PGM-FT` | `C-ESP-12P` (ESP8266) | Controller PWR In | UART |
| Cog ISP fixture | Cogs (`G-*`, ATtiny85) | Cog In + Out | ISP |

See [power boards](../hardware/power.md) for controller programming details.

## Design constraints for new cogs

When designing a new cog:

1. **Do not reroute PB1** — it must drive `CPGM_OUT` on Out socket pin 6 for both ISP `MISO` and chain bootstrap.
2. **Keep PB0/PB2 on the In plug** as `SDA`/`SCL` — they are `MOSI`/`SCK` during flashing.
3. **Keep PB5 on In plug pin 6** as `CPGM` — it is `RESET` during flashing.
4. **Avoid external loads on ISP pins** that would interfere with programming (heavy pull-ups, strong drivers on `SDA`/`SCL`/`CPGM` during flash).
5. **Test with the dual-connector fixture** before relying on in-circuit programming through a populated chain.
