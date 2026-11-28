## Context

The original rear-panel USB port ("firmware updates only") was specified before we'd thought through how Pi firmware updates would actually work. The Raspberry Pi 4B's USB ports are host-only — there's no gadget/device mode on its main ports the way a Pi Zero has, so an external PC plugged into a USB-B jack can't flash the Pi the way it would flash an MCU. That left the requirement unimplementable as written.

A working precedent exists in a sibling Kosmo project (`tobydiamonds/kosmo.rpi.5-channel-sampler`): the Nano is wired to one of the Pi's own USB ports for the runtime serial link (confirmed in that repo's `serial_client.py`, using `/dev/ttyACM0`), and both chips get updated by SSHing into the Pi over Ethernet and running the flash tools locally on the Pi itself.

## Goals / Non-Goals

**Goals:**
- Replace the unimplementable USB-firmware-update requirement with a mechanism that actually works for both the Pi and the Nano.
- Reuse a pattern already proven elsewhere in the Kosmo system rather than inventing a new one.

**Non-Goals:**
- Exact SSH/deploy tooling (which script, which service manager) — this spec establishes that Ethernet + SSH is the access path, not the deployment pipeline itself.
- KOSMO connector wire protocol — still a separate open TODO; this change deliberately does not share the KOSMO jack with Ethernet (see Decisions).

## Decisions

- **Dedicated RJ45 jack, not shared with KOSMO.** The KOSMO connector is RJ45-shaped but carries a CAN-bus-style serial protocol, not IP Ethernet. 10/100 Ethernet only needs 4 of the RJ45's 8 pins, so sharing the jack (Ethernet on one pair set, CAN on the other) is physically possible, but it requires a pin-splitter board inside the enclosure, strict 8-conductor cabling discipline on stage, and carries real crosstalk risk between the two signals over long cable runs. Not worth that risk for a maintenance-only link — a second dedicated jack is simpler and has zero interaction with the KOSMO link. Revisit only after the KOSMO CAN-bus pin assignment is finalized, if panel space ever becomes the binding constraint.
- **Force the Pi's Ethernet to 10/100, not Gigabit.** Pure headroom decision, not a hard requirement — a maintenance/SSH link doesn't need Gigabit throughput, and avoids ever wanting all 4 pairs on this jack.
- **No new flashing protocol for the Nano.** Since the Nano already sits on a Pi USB port for the runtime link, "flashing the Nano" is just running `avrdude`/`arduino-cli` on the Pi against that same existing connection — nothing new to design on the Nano side.

## Risks / Trade-offs

- [Risk] Losing USB-based direct-to-laptop Nano flashing (no longer possible to bypass the Pi and flash the Nano from a laptop with a direct cable) → Mitigation: not a real loss — the Nano's own USB connector was never going to be reachable from the rear panel anyway without extra switching hardware (previously-considered, rejected design); SSH+Pi-local flashing is strictly simpler.
- [Risk] Ethernet-based maintenance access requires a maintainer to have a cable and a laptop with SSH, versus "just plug in a USB cable" → Mitigation: acceptable trade-off; this is a dev/maintenance path, not an end-user-facing feature.
