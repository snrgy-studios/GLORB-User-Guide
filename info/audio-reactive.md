---
layout: default
title: Audio Reactivity Guide
---

<div class="back-nav">
  <a href="/">← Back to Guide</a>
</div>

# Audio Reactivity Guide

## Overview
Your GLORB has a built-in microphone that lets it react to sound in real time. This works with animations designed to be audio-reactive.

These GLORB animations currently react to sound:
- Colorwaves
- Swirl
- Colorloop (firmware 0.14.4-1.3 or later)
- Running (firmware 0.14.4-1.3 or later)

Other animations do not react to sound, so pick one of these first. If you don't see Colorloop or Running reacting, [update the firmware](/firmware).

For a clear reaction, place the GLORB near the speaker and turn the volume up a little. To check that it works, stop the music: the animation should calm down within a few seconds.

More audio-reactive animations are coming in future updates!

> **Note:** We're aware of an issue where the Swirl effect occasionally stops responding to audio. As a temporary solution, we've added a "regular" non-reactive Swirl mode in the [latest firmware version](/firmware). A full fix is coming soon.

## Additional Audio-Reactive Effects

The WLED interface (see [WLED Controls Guide](/info/wled-controls)) has many more audio-reactive effects than the GLORB-optimized ones. To find them:
1. Look for the musical note (♪) icon next to the effect name
2. Use the audio-reactive filter in the effects list

These effects work, but they are not yet optimized for the GLORB's spherical shape.

## Adjusting Audio Settings

If audio reactivity isn't working as expected, go to **Settings → WLED Controls → Config → Usermods → AudioReactive** and adjust the settings below. 

> **Note:** These settings apply to all audio-reactive animations, but each animation may respond to them differently. 

### Config

**Squelch** – Filters out background noise (recommended: 4–6).
- Lower numbers make the mic more sensitive.
- Higher numbers ignore quiet sounds.

**Gain** – Boosts the incoming audio signal (recommended: 40–60).
- Increase if effects look too weak.
- Decrease if the lights “max out” too easily.

**AGC (Automatic Gain Control)** – Keeps volume levels balanced.
- Leave on Normal for most situations.

### Dynamics

**Limiter** – Prevents loud sounds from overwhelming the effects.
- Keep this switched ON.

**Rise** – How fast the lights respond to new sounds (recommended: 50–100 ms).
- Lower = snappier.
- Higher = smoother.

**Fall** – How long the lights take to fade after a sound (recommended: 800–1500 ms).
- Lower = quick fade.
- Higher = lingering trails.

### Frequency

**Scale** – Controls how frequencies are balanced.
- Square Root (Energy) is best for natural, balanced visuals.

### Quick Fix Tips

- If nothing reacts, lower Squelch or raise Gain.
- If the lights stay maxed out, lower Gain or raise Squelch.
- If effects look too jittery, increase Rise and Fall.
- If they lag too much, decrease Fall.

## Audio Sync Feature

You can synchronize multiple GLORBs to react to the same audio source! Only one GLORB needs an active microphone. It sends the audio data to the other GLORBs on your network.

### Setting Up Audio Sync

1. On the GLORB that will capture audio (the sender):
   - Go to WLED Controls → Config → Usermods
   - Find the AudioReactive section and set Sync mode to "Send"
   - Save settings and reboot the GLORB

2. On other GLORBs (the receivers):
   - Go to WLED Controls → Config → Usermods
   - Find the AudioReactive section and set Sync mode to "Receive"
   - Save settings and reboot the GLORB(s)

> **Note:** Audio sync requires your network to support multicast. If sync isn't working, check your router settings or try placing GLORBs closer to your WiFi router.
