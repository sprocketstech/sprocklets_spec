# Input cogs

Input cogs (`G-` boards whose primary function is measurement or sensing) read physical signals — temperature, humidity, voltage, button presses — and expose readings as I2C registers for the controller to poll.

Input cogs use the `G-` prefix. The `S-` prefix is reserved for **structure** boards (`S-RCN`, `S-LCN`, `S-SPC`, `S-TRM`).

Surface-mount builds and boards are in [their own specification](surface-mount.md).

## Role

An input cog:

- Runs firmware on an ATtiny85 as an I2C slave (`include cog_base`).
- Samples one or more physical inputs on a configurable interval or on demand.
- Publishes readings and status flags through a sprk-defined register map.
- Participates in daisy-chain address programming like any other cog.

Input cogs complement output cogs: a typical project chains a controller, one or more input cogs, and one or more output cogs.

## Requirements

| Requirement | Detail |
|-------------|--------|
| Form factor | `{N}su_wtiny`: 2 su wide (25.4 mm), *N* su long (as long as the circuit needs). 1 su = 0.5 in / 12.7 mm |
| MCU | ATtiny85-20SU, 8 MHz internal oscillator (from `cog_base`) |
| Connectors | Male plug (In), female socket (Out) per [connector spec](connector-and-bus.md) |
| I2C slave | Sprocklet register protocol via `SprockletWire` |
| CPGM pins | PB5 = `CPGM` in, PB1 = `CPGM_OUT` out |
| I2C pins | PB0 = `SDA`, PB2 = `SCL` |
| Power | `+3V3` logic from the chain (regulated on the power board; no regulator on the cog) |
| sprk definition | Required — defines device ID, registers, and enums |
| Firmware | PlatformIO project; codegen via **sprkc** |

Input cogs share the same firmware architecture and build pipeline as [output cogs](drivers.md). See [Cog firmware](../firmware/cogs.md) for ATtiny85 runtime details and [ISP programming](../firmware/isp-programming.md) for flashing.

## Input vs. output cog

| Aspect | Input cog (`G-`, sense) | Output cog (`G-`, actuate) |
|--------|-------------------------|----------------------------|
| Primary direction | Physical → register | Register → physical |
| Typical MCU work | ADC reads, timing, calibration | PWM, GPIO drive, effects |
| Host exposure | Sensor entities in HA | Light, switch, fan entities |
| External connections | Sensor element (thermistor, probe) | Load (LED, relay) |

A board that both reads an input and drives an output (e.g. a smart LED with a built-in button) is still a **single `G-` board** classified by its primary user-facing function. The switch registers on `G-LED-5V` are an example of a secondary input on an output cog.

## Reference designs

### `G-DHT-01` — temperature and humidity

In development: designed, but not built or bench-tested yet.

| Property | Value |
|----------|-------|
| Device ID | See [device ID registry](../protocol/device-ids.md) |
| Device version | `0x0001` |
| Function | Reads a DHT22 (AM2302) or DHT11 and reports temperature and humidity |
| Form | `4su_wtiny` |
| Board source | `boards/cogs/G-DHT-01/G-DHT-01.sboard` |
| Parts delta | `dht22`, `pin_header_1x3`, `5k1resistor` (data line pull-up), `100nfcapacitor` |

The sensor is either soldered into U2 or a 3-pin module connected to J3. Both use the same data line on PB3, so only one **may** be fitted.

| Signal | U2 pin | J3 pin | ATtiny85 |
|--------|--------|--------|----------|
| `+3V3` | 1 | 1 (`+`) | — |
| Data | 2 | 2 (`S`) | PB3, 5.1 kΩ pull-up (R1) |
| `GND` | 4 | 3 (`-`) | — |

U2 pin 3 has no function in the sensor and is not connected.

- **3.3 V only.** The module's pull-up goes to its supply, and the ATtiny85 is not 5 V tolerant. The board **must** be marked `3.3V ONLY` next to J3.
- **Module pin orders differ** between makers. Compare the module's labels with J3 and connect it with jumper wires; plug it in directly only if they match.
- PB4 is not used.

| Register | Name | Access | Meaning |
|----------|------|--------|---------|
| 5 | `sensorType` | read/write | 0 = DHT22 or AM2302 (default), 1 = DHT11. The cog can't detect the type |
| 6 | `interval` | read/write | Seconds between readings, 2–255, default 10. Lower values count as 2, the fastest the sensors allow |
| 7 | `status` | read-only | 0 = no reading yet, 1 = the values are valid, 2 = the sensor doesn't answer, 3 = bad data |
| 8 | `readCount` | read-only | Goes up with every good reading, wrapping from 255 to 0 |
| 9 | `temperature` | read-only | `int16`, 0.1 °C |
| 11 | `humidity` | read-only | `uint16`, 0.1 % relative humidity |

- The first reading comes about 1.2 s after the cog gets its address.
- **Errors:** a failed reading is repeated after 2 s. `status` shows an error after 3 failures in a row; the values then keep the last good reading, and the host **must not** report them as current.
- Data that fails the checksum or is outside the sensor's range counts as bad. A wrong `sensorType` normally ends there too.
- A new `sensorType` sets `status` to 0 and starts over. A new `interval` applies after the next reading.
- **Consistent values:** the cog raises `readCount` after it writes the values. To get both from the same reading, the host reads `readCount`, the values and `readCount` again, and repeats if it changed.
- **Clock stretching:** interrupts are off for up to 5.5 ms while the sensor sends its data, and a transfer that starts then waits. The host **must** allow for that.
- A DHT sensor returns the measurement it made at the previous reading, so a value is up to one `interval` old.

ESPHome integration: `sprocklet_dht` component.

### `G-DST-01` — remote temperature probes

In development: designed, but not built or bench-tested yet.

| Property | Value |
|----------|-------|
| Device ID | See [device ID registry](../protocol/device-ids.md) |
| Device version | `0x0001` |
| Function | Reads up to 8 DS18B20 temperature probes on one 1-Wire line. DS1822 and DS18S20 probes work too |
| Form | `3su_wtiny` |
| Board source | `boards/cogs/G-DST-01/G-DST-01.sboard` |
| Parts delta | `terminal_3`, `5k1resistor` (data line pull-up), `220resistor` (protects the pin from the cable), `100nfcapacitor` (between `+3V3` and `GND` near the terminals) |

All probes connect in parallel to J3:

| J3 pin | Signal | ATtiny85 |
|--------|--------|----------|
| 1 | `GND` | — |
| 2 | `+3V3` | — |
| 3 | `DATA`, 5.1 kΩ pull-up (R1) | PB3, through 220 Ω (R2) |

- **There is no sensor on the board.** A DS18B20 soldered to it would mostly measure the board, which the chain current and the ATtiny85 warm.
- **3.3 V only.** The ATtiny85 is not 5 V tolerant. The board **must** be marked `3.3V ONLY` next to J3.
- **Three wires per probe.** Parasite power (`DATA` and `GND` only) is not supported. Such a probe normally shows up as bad data.
- PB4 is not used.

| Register | Name | Access | Meaning |
|----------|------|--------|---------|
| 5 | `interval` | read/write | Seconds between readings, 2–255, default 10. Lower values count as 2 |
| 6 | `forget` | command | 1–8 forgets that probe, 255 forgets all of them. Reads 0 again when done; other values do nothing |
| 7 | `readCount` | read-only | Goes up with every good reading of any probe, wrapping from 255 to 0 |
| 8–15 | `status1`–`status8` | read-only | 0 = no probe, or no reading yet, 1 = the temperature is valid, 2 = the probe doesn't answer, 3 = bad data |
| 16–31 | `temperature1`–`temperature8` | read-only | `int16`, 0.01 °C, 2 registers each |
| 32–95 | `idHigh1`, `idLow1` – `idHigh8`, `idLow8` | read-only | The probe's 64-bit ID, 8 registers each, checksum first and family code last. 0 = no probe |

- **Probe numbers are permanent.** The cog looks for new probes before every reading. A new one gets the first free number, which the cog saves in its EEPROM: it keeps that number over restarts, and while it is unplugged. When all 8 are taken, further probes are ignored.
- **Order:** connect the probes one at a time, at least one `interval` apart, and they are numbered in that order. Probes connected together are numbered by their IDs.
- **Replacing a probe:** unplug the old one, write its number to `forget`, then connect the new one. To number all probes again, unplug them all, write 255, and connect them in order. A probe that is still connected when it is forgotten gets a number again before the next reading.
- **`forget` is a [command](../protocol/i2c.md#command-registers), not a setting.** A host **must not** write it when it restores the settings of a cog that was reset. As a safeguard the cog ignores it for the first 5 s after it gets its address.
- Flashing the cog clears the saved numbers, as the [reference fuses](../firmware/cogs.md#fuse-settings) don't protect the EEPROM.
- The first readings come about 1 s after the cog gets its address.
- **Errors:** after a failed reading the cog tries again 2 s later. A status shows an error after 3 failures in a row; the temperature then keeps the last good reading, and the host **must not** report it as current.
- **85 °C** is what a probe reports when it has lost power and not measured since. The cog counts exactly 85.00 °C as bad data unless the last good reading was within 5 °C of it.
- **Consistent values:** the cog raises `readCount` after it writes a value. The host reads `readCount`, the values and `readCount` again, and repeats if it changed.
- **Clock stretching:** interrupts are off for at most about 80 µs at a time, for one bit on the probe line. While a transfer with the cog is running, the cog doesn't start another bit, so a transfer is normally held up once at most, at its start. After about 1 ms it goes on regardless.
- Other 1-Wire devices on the line are ignored. That includes the DS1825, because the MAX31850 thermocouple converter has the same family code.

ESPHome integration: `sprocklet_dst` component.

### Other boards

[`G-GPIO-01`](drivers.md#g-gpio-01--two-general-purpose-io-pins) can read a switch or a 0–3.3 V analog signal on either of its pins.

## Design guidelines

When designing a new input cog:

1. **Start from `cog_base`** — same as output cogs: schematic on the `cog_base` circuit plus the delta only; the `.sboard` is derived.
2. **Define sprk first** — specify readable registers with appropriate types (`uint16` for ADC counts, `int16` for signed measurements, etc.). Mark computed or calibration registers `readonly` where appropriate.
3. **Sampling strategy** — prefer local sampling on the cog with a `loop()` interval. The controller polls registers; avoid requiring the controller to trigger every sample unless the sensor needs it.
4. **Calibration** — store calibration constants in registers or firmware constants. Document the unit of measure and conversion formula in the sprk field descriptions.
5. **Analog inputs** — the ATtiny85 has limited ADC channels. Plan pin usage around the fixed I2C and CPGM pin assignment (PB0, PB1, PB2, PB5); application pins are **PB3** and **PB4** only.
6. **External sensor connections** — use labeled pads or terminals. Document polarity, voltage limits, and any required external components (pull-ups, filter caps).
7. **Add `components/*.part` entries** for any sensor-specific passives not already in the library.

## External interfaces

Input cogs typically expose off-board connections for the sensing element:

| Interface | Example | Notes |
|-----------|---------|-------|
| PCB pads | Analog sensor element | Keep traces short for analog signals |
| Pin header | 3-pin sensor module on `G-DHT-01` | Level-shift if sensor is not 3.3 V |
| Screw terminals | Probe connections on `G-DST-01` | Use for field wiring |

Document voltage and current limits for external connections in board-specific notes.
