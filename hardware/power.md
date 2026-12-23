# Power

Power boards (`P-` boards) manage electrical power for the Sprocklet chain. They inject power from an external source or provide programming access to the controller. Power boards do not participate in I2C communication and have no sprk device definition.

## Role

A power board:

- Connects an external power or programming source to a **controller PWR In** socket via an **8-pin** Samtec header.
- Delivers `+5V`, `+3V3`, and `GND` on the controller power input pinout.
- May additionally route UART lines for ESP8266 programming (`P-PGM-FT`).

Power boards connect to the controller only — they do **not** plug into the cog chain. The 8-pin power connector is physically incompatible with the 6-pin chain connector, preventing misplugging.

## Requirements

| Requirement | Detail |
|-------------|--------|
| Output connector | Samtec `TSW-108-16-G-S-RA` (male) mated to controller **PWR In** socket |
| Pinout | Must follow the single [8-pin power Out pinout](connector-and-bus.md#power-board--out-plug-male-8-pin) shared by all power boards; unused pins NC |
| Pin count | **8 pins only** — do not use a 6-pin chain header |
| No MCU | Power boards do not run Sprocklet firmware |
| Power labeling | Clearly label the external input connector and voltage |
| Overcurrent protection | **Should** provide a resettable fuse (PTC) on the `+5V` input, with a hold current matched to the 2 A chain budget. Not required on `P-PGM-FT`, a bench programming adapter |
| Input transient protection | Boards that feed an AP2115 **may** place a 5 V unidirectional TVS (reference: Littelfuse SMAJ5.0A, catalog `smaj5v0a`) from `+5V` to `GND`, after the fuse and close to the input connector. The AP2115 input is rated 6.5 V absolute maximum, and USB hot-plug ringing can exceed that. The LM1086 (27 V) and AZ1117C (18 V) do not need it. Not required on `P-PGM-FT` |
| `+3V3` regulator | Reference parts: LM1086CT-3.3 (TO-220) on through-hole builds, AZ1117CH-3.3 (SOT-223) on SMD builds. They share one pinout (1 `GND`, 2 `VOUT`, 3 `VIN`). Use 10 µF ceramic on VIN. On VOUT use 10 µF tantalum for the LM1086, which needs the capacitor's ESR, or 10 µF ceramic for the AZ1117C. Both have current limiting and thermal shutdown, so no extra `+3V3` current protection is needed. The tab is `+3V3` and **must not** touch `GND` |
| Current capacity | `+5V` and `GND` from the input to the Out plug **must** be sized for 2 A (2 A net class minimum) |

Power boards may use a larger PCB than the `{N}su_wtiny` cog form factor to accommodate input connectors (USB-C, barrel jack, FTDI header).

## Reference designs

### `P-USB-CP` — USB-C power input

| Property | Value |
|----------|-------|
| Input | USB-C (power only, no data), GCT USB4085-GF-A through-hole receptacle |
| Output | 8-pin Samtec plug to controller **PWR In** socket |
| Regulation | `+5V` passed from USB through the fuse; an on-board LM1086CT-3.3 (TO-220) produces `+3V3` |
| Protection | Resettable fuse on the USB `VBUS` input, 2.5 A hold (`ptc_2a5`) |
| Pinout | [Standard power Out pinout](connector-and-bus.md#power-board--out-plug-male-8-pin); pins 1–3 used, 4–7 NC, 8 (`ADC` sense) optional |

This board replaces a bench supply or wall adapter as the controller power source. Connect USB-C power, then plug into the controller's **PWR In** socket (not the cog chain).

Typical assembly:

```
[USB-C] → P-USB-CP ──(8-pin PWR In)── C-ESP-12P ──(6-pin Chain Out)── [cogs…]
```

### `P-PGM-FT` — FTDI programming adapter

| Property | Value |
|----------|-------|
| Input | 6-pin serial header: 1 `GND`, 2 `DTR`, 3 `+5V`, 4 `TXD`, 5 `RXD`, 6 `RTS` (names from the adapter's side), 3.3 V logic |
| Output | 8-pin Samtec plug to controller **PWR In** socket |
| Purpose | Flash ESP8266 firmware via UART while supplying power |
| Regulation | On-board `+3V3` regulator from FTDI `+5V`. The current design uses the earlier AP2115M-3.3 (SOIC-8). As a bench adapter it has no fuse and no TVS |
| Pinout | [Standard power Out pinout](connector-and-bus.md#power-board--out-plug-male-8-pin); pins 1–7 used, 8 (`ADC` sense) optional |

This board is a development tool. It routes FTDI serial and auto-flash lines (`DTR`/`RTS` → `GPIO0`/`RST`) to the controller PWR In connector, each through 1 kΩ, enabling hands-free ESP8266 firmware upload.

Auto-flash needs an adapter that drives both `DTR` (pin 2) and `RTS` (pin 6). A standard FTDI TTL-232R cable has `CTS#`, an input, on pin 2. It still works for power, serial and reset, but `GPIO0` **must** then be pulled low by hand to enter flash mode.

It is not used in normal Home Assistant deployments — only during controller firmware development.

## Design guidelines

When designing a new power board:

1. **Input protection** — include reverse-polarity protection and input filtering appropriate for the source (USB, barrel jack, etc.). Power boards **should** use a resettable fuse (PTC) rather than a replaceable cartridge fuse, so an overload recovers without disassembly.
2. **Current capacity** — size `+5V`/`GND` traces, pours, the input connector, and the fuse for the 2 A chain maximum.
3. **`+3V3` regulation** — every power board **must** regulate `+3V3` on board. It is the only regulator that drives the chain `+3V3` rail: the controller and all cogs pass it through unchanged, so size it for the controller plus all cog logic.
4. **8-pin connector only** — use `TSW-108-16-G-S-RA` (or `-T-` tin equivalent). Never use a 6-pin chain header on a power board output.
5. **No cog chain connection** — power boards connect to the controller PWR In only.

## Power budget

A chain powered by a [USB-powered controller](controllers.md#usb-powered-controllers) has no power board and is limited to **1 A**. The rest of this section covers chains with a power board.

The **entire chain is limited to 2 A** on `+5V`: controller, every cog, and every load they drive, combined. A design whose worst-case sum exceeds 2 A is out of spec. Limit the loads (LED count, brightness, duty cycle) or power them from a separate supply.

Because the current for downstream cogs flows through every upstream board, **every** board on the power path (power board, controller, each cog, structure boards) **must** size its `+5V` and `GND` pass-through traces for the full 2 A, using the 2 A net class (1.34 mm minimum; see [PCB trace classes](connector-and-bus.md#pcb-trace-classes)).

When sizing a power board or external supply, account for:

| Consumer | Typical draw |
|----------|-------------|
| Controller (ESP8266) | 80–170 mA active (Wi-Fi dependent) |
| Cog logic (per board) | < 10 mA per ATtiny85 |
| `G-LED-5V` load | Depends on LED; up to ~20 mA per LED |
| `G-LED-WS` strip | ~60 mA per RGB LED at full white, ~80 mA per RGBW LED with all channels on — a full strip (70 RGB ~4.3 A, 50 RGBW ~4.1 A) exceeds the 2 A budget and **must** be limited. The cog firmware enforces its `powerLimit` register (default 1500 mA; see [G-LED-WS power limiting](drivers.md#power-limiting)) |

The `+5V` rail carries the bulk of the load current. Size the supply for the 2 A chain maximum.

The 2 A budget is measured at the power board input, and it **includes** the `+3V3` load: the regulator draws its output current from `+5V`.

`+3V3` is limited to **300 mA continuous** for the controller plus all cogs. This limit is thermal, not the regulator's rating. Dropping 5 V to 3.3 V at 300 mA dissipates about 0.5 W, which raises the AZ1117C's junction by about 51 °C (100 °C/W, SOT-223 with heatsink copper) and the LM1086's by about 12 °C (23 °C/W, TO-220). Give an SMD regulator a copper pour on its tab (`+3V3`). `+3V3` traces use the 1 A class (0.51 mm).

## Assembly position

```
[USB-C or FTDI] → P-USB-CP or P-PGM-FT → C-ESP-12P (8-pin PWR In) → C-ESP-12P (6-pin Chain Out) → G-LED-5V → …
```

With a USB-powered controller the power board drops out: `[USB-C] → C-ESP-12 or C-ESP-H2 → G-LED-5V → …`, or `[Raspberry Pi] → C-RPI-01 → G-LED-5V → …`

Only one power board should be connected to the controller at a time. Do not connect a power board to cog chain connectors. USB may be connected to the controller module at the same time only if the controller isolates it ([modules with USB](controllers.md#modules-with-usb-on-a-power-board-chain)); `C-ESP-12P` does.
