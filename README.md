# Sprocklets Specification

Normative documentation for the Sprocklets modular hardware ecosystem.

## Hardware

- [Board overview](hardware/README.md) — naming, categories, component library, and shared requirements
- [Connector and bus](hardware/connector-and-bus.md) — Samtec interconnect (8-pin power, 6-pin chain), signals, and daisy-chain topology
- [Mechanical standard](hardware/mechanical.md) — sprocklet units, board dimensions, orientation
- [Controllers](hardware/controllers.md) — I2C bus masters (`C-` boards)
- [Output cogs](hardware/drivers.md) — actuator and load cogs (`G-` boards, output function)
- [Input cogs](hardware/sensors.md) — measurement and input cogs (`G-` boards, input function)
- [Standard components](hardware/components.md) — the one parts list every board uses
- [Surface-mount builds and boards](hardware/surface-mount.md) — the `smt_0402` build and the boards that only exist in surface-mount
- [Power](hardware/power.md) — power injection and programming adapters (`P-` boards)

## Protocol

- [I2C protocol](protocol/i2c.md) — register map, address programming, read/write semantics
- [Device ID registry](protocol/device-ids.md) — allocated `device_id` values and allocation rules
- [Cog firmware](firmware/cogs.md) — ATtiny85 runtime, pin multiplexing, sprk build pipeline
- [ISP programming](firmware/isp-programming.md) — flashing cogs via both chain connectors
