## Context

The prior change (`2026-11-29-add-mode-led-boot-blink`) flagged the discrepancy but kept the user-specified 500ms rather than the sampler's actual 150ms, since at the time the user had explicitly asked for 500ms. Now aligned: 150ms, matching `kosmo.uno.5-channel-sampler`'s `BANK_BLINK_INTERVAL` pre-handshake value.

## Decisions

- **150ms, not 300ms.** The sampler's 300ms rate only applies *after* its Pi handshake (bank-change acknowledgment feedback) — a different behavior with no equivalent on this device's Mode LED. Only the pre-handshake 150ms value is the relevant one to align with.
