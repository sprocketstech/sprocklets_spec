# Mechanical Standard

Sprocklet boards share a grid-based mechanical system. Physical dimensions are expressed in **sprocklet units** (abbreviated **su**).

## Sprocklet unit

One sprocklet unit is **0.5 in (12.7 mm)**. Straight boards are 2 su wide, corner boards are 4 su wide, and any board is a whole number of su long:

| Dimension | Imperial | Metric |
|-----------|----------|--------|
| Length (along chain), per su | 0.5 in | 12.7 mm |
| Width (across chain), straight boards: 2 su | 1.0 in | 25.4 mm |
| Width, corner boards (`S-RCN`, `S-LCN`): 4 su | 2.0 in | 50.8 mm |

Every board's width and length **must** be a whole number of su:

- A straight board **must** be 2 su wide.
- A corner board **must** be 4 su wide. Its Chain In and Chain Out sit side by side on the same edge, each centered on its own 2 su half, so the chain turns back on itself and the assembly stays square on the grid. Seen from above along the chain, a right corner (`S-RCN`) has its Out to the right of its In, and a left corner (`S-LCN`) to the left. Two corners that turn the same way lead the chain back into itself, so a chain of three or more rows **must** alternate them.

Board form names and templates encode the length (e.g. `3su_wtiny` is 3 su long).

A board with Chain In and Chain Out on opposite ends **must** be at least 2 su long: the two connectors do not fit in 1 su.

### Orientation

- **Length** runs along the chain direction — from In plug to Out socket.
- **Width** is perpendicular to the chain.

```
        ←—— 2 su ——→
        ┌────────────┐  ↑
  In    │            │  │
  ●─────│   Board    │  2 su
        │            │  │
        └────────────●──┘  ↓
                    Out
```

A board that is 3 su long × 2 su wide measures 1.5 in × 1.0 in (38.1 mm × 25.4 mm).

## Common sizes

| Name | Size (L × W) | Imperial | Metric | Typical use |
|------|--------------|----------|--------|-------------|
| `1su` | 1 × 2 | 0.5″ × 1.0″ | 12.7 × 25.4 mm | Structure board with one chain connector |
| `2su` | 2 × 2 | 1.0″ × 1.0″ | 25.4 × 25.4 mm | Shortest cog (`2su_wtiny`), `G-I2C-01` |
| `3su` | 3 × 2 | 1.5″ × 1.0″ | 38.1 × 25.4 mm | Longer cog (`3su_wtiny`, e.g. `G-LED-5V`), `C-RPI-01` |
| `4su` | 4 × 2 | 2.0″ × 1.0″ | 50.8 × 25.4 mm | `C-ESP-H2` |
| `5su` | 5 × 2 | 2.5″ × 1.0″ | 63.5 × 25.4 mm | `C-ESP-12` |
| `6su` | 6 × 2 | 3.0″ × 1.0″ | 76.2 × 25.4 mm | `C-ESP-12P` |
| Corner | *N* × 4 | *N*/2″ × 2.0″ | 12.7 *N* × 50.8 mm | `S-RCN-01`, `S-LCN-01` (1 su long), `S-RCN-02`, `S-LCN-02` (2 su long) |
| `{N}su` | *N* × 2 | *N*/2″ × 1.0″ | 12.7 *N* × 25.4 mm | Any straight board |

Choose the shortest length that fits the circuit.

## PCB requirements

| Property | Value |
|----------|-------|
| Thickness | 1.6 mm |
| Grid | 2 su wide (corner boards 4 su), whole number of su long |
| Chain connectors | Samtec 6-pin headers on In/Out edges per [connector spec](connector-and-bus.md) |
| Power connector | Samtec 8-pin header on controller PWR In (controllers and power boards only) |
| Board marking | Board name and PCB version on the **bottom** silkscreen, as `<NAME> v<N>` (e.g. `C-RPI-01 v1`), at least the fabrication silk text size. `N` starts at 1 and goes up by one each time a changed PCB is sent for fabrication; it is not tied to `device_version` |

### Connector position

| Connector | Pad row to board edge | Result |
|-----------|----------------------|--------|
| Male (`TSW-106-16`, `TSW-108-16`) | **4.04 mm** | The plastic body lies on the board and its outer face ends exactly at the edge. Only the pins extend past it |
| Female (`SSW-106-02`, `SSW-108-02`) | 10.03 mm | The socket opening is level with the board edge |

This applies to every board, including the power boards' 8-pin Out.

Center the pins on the 2 su width, or on their 2 su half of a corner board. When two boards are fully mated, their edges meet. Nothing else **may** extend past the In or Out edge, because it would keep the boards apart.

### Terminal blocks

Terminal blocks **must** be on the board's outer long edge, with their wire openings facing it: the left edge seen from In towards Out, nearest pin 6 of the chain connectors (the top edge in KiCad, with In on the left). The wire-entry face is level with the edge.

After a right corner (`S-RCN`) this edge is on the outside of both rows, where wires can reach it. After a left corner (`S-LCN`) it faces the row before, so in a chain of three or more rows the terminal blocks of rows 2 and 3 face each other. Boards with terminal blocks *should* go in row 1 of such a chain.

### Mounting holes

Structure boards, `P-USB-CP` and controllers without PWR In **must** have two mounting holes. A controller with PWR In (`C-ESP-12P`) needs none, because the power board has them. They are optional on other boards.

| Property | Value |
|----------|-------|
| Screw | M3 |
| Hole | 3.2 mm, non-plated (KiCad `MountingHole:MountingHole_3.2mm_M3`) |
| Position | Hole center **4.0 mm** from each of the two board edges that form the corner |
| Corners | The two corners at the end without a chain or power connector |
| Screw area | No tracks within 3.45 mm of the hole center, so a screw head or washer can't reach one |

Where a connector covers a corner, move the hole along the long edge, or into the free half of a corner board, and keep it 4.0 mm from the nearest edge:

| Board | Hole position |
|-------|---------------|
| `S-SPC-02` | Between the connectors: 8.7 mm from the In edge, 4.0 mm from each long edge |
| `S-RCN-01`, `S-LCN-01` | Both in the In half: 4.0 mm from the edge opposite the connectors, and 4.0 mm and 21.4 mm from the In-side edge. The Out socket covers the other corner |
| `P-USB-CP` | 3.97 mm instead of 4.0 mm from the long edges, to clear the USB-C connector |

BOM properties are defined in the main `sprocklets` repository (`components/README.md`). Panelization and fiducial conventions are not yet documented.

## Fabrication rules

Every board **must** be manufacturable by both OSH Park (2-layer service) and PCBWay (2-layer, 1 oz copper) without changes, apart from the [exceptions](#fabrication-exceptions) below. Each rule is the stricter of the two fab houses' minimums. Sources: [OSH Park KiCad design rules](https://docs.oshpark.com/design-tools/kicad/kicad-design-rules/) and PCBWay's custom KiCad DRC rules (`docs/KiCAD_Custom_DRC_Rules_for_PCBWay/` in the `sprocklets` repo).

| Rule | Minimum | Set by |
|------|---------|--------|
| Copper layers | 2 | OSH Park (2, 4 or 6) |
| Track width | 0.1524 mm (signals use 0.2 mm; see [trace classes](connector-and-bus.md#pcb-trace-classes)) | OSH Park |
| Copper clearance | 0.1524 mm | OSH Park |
| Via | 0.3 mm drill, 0.6 mm diameter | PCBWay drill 0.3; OSH Park annular ring 0.127 |
| Plated hole in a pad | 0.5 mm hole, 0.25 mm annular ring | PCBWay |
| Any plated hole | 0.254 mm | OSH Park |
| Non-plated hole | 0.5 mm | PCBWay |
| Plated / non-plated slot width | 0.5 / 0.8 mm | PCBWay |
| Hole to hole, different nets | 0.5 mm | PCBWay |
| Via to via, same net | 0.254 mm | PCBWay |
| Via hole to track | 0.254 mm | PCBWay |
| Plated pad hole to track | 0.33 mm | PCBWay |
| Pad copper to track | 0.2 mm | PCBWay |
| Copper to board edge | 0.5 mm | Sprocklets (PCBWay 0.3) |
| Silkscreen text | 0.8 mm high, 0.15 mm stroke | PCBWay |
| Silkscreen to pad | 0.15 mm | PCBWay |
| Solder mask expansion | 0.0508 mm (2 mil), minimum web 0 | OSH Park |

### Fabrication exceptions

| Board | Part | Exception |
|-------|------|-----------|
| `P-USB-CP` | J2, GCT USB4085-GF-A | Its 16 contacts need 0.40 mm holes at 0.85 mm pitch, below PCBWay's minimum hole, annular ring and hole-to-hole spacing. They meet OSH Park's minimums. Order this board from **OSH Park**, or get PCBWay's agreement first. Every other feature on the board **must** meet the combined rules |

These rules are enforced by KiCad DRC using the rule file `sboardc` writes into each board project (`tools/sboardc/fab.kicad_dru` in the `sprocklets` repo).

## Naming convention

Board templates and form-factor names use su in the prefix:

```
{N}su_{variant}
```

| Part | Meaning |
|------|---------|
| `N` | Length in sprocklet units along the chain |
| `variant` | Board family (e.g. `wtiny` = ATtiny85 cog) |

The width is not in the name because a straight board is always 2 su wide. Corner boards have no form name. Example: `3su_wtiny` is an ATtiny85 cog 3 su (38.1 mm) long.

## Related documents

- [Board overview](README.md) — board categories and shared requirements
- [Connector and bus](connector-and-bus.md) — electrical interconnect
- [Output cogs](drivers.md) / [Input cogs](sensors.md) — cog form factors
