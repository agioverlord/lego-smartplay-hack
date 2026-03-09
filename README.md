# lego-smartplay-hack

Reverse-engineering notes and experiments for the LEGO SMART Play / SMART Brick platform.

## Project intent

This repo documents a hobbyist effort to:

1. Understand SMART Brick architecture and signaling
2. Analyze SMART Tags / Smart Minifigures interaction model
3. Reproduce or emulate tag-trigger behavior
4. Explore whether the SMART Brick can be made to play arbitrary/custom sounds

> Research-only intent. Do not use this project to violate laws, terms, or safety/privacy protections.

## What we know so far (publicly observed/reported)

- SMART Brick is a **2x4 form-factor interactive brick**.
- It appears to include a **custom ASIC** (often reported around 4.1 mm) and onboard firmware.
- Reported onboard components include:
  - accelerometer / motion sensing
  - light and/or color sensing
  - sound sensor (mic-class input)
  - LED output
  - miniature speaker + onboard synthesis/audio behavior
  - rechargeable battery
- Charging is reported as **wireless/inductive**, with a charger that takes **USB-C power**.
- SMART Tags and SMART Minifigures appear to carry IDs/behavior triggers that alter brick responses.
- Inter-brick communication is described in public reporting as LEGO proprietary **BrickNet** (Bluetooth-based).
- The positioning behavior appears near-field magnetic/coil based and may be proprietary rather than off-the-shelf NFC only.

## Working hypotheses

- Tag path may be one of:
  - **ID token only** (brick maps ID -> internal behavior)
  - **small payload** (brick applies parameters like mode/pitch/state)
  - **authenticated challenge-response** (harder replay/emulation)
- “Any sound” may require one of:
  - undocumented firmware features / hidden banks
  - protocol-level parameter abuse
  - firmware update/package reverse engineering (likely hardest)

## Initial tooling plan

- **NFC / near-field:** Proxmark3 (primary), Flipper (quick recon)
- **BLE:** nRF52840 sniffer + Wireshark
- **Mobile sanity checks:** NXP TagInfo / NFC Tools
- Optional later: SDR, logic analyzer, teardown microscope workflow

## Experiment roadmap

1. Baseline behavior matrix by tag/minifig/position
2. Capture and classify near-field and BLE traffic
3. Replay known-good sequences
4. Mutate fields and observe outcome changes
5. Determine whether custom sound path is trigger remap vs true audio injection

## Safety and legal notes

- Respect local law and platform terms.
- Avoid publishing sensitive keys/secrets if cryptographic material is discovered.
- Keep reverse engineering focused on interoperability, education, and personal experimentation.

## Status

Bootstrapped repo with architecture assumptions and plan. Next step: first captures and packet logs.
