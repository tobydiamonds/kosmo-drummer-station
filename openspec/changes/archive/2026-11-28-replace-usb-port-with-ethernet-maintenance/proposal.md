## Why

The rear-panel USB port was specified as "firmware updates only" without a real mechanism behind it. The Raspberry Pi 4B's USB ports are host-only — there's no way for an external PC to flash the Pi the way you'd flash an MCU, so that spec was never actually implementable as written. A proven alternative already exists in `tobydiamonds/kosmo.rpi.5-channel-sampler`: SSH into the Pi over Ethernet, then flash the Nano locally (it's already wired to a Pi USB port for the runtime link) and update the Pi's own software over that same connection.

## What Changes

- Remove the rear-panel USB port and its "firmware updates only" behavior — it was never implementable for the Pi side.
- Add a dedicated rear-panel Ethernet (RJ45) jack for maintenance access: SSH into the Pi over it to (a) flash new Nano firmware locally via the Pi (over the Nano's existing internal USB link) and (b) update the Pi's own software.
- This jack is separate from the existing KOSMO connector. Sharing one RJ45 between the kosmo-world CAN-bus-style link and real Ethernet was considered (10/100 Ethernet only needs 4 of 8 pins, leaving 4 free) but rejected for now — crosstalk risk and strict cabling discipline (genuine 8-conductor Cat5e/6 only) aren't worth it until the KOSMO wire protocol's pin assignment is finalized.

## Capabilities

### New Capabilities
_None._

### Modified Capabilities
- `rear-panel-io`: removes the USB port requirement, adds an Ethernet maintenance port requirement.

## Impact

- **Hardware**: rear panel loses the USB-B jack, gains an RJ45 jack wired to the Pi's onboard Ethernet (forced to 10/100, not Gigabit — no need for more at maintenance-link speeds).
- **Firmware**: no on-device flashing protocol needed for the Pi — it's just SSH + `git pull`/service restart for the Pi's own software, and SSH + `avrdude`/`arduino-cli upload` against the Nano's existing `/dev/ttyACM0`-style link for Nano firmware. Nothing new to build on the Nano side.
- **Docs**: `hardware/README.md` and `firmware/README.md` need their rear-panel/TODO sections updated to reflect this.
