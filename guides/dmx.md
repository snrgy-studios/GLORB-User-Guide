---
layout: default
title: DMX Control Guide
---

<div class="back-nav">
  <a href="/">← Back to Guide</a>
</div>

# DMX Control Guide

> **Important:** Before you start, make sure your GLORB is running the [latest firmware](/firmware). It lets you disable the Bluetooth Control module for smoother DMX output. Bluetooth requires WiFi sleep, which interferes with realtime light control.

## Overview
The GLORB is built on [WLED](https://kno.wled.ge/) firmware, which supports several protocols for realtime light control from computers and lighting interfaces. 

This guide shows you how to set up DMX control over WiFi, using E1.31 or Art-Net.

## Configuring DMX (E1.31/Art-Net)

1. Go to Settings → WLED Controls to access the WLED interface
    - Make sure your GLORB is [connected to WiFi](/setup)
2. (Optional) Go to Config → Usermods
    - Disable the Bluetooth Control module and press Save
3. Go to Config → Sync Interfaces
    - Choose your DMX settings and press Save (see below)
4. Reboot the GLORB
5. Enter the IP address of your GLORB in your DMX software
    - Find your IP in the SNRGY app under Settings → Info

## DMX Channel Mapping

WLED supports several DMX modes that can be selected in the Sync Interfaces settings. Below is a summary of the [WLED DMX Documentation](https://kno.wled.ge/interfaces/e1.31-dmx/). 

> **Important:** Do not disable WiFi sleep, even though the WLED documentation recommends it. Disable the Bluetooth module instead, as described above.

> **Note:** The GLORB animations have Effect Mode IDs starting from 187.

### Single RGB (3 channels)
All LEDs are set to the same color:
- Channel 1: Red
- Channel 2: Green
- Channel 3: Blue

### Single DRGB (4 channels)
All LEDs are set to the same color, with a master dimmer:
- Channel 1: Master Dimmer
- Channel 2: Red
- Channel 3: Green
- Channel 4: Blue

### Effect Mode (15 channels)
Control WLED effects via DMX:
- Channel 1: Master Dimmer
- Channel 2: Effect Mode ID
- Channel 3: Effect Speed
- Channel 4: Effect Intensity
- Channel 5: Effect Palette ID
- Channel 6: Effect Options
- Channel 7-9: Primary Color (RGB)
- Channel 10-12: Secondary Color (RGB)
- Channel 13-15: Tertiary Color (RGB)

### Multiple RGB (most common)
Three channels per LED, in sequence:
- LED 1: Red, Green, Blue
- LED 2: Red, Green, Blue
- and so on

This is the recommended mode for most DMX software, such as xLights and LedFx.

### WLED Documentation

For more detail and further options, see the [WLED DMX Documentation](https://kno.wled.ge/interfaces/e1.31-dmx/). 

## GLORB LED Map

The GLORB is configured as a 6x20 matrix with 120 addressable LEDs, running from left to right. Only 80 of these LEDs physically exist. The rest are "virtual" LEDs used for mapping.

![GLORB LED Map](/assets/images/ledmap.png)

When using DMX control with Multiple RGB mode, keep in mind:
- Each LED uses 3 channels (RGB)
- The full matrix is 120 LEDs = 360 channels
- LEDs are addressed sequentially from left to right
- Not all LED positions are active (see map above)

For best results, set up your DMX software to match this 6x20 matrix layout. The LED map above shows which positions are active (blue) and inactive (black).