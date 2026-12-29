# Device ID Registry

Every Sprocklet I2C device (cog) reports a 16-bit `device_id` in registers 0–1 (big-endian; see the
[I2C protocol](i2c.md#standard-header-all-cogs)). The controller reads it during address
programming to check that the cog at each chain position matches the host configuration.

This file is the **single authoritative list** of allocated IDs. Other documents link here instead of
repeating the values.

## Allocated IDs

| Device ID | Board | sprk entity | Device version | Status | Host schema | Host component |
|-----------|-------|-------------|----------------|--------|-------------|----------------|
| `0xDEAD` | `G-LED-5V` | `DLED5V` | `0x0001` | Active | `bin/G-LED-5V/G-LED-5V.json` | `sprocklet_led5v` |
| `0xDE02` | `G-LED-WS` | `DLEDWS` | `0x0001` | Active | `bin/G-LED-WS/G-LED-WS.json` | `sprocklet_ledws` |
| `0xDE03` | `G-TCL-KT` | `GTCLKT` | — | Reserved — thermocouple cog, planned (no board or firmware yet) | — | — |
| `0xDE04` | `G-GPIO-01` | `GGPIO01` | `0x0001` | In development — designed, not built yet | `bin/G-GPIO-01/G-GPIO-01.json` | `sprocklet_gpio` |
| `0xDE05` | `G-DHT-01` | `GDHT01` | `0x0001` | In development — designed, not built yet | `bin/G-DHT-01/G-DHT-01.json` | `sprocklet_dht` |
| `0xDE06` | `G-SHT-01` | `GSHT01` | `0x0001` | In development — not built yet, no host support | `bin/G-SHT-01/G-SHT-01.json` | — (planned) |
| `0xDE07` | `G-DST-01` | `GDST01` | `0x0001` | In development — designed, not built yet | `bin/G-DST-01/G-DST-01.json` | `sprocklet_dst` |
| `0xDE08` | `G-RLY-01` | `GRLY01` | `0x0001` | In development — designed, not built yet | `bin/G-RLY-01/G-RLY-01.json` | `sprocklet_relay` |
| `0xBEEF` | `G-EXAMPLE` | `GEXAMPLE` | `0x0001` | Reserved — example stub, never shipped | — | — |

Paths refer to the `sprocklets` implementation repo. Each ID is declared in that board's
`boards/cogs/<BOARD>/firmware/<BOARD>.sprk`:

```sprk
entity DLED5V (device_id = 0xdead, device_version = 0x0001)
```

## Allocation rules

1. **Unique forever.** An ID is never reused, even if its board is retired. Mark retired IDs
   **Retired** here; don't delete the row.
2. **Allocate here first.** Add the row to this table in the same change that adds the `.sprk`
   declaring the ID. Pick the next free value in the `0xDExx` series unless there is a reason not to.
3. **One ID per device type.** A hardware revision that keeps the same register map keeps its ID. An
   incompatible register map change bumps `device_version`. A different function gets a new ID.
   Any added, moved or removed register, or changed enum value, counts as incompatible once that
   version has been on a cog.
   **Hosts support versions, not just the newest one:** a host component keeps the register map of every
   version it supports, picks the one the cog reports, and refuses a version it doesn't know.
4. **Reserved values:** `0x0000` and `0xFFFF` are never allocated. They are what an unpowered or
   floating bus typically reads back.
5. **Keep the implementation in sync.** The `device_id` in each `.sprk` must match this table exactly.
   A mismatch is a spec violation.

## Related documents

- [I2C protocol](i2c.md) — register header and address programming
- [Cog firmware](../firmware/cogs.md) — sprk device definitions
- [Output cogs](../hardware/drivers.md) / [Input cogs](../hardware/sensors.md) — board reference designs
