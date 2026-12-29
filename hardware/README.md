# Sprocklets Board Specification

Sprocklets are small PCBs that connect in a daisy chain using a shared mechanical and electrical standard. Each board has a defined role in the chain. Together they form a modular hardware platform for home automation projects.

## Board categories

Every Sprocklet board belongs to exactly one category. The category determines the board's role on the bus and the requirements it must meet.

| Prefix | Category | Role |
|--------|----------|------|
| `G-` | Cog | Chain MCU board (ATtiny85); outputs, inputs, or combined — one primary function per board. Exception: `G-I2C-01`, a passive I2C breakout with no MCU |
| `S-` | Structure | Mechanical interconnect only; 6-pin bus passthrough or a chain end (`S-TRM`), **no MCU** |
| `C-` | Controller | I2C bus master; runs host firmware (ESPHome, etc.) and programs cog addresses. |
| `P-` | Power | Power injection or programming adapter; no I2C cog logic |

Cogs use **`G-` only**, whether they drive a load or read a sensor.

Structure boards (`S-RCN`, `S-LCN`, `S-SPC`, `S-TRM`) use the `S-` prefix for **passthrough only** — not for sensors.

## Part numbering

Board part numbers follow:

```
{Category}-{Name}-{Number}
```

| Field | Description | Example |
|-------|-------------|---------|
| Category | Single-letter prefix from the table above | `G` |
| Name | Short functional identifier, typically 2–4 tokens | `LED-5V` |
| Number | Two-digit number that tells apart boards of the same name (`S-RCN-01` and `S-RCN-02` are different boards); often omitted | `01` |

The PCB revision is not part of the name: it is the `v<N>` on the bottom silkscreen (see [board marking](mechanical.md#pcb-requirements)).

Examples: `C-ESP-12`, `C-ESP-H2`, `G-LED-5V`, `G-LED-WS`, `G-GPIO-01`, `G-DHT-01`, `G-DST-01`, `G-RLY-01`, `P-USB-CP`, `S-RCN-01`.

## Shared requirements (all board types)

Every Sprocklet board **must**:

1. Use [Samtec right-angle pin headers](connector-and-bus.md) — **6-pin** for chain interconnect, **8-pin** for controller power.
2. Route signals per the correct pinout for the connector's role — **chain bus** (cog In/Out) and **controller power** (PWR In) use different pin counts and assignments.
3. Label the upstream connector **In** (male plug) and downstream connector **Out** (female socket) per the standard cog orientation.
4. Include Sprockets Technology branding per the KiCad library (`sprocklets_logo_small` on cog boards).
5. Carry its name and PCB version on the bottom silkscreen, as `<NAME> v<N>` (see [board marking](mechanical.md#pcb-requirements)).
6. Follow PCB manufacturing conventions (1.6 mm thickness, BOM properties, panelization) defined in the main `sprocklets` repository.
7. Carry the full [2 A chain power budget](power.md#power-budget) on its `+5V` and `GND` pass-through traces (2 A net class), whatever the board's own load.

Cogs (`G-`), controllers (`C-`), and any other I2C participant **must additionally**:

1. Implement the Sprocklet I2C register protocol.
2. Support daisy-chain address programming via `CPGM` / `CPGM_OUT`.
3. Publish a sprk device definition when the board exposes controllable registers.

## Form factors

Physical dimensions use **sprocklet units** (su). One su is **0.5 in (12.7 mm)**. Straight boards are 2 su (25.4 mm) wide, corner boards 4 su (50.8 mm), and any board is a whole number of su long. See [mechanical standard](mechanical.md) for the full grid system.

### Cog form factor (`{N}su_wtiny`)

| Property | Value |
|----------|-------|
| Size | Width **must** be 2 su (25.4 mm). Length **may** be any whole number of su from 2 up, as long as the circuit needs: `2su_wtiny` is 25.4 mm long, `3su_wtiny` 38.1 mm |
| Thickness | 1.6 mm |
| MCU | ATtiny85-20SU (8 MHz, I2C slave) |
| Connectors | Male plug (In) on one short edge, female socket (Out) on the opposite |
| Source | KiCad schematic built on the `cog_base` circuit; **sboardc** derives the `.sboard` (`include cog_base` + delta) from it |

Controllers and power boards may use larger or alternate layouts when their function requires it (e.g. ESP8266 module footprint, USB-C connector), but must still present compliant Samtec connectors (8-pin PWR In on controllers powered by a power board, 6-pin Chain Out) and should use integer multiples of the [sprocklet unit](mechanical.md) where practical.

## Chain topology

A working Sprocklet assembly has:

```
[Power source] → [Controller] → [Cog] → [Cog] → … → [Structure or open end]
```

- Exactly **one** controller per chain (I2C master).
- **Zero or more** cogs in any order (output, input, or mixed by function).
- Optional **power** board upstream of the controller to inject bus power.
- The controller is always the **first** board after power — it drives `CPGM` and assigns I2C addresses in plug order.

See [connector and bus](connector-and-bus.md) for signal details and [controllers](controllers.md) for the address-programming flow.

## Component and footprint library

Hardware source lives in the **`sprocklets`** implementation repo:

| Location | Contents |
|----------|----------|
| `components/*.part` | Named passives and loads (resistors, LEDs, …) with smt/tht variants |
| `lib/cog_base.sboard` | Fragment describing the standard cog circuit (chain In/Out + ATtiny85); used by **sboardc** to validate cogs |
| `components/footprints/sprocklets.pretty/` | Custom KiCad footprints (Samtec chain and power connectors, logo) |
| `components/footprints/sprocklets.3dshapes/` | Manufacturer STEP models for custom footprints |
| `components/symbols/sprocklets.kicad_sym` | Samtec connector schematic symbols |

**Source of truth:** each board's tht KiCad schematic (`boards/<category>/<BOARD>/<BOARD>.kicad_sch`) is hand-authored. `sboardc build` derives the board's `.sboard` from that schematic, patches BOM fields from `components/*.part`, and generates the SMT variant schematics. PCB layout (`.kicad_pcb`) is hand-edited in KiCad.

### Provided by `cog_base` (every standard cog)

| Part | Footprint / source | Custom 3D |
|------|-------------------|-----------|
| ATtiny85-20SU | KiCad `Package_SO:SOIC-8_5.3x5.3mm_P1.27mm` | KiCad stock |
| C1 100 nF decoupling (`100nfcapacitor`) | KiCad `Capacitor_SMD:C_0805_2012Metric`; tht `Capacitor_THT:C_Rect_L4.0mm_W2.5mm_P2.50mm` | KiCad stock |
| R10 5.1 kΩ `CPGM_OUT` pull-down (`5k1resistor`) | KiCad `Resistor_SMD:R_0805_2012Metric`; tht `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal`, or the `P2.54mm_Vertical` version where space is tight | KiCad stock |
| Chain In | `sprocklets:SAMTEC_TSW-106-16-G-S-RA` | Repo STEP |
| Chain Out | `sprocklets:SAMTEC_SSW-106-02-G-S-RA` | Repo STEP |

Cogs carry **no voltage regulator**: `+3V3` arrives on the chain from the power board, or from a [USB-powered controller](controllers.md#usb-powered-controllers) (see [power](power.md)).

C1 **must** connect `+3V3` to `GND` and be placed as close as practical to the ATtiny85 VCC (pin 8) and GND (pin 4) pins, with short, direct traces. It supplies the MCU's switching current locally, because `+3V3` reaches each cog through every upstream connector. The designator `C1` is reserved by `cog_base`, so board deltas number their capacitors from `C2`.

R10 **must** connect `CPGM_OUT` to `GND`. It keeps the next cog in reset while this one is in reset itself ([why](connector-and-bus.md#chain-programming-cpgm--cpgm_out)). The designator `R10` is reserved by `cog_base`; board deltas use `R1`–`R9` and from `R11` on.

### Board delta (`G-LED-5V` reference)

| `.part` | Use |
|---------|-----|
| `2222a` | LED switch on `+5V` |
| `1kresistor` | Transistor base |
| `220resistor` | LED current limit |
| `terminal_3` | Probe connections on `G-DST-01` |
| `terminal_4` | LED and switch connections, relay board connections on `G-RLY-01` |

### Not yet in the new repo (needed for full chain)

| Asset | For |
|-------|-----|
| `TSW-108-16-G-S-RA` / `SSW-108-02-G-S-RA` STEP models (footprints exist) | `P-*` power Out, `C-*` PWR In |
| 3D model for the ESP32-H2-Zero module (footprint exists) | `C-ESP-H2` |
| Additional `components/*.part` entries | Per new `G-*` board (relays, sensors, etc.) |

Generic passives (0805/THT R, C) use KiCad stock footprints — no repo copy required. Part choices for every build are in [standard components](components.md).

## Category specifications

| Category | Specification |
|----------|---------------|
| Controllers | [controllers.md](controllers.md) |
| Output cogs | [drivers.md](drivers.md) |
| Input cogs | [sensors.md](sensors.md) |
| Power | [power.md](power.md) |
| Standard components (all boards) | [components.md](components.md) |
