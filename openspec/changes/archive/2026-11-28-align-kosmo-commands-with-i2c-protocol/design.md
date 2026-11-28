## Context

`tobydiamonds/kosmo.teensy41.song-manager` is a Teensy 4.1 "song manager" that acts as an I2C master, driving several I2C slave modules (clock, drum sequencer, sampler, NTS multieffects) by sending `Instruction` opcodes addressed to each slave, for each of 16 "Parts" in a song. Relevant files: `Common.h` (the `Instruction` enum and `InstructionPackage`/`InstructionQueue` machinery), `I2CSlave.h` (per-module-type slave classes: `ClockSlave`, `DrumSequencerSlave`, `SamplerSlave`, `NtsMultieffectsSlave`), `KosmoMasterI2CService.h` (the master-side wire framing and send/receive logic).

Wire framing on I2C: the first byte packs `(opcode & 0xF0) | (partIndex & 0x0F)` — opcode in the upper nibble, part index (0-15) in the lower nibble. The second byte is a chunk index; payload is split into `I2C_CHUNK_MAX` (30-byte) chunks for anything larger than that. A master requests a slave's current Part data back via plain `Wire.requestFrom` (no instruction byte on the read side — just raw bytes).

Per the user: each Kosmo *system* (a physical box) uses I2C internally between its own sub-modules; *between* systems on stage, the link is CAN-bus/serial, carrying the same commands/replies. Our KOSMO connector is that inter-system link.

## Goals / Non-Goals

**Goals:**
- Reuse the existing command vocabulary (the `Instruction` enum) for our KOSMO Master/Slave link, instead of inventing a parallel one.
- Map the one unambiguous case (Start/Stop ↔ our playback clock) now, while it's cheap and obviously correct.

**Non-Goals (deliberately left open):**
- **CAN frame-level chunking.** Classic CAN frames carry up to 8 data bytes, versus I2C's 30-byte chunks here. The opcode+index packing (1 byte) carries over fine, but the chunking scheme for larger payloads (e.g. a full Part's data) needs its own CAN-appropriate design — not decided yet.
- **Our Song model ↔ the protocol's "Part" concept.** The I2C protocol's unit of data is a generic 16-slot "Part" (clock data, drum-sequencer data, sampler data, or effects data depending on slave type). Our device's unit is a "Song" (tempo + 4 trigger-sample assignments + volumes, per `edit-mode-ui`/`play-mode-ui`). Whether our device should present itself as a `SamplerSlave`-equivalent, use a different custom slave type, or map Song↔Part some other way is unresolved — this change only pins down the command *names*, not this mapping.
- CAN bus arbitration IDs / bit timing for the physical layer.

## Decisions

- **Reuse the I2C protocol's `Instruction` enum verbatim** (`None`, `SetPartIndex`, `SetParts`, `Start`, `Stop`, `InitPart`, `InitParts`, `SetAutomation`, `Reset`) rather than defining a device-specific subset, so any future Kosmo module speaks the same vocabulary regardless of transport.
- **Map Start/Stop to our local playback clock now**, since `play-mode-ui`/`front-panel-controls` already define START/STOP button behavior identically — this is a direct, low-risk mapping worth locking in immediately rather than leaving it as open as the rest.

## Risks / Trade-offs

- [Risk] Locking in the opcode names before the CAN chunking scheme and Part-mapping are settled could mean revisiting this requirement later if either turns out to need a different command shape → Mitigation: the opcodes themselves (what each one *means*) are stable regardless of transport/chunking details, so this is a low-risk thing to settle early; only the wire-level framing is still open.
