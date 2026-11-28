## Why

`rear-panel-io`'s Master/Slave requirement only said the device "sends/receives kosmo song manager commands" without defining what those commands actually are. The Kosmo ecosystem already has a concrete command set, defined for the intra-system I2C link in `tobydiamonds/kosmo.teensy41.song-manager`. Per the architecture (I2C intra-system, CAN-bus/serial inter-system), our rear-panel KOSMO connector should carry the same commands/replies, just over a different transport — reusing it keeps this device interoperable with the rest of the Kosmo rig instead of inventing a parallel protocol.

## What Changes

- Define the KOSMO Master/Slave command set explicitly in `rear-panel-io`, mirroring the I2C protocol's `Instruction` opcodes: `None`, `SetPartIndex`, `SetParts`, `Start`, `Stop`, `InitPart`, `InitParts`, `SetAutomation`, `Reset`.
- Map `Start`/`Stop` to this device's own playback clock (the same effect as a local START/STOP button press) since that mapping is unambiguous.
- Leave two things explicitly open (see design.md): the CAN-bus frame-level adaptation of the I2C protocol's chunking scheme (CAN's native frame is 8 bytes vs. I2C's 30-byte chunks), and how this device's own Song model (slot/tempo/trigger-samples/volumes) maps onto the protocol's generic "Part" concept.

## Capabilities

### New Capabilities
_None._

### Modified Capabilities
- `rear-panel-io`: the Master/Slave Mode Switch requirement gets a concrete, named command set instead of a vague "sends/receives commands" description.

## Impact

- **Firmware**: the Pi's KOSMO link implementation now has an actual command set to target, rather than an undefined protocol.
- **Docs**: `hardware/README.md` and `firmware/README.md`'s KOSMO TODOs narrow from "protocol entirely undefined" to "command set known, CAN framing and Part-mapping still open."
