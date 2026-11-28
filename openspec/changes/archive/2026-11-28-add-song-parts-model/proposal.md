## Why

`play-mode-ui` and `edit-mode-ui` currently model a song as a flat bag of one tempo, one set of T1-T4 trigger-sample assignments, and one set of volumes — because the original sticky-note mockups never mentioned anything else. But a song actually has 16 parts, each with its own tempo/trigger-samples/volumes, matching the generic "Part" concept already used by the rest of the Kosmo ecosystem (`kosmo.teensy41.song-manager`'s `PARTS = 16` and `SetPartIndex`/`SetParts` opcodes, already referenced in `rear-panel-io`). Without this, our spec would silently diverge from what the device will actually need to store and display.

## What Changes

- A song consists of 16 parts; each part holds its own tempo, T1-T4 trigger-sample assignments, and click/main/trigger volumes.
- Exactly one part is active at a time. The device's Play mode display and Edit mode editing always reflect the active part — never a flat per-song value.
- The active part is changed **only remotely**, via a `SetPartIndex` command received over the KOSMO link while in Slave mode. There is no local front-panel control for browsing a song's parts — confirmed explicitly, not assumed.
- Entering a song (via a setlist, or scrolling to a different song in the song view) resets the active part to Part 0 until a `SetPartIndex` command says otherwise.

## Capabilities

### New Capabilities
_None._

### Modified Capabilities
- `play-mode-ui`: Song View now reflects the active part's tempo/samples, not a flat song-level value; adds the Parts model itself.
- `edit-mode-ui`: Page 1 and Page 2 now reflect/edit the active part's data, not a flat song-level value.
- `rear-panel-io`: `SetPartIndex` is now tied explicitly to selecting among a song's 16 parts.

## Impact

- **Firmware**: the Pi's song data model gains a Part dimension (16 per song); Play/Edit mode rendering and editing logic must track and target "the active part," not "the song."
- **Storage**: `on-device-storage`'s song data on the SD card now needs to hold 16 parts per song instead of one flat record — not changing that spec's persistence requirements, just the shape of the data it persists.
