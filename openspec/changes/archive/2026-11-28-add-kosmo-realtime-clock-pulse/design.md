## Context

The KOSMO connector already carries a CAN-bus-style command link (`rear-panel-io`'s Master/Slave Mode Switch requirement) over one of the RJ45 cable's 4 twisted pairs. Per the user, stage distances between separate Kosmo systems make CAN-packet-derived timing too loose for real-time playback sync, so a dedicated clock pulse pair is wanted instead — avoiding a second cable run entirely by using one of the cable's already-spare pairs.

24 PPQN is the classic analog sync pulse rate (DIN sync / Korg SQ sync and similar), a natural fit for this kind of modular gear ecosystem.

## Goals / Non-Goals

**Goals:**
- Give Slave devices a tight, dedicated real-time clock source independent of CAN-bus packet jitter.
- Avoid adding a second cable between Kosmo systems on stage.

**Non-Goals:**
- Exact KOSMO connector pin assignment (which physical pins carry CAN vs. clock vs. unused) — still part of the broader open KOSMO pin-assignment TODO.
- Clock pulse electrical characteristics (voltage levels, drive strength for long stage cable runs) — hardware design detail, not a behavioral spec concern.

## Decisions

- **Pulse stream runs only while the playback clock is started**, matching classic analog sync convention (no pulses while stopped) and reusing the existing CAN Start/Stop commands as the thing that starts/stops the pulse stream too, rather than inventing a separate "clock enable" signal. Not explicitly confirmed by the user — a reasonable default, worth a quick sanity check like the Part-0 default was.
- **Pulse rate tracks live tempo, not a fixed/saved value.** Since tempo is already a hardware-live control (per `front-panel-controls`) that can change mid-song, the pulse rate must track it continuously rather than being fixed at song/part entry.

## Risks / Trade-offs

- [Risk] A long stage cable run on a reserved twisted pair still needs adequate signal integrity (the CAN pair's existing crosstalk/cabling-discipline concerns apply here too, now for 2 pairs instead of 1) → Mitigation: same mitigation already in place for the CAN pair — straight-through 8-conductor Cat5e/6 cabling discipline, no shortcuts with 4-wire cables.
