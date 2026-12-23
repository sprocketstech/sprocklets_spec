# Output cogs

Output cogs (`G-` boards whose primary function is actuation) drive loads — LEDs, relays, motors, and similar outputs. They receive commands over I2C from the controller and execute timing and effects locally.

Legacy name: **driver** (`D-` prefix). New boards use `G-` only (e.g. `G-LED-5V` replaces `D-LED-5V`).

## Role

An output cog:

- Runs firmware on an ATtiny85 as an I2C slave (`include cog_base`).
- Exposes a register map defined in sprk (device ID, version, and control registers).
- Executes output logic locally (PWM, effects, timing) so the controller only sends high-level commands.
- Participates in daisy-chain address programming like any other cog.

## Requirements

| Requirement | Detail |
|-------------|--------|
| Form factor | `{N}su_wtiny`: 2 su wide (25.4 mm), *N* su long (as long as the circuit needs). 1 su = 0.5 in / 12.7 mm |
| MCU | ATtiny85-20SU, 8 MHz internal oscillator (from `cog_base`) |
| Connectors | Male plug (In), female socket (Out) per [connector spec](connector-and-bus.md) |
| I2C slave | Sprocklet register protocol via `SprockletWire` |
| CPGM pins | PB5 = `CPGM` in, PB1 = `CPGM_OUT` out |
| I2C pins | PB0 = `SDA`, PB2 = `SCL` |
| Power | `+3V3` logic from the chain (regulated on the power board; no regulator on the cog); load switching from `+5V` as needed |
| sprk definition | Required — defines device ID, registers, and enums |
| Firmware | PlatformIO project; codegen via **sprkc** |

## Firmware architecture

Each cog follows the same build pipeline:

```
{BOARD}.sprk  →  sprkc  →  registers.h + init.cpp
                             →  PlatformIO (attiny85)  →  {BOARD}.hex
                             →  JSON device schema
```

The shared `sprocklet` runtime library handles I2C slave behavior, address programming, and register auto-increment. Board-specific logic implements `onSetup()`, `onLoop()`, and `onRegisterUpdate()` callbacks.

Unit tests run on the `desktop` PlatformIO environment using `SprockletMocks` and GoogleTest.

See [Cog firmware](../firmware/cogs.md) for the shared runtime, pin multiplexing, and sprk build pipeline. See [ISP programming](../firmware/isp-programming.md) for flashing firmware via both chain connectors.

## Reference designs

### `G-LED-5V` — Single 5 V LED cog

| Property | Value |
|----------|-------|
| Device ID | See [device ID registry](../protocol/device-ids.md) |
| Device version | `0x0001` |
| Load | One 5 V LED with PWM brightness control |
| Effects | Static, slow blink, fast blink, breathe, candle, sparkle |
| Optional input | Momentary or toggle switch with configurable actions |
| Board source | `boards/cogs/G-LED-5V/G-LED-5V.sboard` |
| Parts delta | `2222a`, `1kresistor`, `220resistor`, `terminal_4` (the LED is off-board) |

Registers include `ledState`, `ledEffect`, `ledBrightness`, and switch-related fields. The switch can trigger local actions (toggle LED) or expose press events to the controller.

ESPHome integration: `sprocklet_led5v` component (legacy name; maps to `G-LED-5V`).

### `G-LED-WS` — addressable LED strip cog

| Property | Value |
|----------|-------|
| Device ID | See [device ID registry](../protocol/device-ids.md) |
| Device version | `0x0001` |
| Load | One-wire 800 kHz addressable strip (WS2812 family): up to **70 LEDs with 3 channels (RGB)** or **50 with 4 channels (RGBW)** |
| Control | Global channel values and brightness; per-LED channel buffer |
| Power limit | Firmware current limiter, `powerLimit` register (default 1500 mA, capped at 1800 mA; can be turned off for a strip with its own supply) |

The ATtiny85 bit-bangs the data line; the board buffers it to 5 V.

#### Registers

| Register | Name | Meaning |
|----------|------|---------|
| 5–14 | switch registers | As on `G-LED-5V` |
| 15 | `numLeds` | LEDs in the strip. Values above the limit for the type are treated as the limit |
| 16 | `ledType` | 0 = 3 channels per LED (default), 1 = 4 channels per LED |
| 17 | `ledState` | 1 = on, 0 = all dark |
| 18 | `globalBrightness` | Scales the global channel values |
| 19–22 | `globalChannel1`–`4` | Values copied to every LED. Channel 4 is ignored with 3 channels |
| 23 | `powerLimit` | `uint16`, see [power limiting](#power-limiting) |
| 25 | `powerEstimate` | `uint16`, read-only |
| 27–39 | *(reserved)* | For later settings. Hosts **must not** write them |
| 40–249 | `pixelStart` | Per-LED buffer, 3 or 4 bytes per LED |

- **Colour order is the host's job.** The cog sends channel bytes in register order and doesn't know their colours. The host **must** put them in the order the strip expects, in both the global channels and the per-LED buffer: for example G, R, B for WS2812B, or W, R, G, B for WS2814A.
- **Set `ledType` before any colour.** Changing it doesn't convert the per-LED buffer.
- Settings are lost at power-off, so the host writes them after every address assignment. Until then the strip is dark.
- LEDs removed by lowering `numLeds` are turned off.
- **A frame is sent after 5 ms without register writes**, so a burst of writes shows as one update. A host that writes continuously **must** leave a gap of more than 5 ms between frames, or the strip doesn't update.

#### Supported strips

| Strip | Wiring |
|-------|--------|
| 5 V: WS2812B, SK6812 (RGB and RGBW), WS2811 in fast mode, and others with the same signal | `VCC`, `DATA` and `GND` from the cog's terminal block |
| 12 V or 24 V: WS2815, WS2814, WS2811 | Own power supply. Connect only `DATA` and `GND` to the cog, **never** `VCC` |

Strips with a clock wire (APA102, SK9822, WS2801) are not supported.

The signal at 8 MHz is 250 ns high / 1125 ns low for a 0 and 750 ns high / 625 ns low for a 1, with more than 280 µs between frames. The high times, the low time after a 1 and the frame gap suit the WS2812B-V5, SK6812RGBW, WS2811 (fast mode), WS2814 and WS2815B datasheets. The low time after a 0 is longer than some of them list.

**More LEDs:** 70 and 50 are fixed limits for this cog. For more, add another `G-LED-WS` to the chain, or use a 12 V or 24 V strip that drives several LEDs per pixel.

#### Power limiting

A full strip powered from the cog draws far more than the [2 A chain budget](power.md#power-budget), so the cog **must** limit its own current. Before each frame is sent, the firmware estimates the strip current and, if it exceeds `powerLimit`, scales every channel of every LED by the same factor so the estimate fits. Hues are kept; only brightness drops.

| Register | Type | Access | Meaning |
|----------|------|--------|---------|
| `powerLimit` | `uint16` | read/write | Strip current budget in mA. Default 1500. Values above 1800 are treated as 1800 (2 A minus ~200 mA for the controller and cog logic), except 65535, which turns limiting off |
| `powerEstimate` | `uint16` | read-only | Estimated strip current in mA for the frame being displayed, after limiting |

- **Current model:** about 20 mA per colour channel at value 255 (linear in the value), plus about 1 mA per LED when dark. Full white is therefore ~61 mA per RGB LED, and an RGBW LED with all four channels on is ~81 mA. These are WS2812B datasheet typicals, so the estimate is conservative for most strips.
- **The host sets the budget.** When other cogs share the chain, the host **should** lower `powerLimit` so the controller, every cog and every load together stay within 2 A.
- **65535 (no limit)** is only for strips with their own power supply. The host **must not** use it for a strip powered from the cog.
- **Per-LED buffer is scaled in place.** When a frame is limited, the per-LED registers hold the scaled values, so reading them back returns what is displayed. Raising `powerLimit` doesn't restore the original values; the host rewrites the pixels. Global channel writes are recomputed from the global registers each time.
- **Rule of thumb at the default 1500 mA:** about 24 RGB LEDs at full white, or all 70 at about 1/3 white brightness. 50 RGBW LEDs using only the white channel (~1050 mA) fit at full brightness.

ESPHome integration: `sprocklet_ledws` component.

### `G-GPIO-01` — two general-purpose I/O pins

In development: designed, but not built or bench-tested yet.

| Property | Value |
|----------|-------|
| Device ID | See [device ID registry](../protocol/device-ids.md) |
| Device version | `0x0001` |
| Function | Two 3.3 V pins, each set by the host to digital input, digital output or analog input. `IO1` can also be a PWM output |
| Form | `3su_wtiny` |
| Board source | `boards/cogs/G-GPIO-01/G-GPIO-01.sboard` |
| Parts delta | `terminal_4`, two `220resistor` |

| J3 pin | Signal | ATtiny85 |
|--------|--------|----------|
| 1 | `GND` | — |
| 2 | `+3V3` | — |
| 3 | `IO1` | PB4 (ADC2, OC1B) through R1, 220 Ω |
| 4 | `IO2` | PB3 (ADC3) through R2, 220 Ω |

- **3.3 V only.** The pins are not 5 V tolerant. The board **must** be marked `3.3V MAX` next to J3, and `+5V` **must not** be on the terminal block: a slipped wire could put it on `+3V3`, and so on the logic supply of every board in the chain.
- R1 and R2 limit the current of a shorted output to 15 mA.
- The pins drive small LEDs and logic inputs, such as the gate input of a MOSFET module. Relays, motors and LED strips need their own driver and supply.
- Whatever is powered from J3 counts against the 300 mA `+3V3` limit of the chain.
- **The pins float** from power-up or reset until the host sets a mode. A load that must stay off needs its own pull-down.
- **Only `IO1` has PWM**, at 3.9 kHz with 256 levels. The timer's only other output on an application pin is the inverse of `IO1`. The frequency doesn't suit hobby servos.

#### Registers

| Register | Name | Access | Meaning |
|----------|------|--------|---------|
| 5, 6 | `io1Output`, `io2Output` | read/write | 0 = low, anything else = high. In PWM mode the duty cycle: 0 = off, 255 = fully on |
| 7, 8 | `io1Mode`, `io2Mode` | read/write | 0 = off (default), 1 = input, 2 = input with pull-up, 3 = output, 4 = analog input, 5 = PWM (`IO1` only). Any other value is treated as off |
| 9, 10 | `io1State`, `io2State` | read-only | Level in the digital input modes, debounced for 20 ms: 1 = high. A switch to `GND` with the pull-up reads 0 when closed |
| 11, 12 | `io1Count`, `io2Count` | read-only | Number of changes of the state register, wrapping from 255 to 0. One press and release adds 2 |
| 13, 15 | `io1Analog`, `io2Analog` | read-only | `uint16`, 0–1023 relative to `+3V3`, averaged over 50 ms |

- **Set the output before the mode**, or both in one write, so the pin starts at the right level.
- Setting a different mode clears the state, count and analog registers of that pin. State is valid 20 ms after that, analog after at most 50 ms.
- **Reading an analog value:** the two bytes are read in separate transactions, so the value can change in between. The cog changes it only every 50 ms. The host **must** read the high byte, the low byte and the high byte again, and repeat if the two high bytes differ. The three reads **must** fit in 50 ms.
- Settings are lost at reset, so the host writes them after every address assignment.

ESPHome integration: `sprocklet_gpio` component. It polls twice a second and uses the count to report a press that came and went in between.

## Design guidelines

When designing a new output cog:

1. **Start from `cog_base`** — draw the schematic in KiCad on the standard `cog_base` circuit (chain In/Out + ATtiny85) and add only the delta circuit. `sboardc build` derives `boards/cogs/G-<NAME>/G-<NAME>.sboard` (`include cog_base` + delta) from it.
2. **Define sprk first** — the register map is the contract between firmware and host integrations. Include `friendly` names and descriptions for ESPHome entity mapping.
3. **Keep timing local** — effects, debouncing, and PWM should run on the cog. The controller sends target state; the cog handles animation.
4. **Power traces** — use the 2 A net class as the minimum for `+5V`/`GND` load *and* pass-through paths. The load counts against the 2 A chain budget, so document its worst-case current.
5. **Switch inputs** — use the shared `sprocklet_switch.sprk` types (`NONE`, `MOMENTARY`, `TOGGLE`) for consistent behavior across boards.
6. **Device ID** — allocate a unique 16-bit device ID in the [device ID registry](../protocol/device-ids.md) first, then declare it in sprk. IDs are never reused.
7. **Reuse `components/*.part`** — add a new `.part` only when no existing entry covers the BOM line.

## Load interfaces

Output cogs may expose off-board connections for their loads:

| Interface | Example | Notes |
|-----------|---------|-------|
| PCB pads / screw terminals | LED output pads on `G-LED-5V` | Size for expected wire gauge |
| Pin header | WS2812 data on `G-LED-WS` | Label polarity and signal |
| TE Connectivity 1776275 (3.5 mm) | Higher-current designs | Use library footprints `1776275-{2,3,4,5}` when ported |

Document the external connection pinout in the board-specific design notes.
