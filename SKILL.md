---
name: car-wheel-buttons
description: Add steering-wheel button control to Harness Maxxing on an Android head unit or tablet in a car: 1 press reads the last answer, 2 presses start dictation, 1 press while recording stops and sends. Use when the user wants hands-free voice control from a car, headset or remote button that reaches the browser as a key.
---

# Car wheel buttons for Harness Maxxing

A small customization of the Harness web interface (not an extension: it changes the product's front end). It adds one module, `web/src/features/voice/wheelkey.ts`, imported from `web/src/main.tsx`.

## Behaviour

- 1 press: plays the last answer aloud (press again to stop)
- 2 presses within 400 ms: starts dictation on the composer microphone
- 1 press while recording: stops and sends at once (needs the "send voice notes directly" setting)
- Android only, never inside a text field; keys handled: Tab, arrows, Enter (not on a focused button), media keys, HeadsetHook, Call, Unidentified.

## Install (for Claude: follow the skill `maxxing-customize`)

1. Check first that the interface has `[data-voice-button]` on the microphone button and `[data-testid="answer-listen"]` on the Listen button under answers (grep `web/src`). The second one is not in every version: if missing, adapt the selector in the patch before applying.
2. `cd /opt/claude-maxxing && git apply --check <this folder>/wheelkey.patch`, then `git apply`.
3. `maxxing custom build`, then `maxxing custom save "Car wheel buttons" --why "steering-wheel button drives voice replies"`.
4. Tell the user to reload the app on the head unit. Mention that the exact key the unit sends was never measured: if nothing happens, read `localStorage.wheelkey_last` (key|code|keyCode|time) after a press and add that key to the `KEYS` set.

## Remove

`maxxing custom drop <id of the customization>`, then rebuild.

## Notes

No network call, no key, nothing leaves the device. Do not enable an always-listening wake word on such a unit: it kept the audio route in "communication" mode and silenced the whole device.
