## Why

Separate Kosmo systems on stage can be physically far apart, so deriving real-time clock timing purely from CAN-bus command packets (which can jitter under bus arbitration/retries, especially with multiple slaves) isn't tight enough for sample-accurate sync. Running a second, dedicated clock cable alongside the KOSMO connector is undesirable. The KOSMO RJ45 cable already has spare twisted pairs beyond the one used for CAN — reserving one for a dedicated real-time clock pulse solves both problems with no extra cable.

## What Changes

- Reserve one of the KOSMO cable's twisted pairs (separate from the CAN-bus pair) to carry a dedicated 24 PPQN (pulses-per-quarter-note) real-time clock signal.
- In Master mode, the device outputs this pulse train, reflecting its live tempo (the active part's current BPM).
- In Slave mode, the device derives its real-time playback timing from this pulse signal, not from CAN command timestamps.
- The pulse stream runs only while the playback clock is started — Start/Stop (already a CAN command, see `rear-panel-io`) starts/stops both transport and the pulse stream together.
- This uses 2 of the KOSMO cable's 4 twisted pairs (CAN + clock); the remaining 2 are unused by this design, left as headroom.

## Capabilities

### New Capabilities
_None._

### Modified Capabilities
- `rear-panel-io`: adds a dedicated real-time clock pulse requirement alongside the existing KOSMO command-set requirement.

## Impact

- **Hardware**: KOSMO connector pinout now needs 2 pairs assigned (CAN, clock) instead of 1; exact pin numbers still TBD alongside the rest of the KOSMO pin assignment.
- **Firmware**: Master mode needs a 24 PPQN pulse generator derived from live tempo; Slave mode needs a pulse-counter-based clock recovery path, used instead of (or alongside) CAN-derived timing for actual playback timing.
