# Sprocklets spec — instructions for Claude

This repo is the **normative** specification for Sprocklets hardware and protocol. When it
disagrees with the implementation in `../sprocklets/`, **the spec wins**. See that repo's
`CLAUDE.md` for working rules and open items.

Settled decisions (don't reopen them without the user):
- Each board's tht KiCad schematic is the hardware source; `sboardc` derives the `.sboard` from it.
- Chain In = male `TSW-106-16`, chain Out = female `SSW-106-02`.
- Out uses the same pin order as In (1 `+5V`, 2 `GND`, 3 `SDA`, 4 `SCL`, 5 `+3V3`, 6 `CPGM_OUT`); mating is pin *n* ↔ pin *n*.
- `+3V3` is regulated only on power boards; controllers and cogs pass it through. Exception: USB-powered controllers
  (`C-ESP-12`, `C-ESP-H2`, and `C-RPI-01` from the Pi) take it from the host's regulator, have no PWR In, and limit the chain to 1 A.
- `C-RPI-01` joins Pi header pins 1–8 with a 2×4 IDC cable: GPIO2/3 = `SDA`/`SCL` (the Pi's 1.8 kΩ pull-ups serve), GPIO4 = `CPGM`.
- All power boards share one 8-pin Out pinout, identical to the controller PWR In; unused pins NC.
- UART pin names are from the controller's side: pin 4 `TX` = ESP8266 TXD (out), pin 5 `RX` = RXD (in).
- Every cog has `C1`, a 100 nF decoupling capacitor across ATtiny85 VCC/GND, provided by `cog_base`.
- Every cog has `R10`, 5.1 kΩ from `CPGM_OUT` to `GND`, provided by `cog_base`. It holds the next cog in reset while this one is in reset.
- `+3V3` is limited to 300 mA continuous (a thermal limit of the regulator) and counts inside the 2 A.
- `+3V3` reference regulators: LM1086CT-3.3 (tht) and AZ1117CH-3.3 (SMD), pin-compatible. `P-PGM-FT` (AP2115, bench
  adapter) needs no fuse and no TVS.
- The surface-mount build is `smt_0402`, for PCBWay: 0402 passives, everything else as small as practical. Samtec connectors
  and terminal blocks stay through-hole; pin headers are optional and through-hole (`hardware/surface-mount.md`).
- The surface-mount ESP controllers (`C-ESP-12F`, `C-ESP-H2P`) use bare modules and PWR In: no USB, regulator or fuse.
- Surface-mount boards and builds aren't published. Everything only about them goes in `hardware/surface-mount.md`, which the website leaves out;
  don't name those boards in other files. Exception: `protocol/device-ids.md` keeps their IDs, so nobody reuses one.
- All boards share one parts list with one part per value and build (`hardware/components.md`). I2C pull-ups are 5.1 kΩ.
- Boards must pass both OSH Park (2-layer) and PCBWay (2-layer, 1 oz) rules: one combined rule set, the
  stricter value of each (`hardware/mechanical.md#fabrication-rules`). Only exception: the USB-C connector on the `tht` build of `P-USB-CP`. Signals 0.2 mm, absolute minimum 0.1524 mm;
  vias 0.6/0.3 mm.
- The programming address is `0x0A` (not `0x77`, used by many sensors, nor `0x00`, the I2C general call);
  assigned addresses are `0x10`–`0x76`. The controller
  retries every 5 ms until the next cog answers, so no fixed wait. Hosts read one byte per read transaction.
- The controller checks the last cog every second, and addresses the chain again from the first cog that has reset
  (`protocol/i2c.md#monitoring-and-recovery`). Cogs have brown-out detection (2.7 V) and a 1 s watchdog.
- The address register is `0xff`. Register files are at most 255 bytes, `0x00`–`0xfe`.
- The whole chain is limited to 2 A on `+5V`. Every board's `+5V`/`GND` pass-through is sized for 2 A, and power
  boards *should* provide a resettable fuse.

## Rules for editing the spec

- **A spec edit is a design decision, not a doc fix.** Change normative content (pinouts, part
  numbers, pin mux, addresses, register layout, dimensions, fuses) only when the user asks, and
  say plainly what changes for existing boards and firmware.
- **Don't "correct" the spec to match the implementation** (or the other way round) on your own.
  When they disagree, report it and ask which one is right.
- **Keep it consistent.** The same fact appears in several files. Pinouts are in
  `connector-and-bus.md`, `firmware/cogs.md`, `firmware/isp-programming.md`, `hardware/power.md`;
  addresses and registers in `protocol/i2c.md` and `hardware/controllers.md` (device IDs only in `protocol/device-ids.md`); `cog_base` contents in
  `hardware/README.md`. Grep for every occurrence and update them together.
- Use normative words (**must**, **must not**, **should**) on purpose and keep the existing table style.
- Device IDs live **only** in `protocol/device-ids.md`. Allocate there first, never reuse an ID, and
  link to the registry from other files rather than repeating values.
- Paths cited in the spec refer to the `sprocklets` repo. Check that they exist there before adding one.

## Git

Don't commit unless asked.
