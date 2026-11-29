## Why

`front-panel-controls`'s Mode LED only had two states (solid green/red), with no indication of the boot sequence where the Nano is powered and scanning the panel before the Pi has finished loading and established its link with it. Blinking the status LED during this gap is an already-proven pattern elsewhere in the Kosmo system (`kosmo.uno.5-channel-sampler` blinks its bank-indicator LED before its Pi handshake completes) — reusing it gives the user a clear "still booting" signal instead of a dark or misleadingly-solid LED.

## What Changes

- Until the Pi has finished loading and the Nano↔Pi link is established, the Nano blinks the Mode LED at a 500ms interval (RGB LED, so this is independent of the eventual Play/Edit color).
- Once the link is established, the Mode LED stops blinking and shows the normal solid color for the current mode (green, since the device always boots into Play mode's setlist list per `play-mode-ui`).

## Capabilities

### New Capabilities
_None._

### Modified Capabilities
- `front-panel-controls`: Mode LED Indicates Active Mode gains a boot-blink state.

## Impact

- **Firmware**: the Nano needs to blink the Mode LED locally (it already owns LED output) before it has heard from the Pi at all, independent of any Pi-sent LED command — this is the one Mode LED state the Nano decides on its own rather than relaying from the Pi.
