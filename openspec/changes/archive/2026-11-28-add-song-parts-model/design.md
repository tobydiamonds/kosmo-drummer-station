## Context

`rear-panel-io` already referenced `SetPartIndex`/`SetParts` (from `kosmo.teensy41.song-manager`'s `Instruction` enum, `PARTS = 16`) as part of the shared KOSMO command set, but `play-mode-ui`/`edit-mode-ui` still modeled a song as one flat tempo/samples/volumes record — a gap left over from the original sticky-note mockups, which never mentioned parts at all. Per the user: a song has 16 parts, each with its own tempo/trigger-samples/volumes, and part switching on this device is remote-only (via `SetPartIndex`), with no local front-panel browsing control — confirmed explicitly rather than assumed, since the alternative (local browsing, or both local+remote) would have meant designing a whole new UI navigation layer.

## Goals / Non-Goals

**Goals:**
- Make `play-mode-ui`/`edit-mode-ui` consistent with the Part concept `rear-panel-io` already assumed.
- Keep the front-panel UI exactly as already specified — this change only reinterprets what the existing displayed/edited values *mean* (active part's data, not the song's), it doesn't add any new screens or controls.

**Non-Goals:**
- How `SetParts` (setting a part's full data, vs. `SetPartIndex` which just selects which part is active) maps onto our Song/Part fields — still open, same as the CAN frame-chunking question already tracked elsewhere.
- Part data format on the SD card — `on-device-storage`'s persistence requirements don't change, only the shape of what's persisted (16 parts/song instead of 1), left as an implementation detail.

## Decisions

- **Entering/switching songs resets the active part to Part 0.** Confirmed.

## Risks / Trade-offs

- [Risk] Since part-switching is remote-only, a device used completely standalone (no external kosmo song manager, Master or Slave never wired to anything) will only ever show/play Part 0 of every song — the other 15 parts become unreachable dead data on that device → Mitigation: acceptable, since this device is designed to be part of a larger Kosmo rig; standalone use was never the primary use case per the KOSMO Master/Slave requirement already in place.
