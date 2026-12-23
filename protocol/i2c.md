# I2C Protocol

Sprocklet cogs communicate with the controller over a shared I2C bus. The protocol has two phases: **address programming** at boot (each cog receives a permanent address) and **register access** at runtime (the controller reads and writes device state).

## Bus parameters

| Parameter | Value |
|-----------|-------|
| Mode | I2C standard mode (100 kHz) |
| Addressing | 7-bit |
| Pull-ups | On the controller board (`+3V3`, typically 5.1 kΩ) |
| Max write payload | 16 bytes per transaction (ATtiny TWI buffer) |
| Inter-transaction delay | 1 ms (reference host `Bus` implementation) |

Default controller pins (`C-ESP-12`, `C-ESP-12P`): SDA=GPIO4, SCL=GPIO5.

## Address space

| Address | Role |
|---------|------|
| `0x00` – `0x07` | Not used. Reserved by the I2C specification (UM10204 rev. 7, table 4); `0x00` is the general call (broadcast) address |
| `0x08`, `0x09`, `0x0B`, `0x0C` | Not used. Assigned by SMBus (3.2, appendix C) to the SMBus host, smart battery charger, smart battery and alert response address |
| `0x0A` | **Programming address** — unaddressed cog awaiting assignment. Never assigned to a cog. SMBus assigns it to the smart battery selector, which never sits on a Sprocklets bus |
| `0x0D` – `0x0F` | Not used |
| `0x10` – `0x76` | **Assigned cog addresses** — permanent addresses after bootstrap (103 cogs at most) |
| `0x77` | Not used |
| `0x78` – `0x7F` | Not used. Reserved by the I2C specification |

The programming address was `0x00` until 2026-12-17, then `0x77` until 2026-12-20. At `0x00`, cogs that already had an address still acknowledged writes, as the I2C general call allows, so the controller couldn't tell that the next cog was still booting or that the chain had ended. `0x77` is used by many common sensors (BME280, BMP280, BMP180, MS5611, DPS310 and others), which would acknowledge address-programming writes in place of a cog. `0x0A` is not used by any device in the Adafruit I2C address list, and is outside the SMBus alert response address (`0x0C`). Cogs and controllers on different programming addresses can't be mixed in one chain: update the controller and every cog together.

### Other devices on the chain bus

A third-party I2C device (a sensor breakout, for example) **may** share the chain's `SDA`/`SCL`, connected through [`G-I2C-01`](../hardware/connector-and-bus.md#g-i2c-01--i2c-breakout), if:

- It never answers at the programming address `0x0A`.
- No cog gets its address. Addresses `0x0D`–`0x0F` and `0x77` are never used by cogs. Any address from `0x10` to `0x76` must be [reserved](#reserved-addresses) in the host, or lie above the last assigned cog address.
- Its own pull-ups, in parallel with the controller's, keep the low-level sink current within what the weakest device on the bus can pull down.

Otherwise put it on a separate I2C bus of the host.

### Assigned addresses

The controller assigns addresses sequentially starting at `0x10`, skipping [reserved addresses](#reserved-addresses). With none reserved:

| Chain position | I2C address |
|----------------|-------------|
| 0 | `0x10` (16) |
| 1 | `0x11` (17) |
| 2 | `0x12` (18) |
| *n* | `0x10 + n` |

The host configuration must list cogs in the same order they are physically plugged into the chain. Position 0 is the first cog downstream of the controller.

### Reserved addresses

A host **should** let the user reserve the addresses of other devices on the chain bus. The controller never assigns a reserved address to a cog: it gives the cog the next free one, and the cogs after it move up. With `0x11` reserved, positions 0, 1 and 2 get `0x10`, `0x12` and `0x13`. Each reserved address in the cog range leaves room for one cog fewer. Cogs need no change, because they take whatever address they are given.

### Host-side sentinel

`SPROCKET_UNADDRESSED` (`129` / `0x81`) is used by host integrations (ESPHome) to mean "address not yet assigned by the controller." It is **not** an I2C bus address and is never sent on the wire.

## Register model

Each cog exposes a linear byte array called the **register file**. Registers are numbered from `0` upward. Multi-byte values occupy consecutive registers in **big-endian** order (MSB at the lower register number).

### Standard header (all cogs)

Every device shares the same header layout. Device-specific registers begin at offset 5.

| Register | Size | Name | Access | Description |
|----------|------|------|--------|-------------|
| 0 | 2 | `device_id` | Read | Device type identifier (`uint16`, big-endian) |
| 2 | 2 | `device_version` | Read | Firmware version (`uint16`, big-endian) |
| 4 | 1 | `device_address` | Read | Reserved for assigned I2C address |
| 5+ | varies | *(device-specific)* | Per sprk | Defined in each device's sprk file |

`device_id` and `device_version` are set in firmware at boot from the sprk definition. Per-device register maps are published as JSON in `bin/{BOARD}/{BOARD}.json`.

### Special register: `0xff`

Register `0xff` (`SET_DEVICE_ADDR_REGISTER`; host constant `SPROCKLET_SET_ADDRESS_REGISTER`) is outside the normal register file and has protocol-specific behavior. A register file is therefore at most 255 bytes (registers `0x00`–`0xfe`), and no sprk register may be placed at `0xff`. (Until 2026-11 this register was `0x7f`, which collided with register files longer than 127 bytes, such as `G-LED-WS`. Cogs and controllers on the two numbers can't be mixed in one chain: update the controller and every cog together.)

| State | Write `0xff` | Read `0xff` |
|-------|--------------|-------------|
| Unaddressed (`0x0A`) | Write one byte: new 7-bit address. Cog adopts address and asserts `CPGM_OUT`. | Returns current address (`0x0A`) |
| Addressed (`0x10+`) | Ignored (not in register file write path) | Returns current I2C address |

During address programming the controller writes `[0xff, new_addr]` to address `0x0A`. During verification it reads register `0xff` at the newly assigned address.

## Register pointer and auto-increment

The cog maintains an internal **register pointer** (`_currentRegister`).

### Setting the pointer (write, no data)

```
START → ADDR+W → ACK → REG → ACK → STOP
```

A single-byte write sets the register pointer for the next read or multi-byte write. No register data is modified.

### Writing registers

```
START → ADDR+W → ACK → REG → ACK → DATA₀ → ACK → DATA₁ → ACK → … → STOP
```

- First byte is the starting register number (also sets the pointer).
- Each subsequent byte writes to the current register, then auto-increments the pointer.
- Pointer wraps to `0` when it reaches `REGISTER_SIZE`.
- **Only accepted when the cog has a permanent address** (`≠ 0x0A`). Writes to an unaddressed cog are ignored unless the transaction is an address-programming write to `0xff`.
- A write whose starting register is at or past `REGISTER_SIZE` (including `0xff` on an addressed cog) is ignored, and its data bytes are discarded.

Maximum data bytes per write: 15 (16-byte TWI buffer minus 1 register byte).

### Reading registers

```
START → ADDR+W → ACK → REG → ACK
RESTART → ADDR+R → ACK → DATA → NACK → STOP
```

Or using separate transactions (reference host behavior):

```
START → ADDR+W → ACK → REG → ACK → STOP
START → ADDR+R → ACK → DATA → NACK → STOP
```

- The register byte in the write phase sets the pointer.
- **One byte per read transaction.** The host **must** read a single byte, NACK it and end the read. The cog's I2C driver prepares only one byte per read, so any further byte in the same transaction is undefined.
- Each read transaction returns the value at the current pointer, then auto-increments. Consecutive registers can therefore be read with one pointer write followed by one read transaction per byte.
- Pointer wraps to `0` at `REGISTER_SIZE`.
- Reading `0xff` returns the cog's current I2C address (one byte). The pointer stays on `0xff`, so every further read returns the address again.
- Reading at a pointer at or past `REGISTER_SIZE` (other than `0xff`) returns `0x00`, and the pointer doesn't move.

### Multi-byte values

| Type | Registers | Byte order |
|------|-----------|------------|
| `uint8`, `boolean`, `enum` | 1 | — |
| `uint16` | 2 | Big-endian: MSB at `reg`, LSB at `reg+1` |
| `int16` | 2 | Like `uint16`, two's complement |
| `uint32` | 4 | Big-endian: MSB at `reg` |

To read a `uint16` at register 0, read register 0 (high byte) then register 1 (low byte) in separate read transactions. The pointer auto-increments between them, so it only has to be set once.

## Address programming (bootstrap)

Address programming uses both the **`CPGM` hardware signal** and **I2C writes to `0x0A`**. Only one cog is ever listening at `0x0A`, because each cog holds the next one in reset.

### Sequence

```mermaid
sequenceDiagram
    participant C as Controller
    participant Cog1 as Cog 0
    participant Cog2 as Cog 1

    C->>Cog1: CPGM HIGH (boot first cog)
    Note over Cog1: Listens at 0x0A
    C->>Cog1: Write 0x0A: [0xff, 0x10]
    Note over Cog1: Adopts 0x10, CPGM_OUT HIGH
    Note over Cog2: CPGM_OUT boots cog (~5 ms)
    C->>Cog1: Read 0x10: reg 0xff → 0x10
    C->>Cog1: Read 0x10: reg 0 → device_id, reg 2 → device_version
    C->>Cog2: Write 0x0A, repeated every 5 ms until acknowledged
    Note over Cog2: Listens at 0x0A
    C->>Cog2: Write 0x0A: [0xff, 0x11]
    Note over Cog2: Adopts 0x11, CPGM_OUT HIGH
    C->>Cog2: Read 0x11: reg 0xff → 0x11
```

### Step-by-step

1. **Reset chain** — Controller drives `CPGM` low for at least 10 ms, then high. Every cog on the chain resets, and the first one boots and listens at `0x0A`.
2. **For each cog** (in position order):
   1. **Assign address** — Write 2 bytes to I2C address `0x0A`: `[0xff, address]`, with the [assigned address](#assigned-addresses) of this position. A cog takes about 5 ms to boot with the [reference fuses](../firmware/cogs.md#fuse-settings) (about 65 ms with the older `lfuse` `0xE2`) and doesn't acknowledge until then, so repeat the write every **5 ms** while it returns error code `2` (not acknowledged). Give up after **200 ms**: there is no cog at this position.
   2. **Verify address** — Read register `0xff` at the new address. Repeat until the returned value matches the assigned address (max 10 attempts, 5 ms apart). If it never matches, repeat the address assignment once for the same position.
   3. **Verify device** — Read `device_id` at register 0 and compare it with the configuration. Then read `device_version` at register 2 and use the register map of that version. If the controller has no map for it, it **must not** access any other register of the cog, and reports a [fault](#fault-reporting).
   4. **Next cog** — The addressed cog's `CPGM_OUT` is now high, booting the next cog at `0x0A`. Go straight on to it: no fixed delay is needed.

3. **End of chain** — When no cog responds at `0x0A` within 200 ms, or every configured cog has an address, programming stops.

Expect about 10 ms per cog (estimated, not yet measured).

**Why only one cog can answer:** each cog holds the next one in reset until it has an address itself. While a cog is in reset its pins float, so `R10` (5.1 kΩ from `CPGM_OUT` to `GND`, [`cog_base`](../hardware/README.md#provided-by-cog_base-every-standard-cog)) keeps its `CPGM_OUT` low. Cogs without that resistor don't hold the next one down reliably, and can't be used with this sequence.

### Cog-side behavior

When an unaddressed cog receives `[0xff, new_addr]`:

1. Reconfigures I2C slave to `new_addr`.
2. Sets `CPGM_OUT` high (wakes next cog).
3. Calls `onSetup()` on the next `loop()` tick.
4. Begins normal register read/write handling.

Until addressed, the cog only processes the `0xff` programming write. All other writes are discarded. `onLoop()` does not run.

### Hardware coordination

| Signal | Controller | Cog |
|--------|------------|-----|
| `CPGM` | Output; low = reset the whole chain, high = boot first cog | Input on PB5 (`~RESET`); high enables boot |
| `CPGM_OUT` | — | Output on PB1, pulled down by `R10`; high after addressing to boot next cog |

`CPGM` and I2C address programming work together: `CPGM` controls *which* cog is listening at `0x0A`, and the I2C write assigns its permanent address.

## Monitoring and recovery

A cog can reset while the chain is running: its supply sags below 2.7 V (brown-out detection), its watchdog fires, or it is unplugged. A reset cog loses its address and listens at `0x0A` again, and its `CPGM_OUT` goes low, so **every cog after it resets too**. Cogs before it keep running. The controller **must** detect this and address the chain again from that cog.

### Detecting a reset

- Read register `0xff` of the **last** configured cog every **1 s**. Any reset in the chain also resets the last cog, so this one read covers all of them.
- Treat a failed transaction with any other cog the same way.
- A check fails when the cog doesn't acknowledge or the value isn't its assigned address. Confirm with 3 more tries, 5 ms apart, before acting.

### Recovering

1. **Find the break** — Read register `0xff` of each cog in position order. The first one that fails is where recovery starts. Count **one reset event** for that position, however many cogs after it are down.
2. **Address again** — Run step 2 of the [bootstrap sequence](#step-by-step) from that position on. `CPGM` stays high, so the cogs before it aren't disturbed.
3. **Restore settings** — A reset cog has its default register values. Write back the last known value of every writable device register that differs from its default. Cogs can change their own registers (e.g. a switch that toggles the LED), so use the last value read or written. Never write `readonly` registers. On `G-LED-WS`, restore `ledType` and `numLeds` before any pixel. On `G-GPIO-01`, restore the outputs before the modes.
4. **Full reset, once** — If no cog answers at `0x0A`, drive `CPGM` low for at least 10 ms and run the whole sequence once. This is also what frees a bus held low by a cog. It restarts the working cogs as well, so do it only once per incident.
5. **Offline** — If that fails too, mark the cog at the break and all after it offline. Retry every **30 s**, from that position and without the full reset unless the break is at position 0.

Recovery **must not** block the host's other work. Run it as a state machine.

### Reset loops

A cog whose own load pulls the supply down resets again as soon as its settings are restored. After **3 reset events at the same position within 60 s**, the controller addresses the cog again but, instead of restoring it, writes its load-off state (`ledState` = 0 on the LED cogs, `io1Mode` = `io2Mode` = 0 on `G-GPIO-01`; `G-DHT-01` has no load, so nothing is written) and reports a fault. It restores the settings after 10 minutes without another reset event, or when the user changes a setting of that cog.

### Fault reporting

A host integration **must** report two separate conditions, so that one harmless transient doesn't raise an alarm:

| Condition | On when | Off when |
|-----------|---------|----------|
| **Fault** | A configured cog is offline (including a wrong `device_id`, an unsupported `device_version`, or no answer at startup), or is held in its load-off state after a reset loop | Every configured cog is addressed and restored |
| **Unstable** | Reset events in the last 60 minutes reach the threshold (default **3**) | The count for the last 60 minutes is below the threshold again |

A reset that recovers normally never sets **Fault**; it only adds to the count. Startup, and resets the controller makes itself through `CPGM`, are not counted.

How ESPHome exposes these is in [controllers](../hardware/controllers.md#fault-sensors).

## Runtime register access

After bootstrap, the controller communicates with each cog at its assigned address using the register read/write rules above.

### Write example

Set LED brightness on `G-LED-5V` at address `0x10` (brightness = register 7):

```
Write to 0x10: [0x07, 0x80]    → brightness = 128
```

### Read example

Read device ID at address `0x10`:

```
Write to 0x10: [0x00]           → set pointer
Read from 0x10: 0xDE            → device_id high byte
Read from 0x10: 0xAD            → device_id low byte → 0xDEAD
```

### Burst write

The reference `BusWriter` can stream up to 15 data bytes after the register byte before flushing the I2C buffer. This is useful for per-LED buffers on `G-LED-WS`.

## Error handling

### I2C transaction results

The reference `Bus::write8` returns the Arduino `Wire.endTransmission()` status:

| Code | Meaning | Typical cause |
|------|---------|---------------|
| `0` | Success | — |
| `2` | NACK on address or data | No cog at `0x0A`, cog still booting, wrong address |
| Other | Bus error | Wiring, pull-ups, clock stretching |

### Address programming failures

| Symptom | Likely cause |
|---------|--------------|
| NACK at `0x0A` for 200 ms | No cog at this chain position, or `CPGM` chain broken |
| `device_id` mismatch | Wrong cog type at position, or YAML `position` does not match physical order |
| `0xff` read ≠ assigned address | Cog still transitioning; increase retry delay |
| Last cog stops answering while running | A cog in the chain has reset or been unplugged: [recover](#monitoring-and-recovery) |

### Configuration contract

Host integrations must declare cogs with a `position` matching physical plug order. If positions are wrong, cogs receive addresses but map to the wrong device types in software.

## Readonly registers

sprk marks some registers `readonly` (e.g. switch state, click count). This is enforced in **host integrations** and documented in JSON schemas. The cog firmware **does not reject writes** to readonly registers — hosts should not write them.

## Device-specific registers

Per-device register maps are defined in sprk and generated to JSON (`bin/{BOARD}/{BOARD}.json`). See the device JSON files for complete register numbers, sizes, and enum values. Device IDs and their schema files are listed in the [device ID registry](device-ids.md).

## Reference implementation

| Component | Location |
|-----------|----------|
| Cog slave runtime | `firmware/common/libraries/sprocklet/src/Sprocklet.cpp` |
| Controller bootstrap, monitoring and recovery | `esphome-sprocklets/components/sprocklet/Chain.cpp` |
| Controller pins and `CPGM` | `esphome-sprocklets/components/sprocklet/Board.cpp` |
| Host bus helpers | `esphome-sprocklets/components/sprocklet/Bus.cpp` |
| Register layout codegen | `firmware/lib/templates/registers.tmpl` |
| SDK constants | `firmware/sdk/sprocklets/sprocklets.h` (generated by `sprkc sdk`) |

## Related documents

- [Connector and bus](../hardware/connector-and-bus.md) — physical layer and `CPGM` signals
- [Controllers](../hardware/controllers.md) — controller responsibilities
- [Device ID registry](device-ids.md) — allocated `device_id` values
- [Cog firmware](../firmware/cogs.md) — ATtiny runtime and lifecycle
- [ISP programming](../firmware/isp-programming.md) — flashing firmware (separate from I2C bootstrap)
