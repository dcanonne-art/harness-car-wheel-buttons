# Car wheel buttons for Harness Maxxing

**My car is now an extension of my office.**

I run a small joinery and fit-out business and spend a large part of my week driving between sites, suppliers and the workshop. That used to be dead time, or worse, time with a phone in my hand. Now an Ottocast T-box runs Harness Maxxing on the dashboard, with my main session on screen. The phone button on the steering wheel:

- 1 press: reads the last answer aloud
- 2 presses (under 400 ms): starts dictation
- 1 press while recording: stops and sends

"Ok Google" on my phone still handles calls and texts, my music keeps playing (it only ducks while I record), and I answer my pending decisions by voice (see the companion project `harness-arbitrages`).

**Before:** phone in hand at the lights, voice notes recorded and forgotten, questions waiting until I was back at a desk. **After:** hands on the wheel.

## What did not work

The wake word. Keeping the microphone open all the time left the unit's audio route in "communication" mode and everything went silent until I recorded a real voice note. So there is no continuous listening, only the button.

## How it works

The wheel button reaches the WebView as an ordinary navigation key (focus jumps onto the Play icon): no root, no extra app. `wheelkey.ts` listens to `keydown` in the capture phase, Android only, never in a text field, and filters Tab, arrows, Enter, media keys, HeadsetHook, Call. First press: 400 ms timer, then click on the last Listen button; second press in the window: Enter on the microphone button; press while recording: stop and send.

## Install

This is a customization of the interface, packaged as a skill. Put this folder in `.claude/skills/car-wheel-buttons/` and ask Claude to apply it (`SKILL.md` has the steps, `wheelkey.patch` the code).

## Limits

- The exact keycode was never measured (no logcat on the unit), so the filter is wide. What the button sends depends on your head unit.
- The Listen button selector comes from my own Copy / Listen buttons under answers; adapt it if yours differ.
- Tested on one unit and one Speakerphone microphone only.
- Idea: this could be a native option, Settings -> Voice -> "Hardware buttons", with a key-learning mode.

## What it sends where

Nothing. No network call, no key, no external service.

MIT licence.
