---
layout: default
title: WLED Controls Guide
---

<div class="back-nav">
  <a href="/">← Back to Guide</a>
</div>

# Understanding WLED Controls

## Overview

The GLORB is powered by [WLED](https://kno.wled.ge/), an open source lighting control system. WLED's built-in effects are designed for LED strips and flat panels, so we've adapted a selection of them for the GLORB's spherical shape. This lets the patterns flow smoothly across the curved surface.

## Where Are All the Effects?

- The SNRGY app shows the effects we have made or adapted for the GLORB's shape. This is a smaller set than the full WLED collection.
- WLED's full collection of 180+ effects is under **Settings → WLED Controls → Effects**. Many of them are designed for LED strips and may look different on a sphere.
- There is no community library in the app at the moment. To share your own presets with someone, [back up your presets](/troubleshooting#backup-and-restore-presets) and send them the `presets.json` file, which they can restore on their GLORB.

## WLED Controls

WLED's web interface gives you settings and controls beyond those in the SNRGY app. To open it:

1. Open the SNRGY app and select your device
2. Go to Settings → WLED Controls
3. You'll see tabs for Colors, Effects, and Presets at the bottom of the page
4. Select "Config" to see all available settings

The most important settings are listed below. We recommend leaving any setting not mentioned here at its default value.

### WiFi Setup
Configure your GLORB's network settings:
- Change the WiFi network name and password
- Set a static IP address if needed

> **Important:** Leave the WiFi sleep settings unchanged, as they are required for Bluetooth functionality.

### LED Preferences
Customize how your GLORB behaves:
- Set the default boot mode (on or off)
- Set the default brightness level when powered on
- Choose which animation plays when your GLORB starts up:
    1. Find the preset ID number in your preset list
    2. Enter that ID in "Apply preset ___ at boot"

> **Note:** If you can't save changes, change "Maximum Current" from 0 to 5000 first.

<div class="img-center">
  <img src="/assets/images/wled-default-boot.png" alt="WLED Default Boot Setting">
</div>

### Sync Interfaces
Set up external control options:
- Create different sync groups or adjust sync settings (see [WLED Sync](/info/wled-sync))
- Connect to smart home systems (see [Smart Home Integrations](/guides/smart-home))
- Enable DMX control for professional lighting setups (see [DMX Control](/guides/dmx))

### Time & Macros
Automate your GLORB:
- Set your local timezone
- Create schedules to automatically change presets at specific times

### Usermods
Advanced settings:
- Fine-tune sound reactivity sensitivity and response
- Toggle Bluetooth functionality
    - Disabling Bluetooth may help resolve [DMX control issues](/guides/dmx)

### Security & Updates
Manage your device:
- Reset to factory settings if needed (see [Factory Reset Instructions](/troubleshooting#factory-reset-instructions))
- Update firmware manually (see [Firmware Updates](/firmware#web-installer))
- Back up and restore your presets (see [Backup and Restore Presets](/troubleshooting#backup-and-restore-presets))

