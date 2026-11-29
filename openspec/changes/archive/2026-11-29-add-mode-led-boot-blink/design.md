## Context

`kosmo.uno.5-channel-sampler` (`kosmo-5ch-sampler.ino`) blinks its bank-indicator LED before its Pi handshake completes (`BANK_BLINK_INTERVAL = initialized ? 300 : 150`, where `initialized` flips true once the Pi's bank-ack round-trip matches) — the same general idea the user wants here: a status LED blinks to say "not ready yet," and stops once the Pi side is confirmed up. Note the actual interval values in that repo are 150ms (pre-handshake) / 300ms (post-handshake, bank-change feedback), not 500ms — the user specified 500ms for this device directly; only the pattern (blink until handshake, then go solid) is being reused, not the exact numbers.

## Goals / Non-Goals

**Goals:**
- Give a clear "still booting" signal on the one status LED the Nano already owns, reusing a proven pattern instead of inventing a new one.

**Non-Goals:**
- The exact Nano↔Pi handshake protocol (what "established" means at the byte level) — still covered by the broader open "Nano↔Pi serial protocol" TODO in `firmware/README.md`.

## Decisions

- **500ms blink interval**, as specified by the user — not copied from `kosmo.uno.5-channel-sampler`'s actual 150/300ms values, just the same blink-until-handshake pattern.
- **This is the one Mode LED state the Nano decides locally.** Every other LED state (solid Play/Edit color) is presumably commanded by the Pi (per `firmware/README.md`: "the Nano has no tempo/mode state of its own"), but the Nano obviously can't wait on a Pi command to know the Pi isn't ready yet — so the boot-blink has to be the Nano's own default/fallback behavior until it hears from the Pi at all.

## Risks / Trade-offs

- [Risk] None significant — this only affects the boot window before normal operation begins.
