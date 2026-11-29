## Why

The previous change used 500ms for the Mode LED's boot-blink, picked by the user without checking the actual value in the referenced `kosmo.uno.5-channel-sampler`. That repo's pre-handshake blink (`kosmo-5ch-sampler.ino`: `BANK_BLINK_INTERVAL = initialized ? 300 : 150`) is actually 150ms before the Pi handshake completes. Aligning to the real value keeps this device consistent with the rest of the Kosmo system.

## What Changes

- Mode LED boot-blink interval: 500ms → 150ms, matching `kosmo.uno.5-channel-sampler`'s pre-handshake blink rate.
- The sampler's 300ms *post*-handshake rate is for a different purpose (bank-change acknowledgment feedback) with no equivalent here — not adopted, since this device has no analogous post-boot blink behavior to align.

## Capabilities

### Modified Capabilities
- `front-panel-controls`: Mode LED Indicates Active Mode's boot-blink interval value.

## Impact

- **Firmware**: trivial constant change in the Nano's boot-blink logic.
