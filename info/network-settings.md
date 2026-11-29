---
layout: default
title: Network Settings Guide
---

<div class="back-nav">
  <a href="/">← Back to Guide</a>
</div>

# Network Settings Guide

## Overview

Your GLORB connects to your network over WiFi, so you can control it remotely and sync it with other devices. This guide covers its network settings.

## WiFi Configuration

### Initial WiFi Setup

When you first set up your GLORB, you'll need to connect it to your WiFi network. Follow our [detailed setup guide](/setup) for step-by-step instructions, or use this quick overview:

1. Power on your GLORB
2. Use the SNRGY app to scan for your device via Bluetooth
3. Select your device and go to the Modes tab to scan for WiFi networks
4. Select your network, enter your password and wait for the connection

### Accessing WiFi Settings

To change your GLORB's network connection:

1. Open the SNRGY app and select your device
2. Go to Settings → WLED Controls
3. Select the "Config" tab
4. Open "WiFi Setup"

Here you can:
- Change the WiFi network name and password
- Set a static IP address
- Set up remote control via ESP-NOW

> **Important:** Leave the WiFi sleep settings unchanged, as they are required for Bluetooth functionality.

## Network Troubleshooting

If your GLORB won't connect to WiFi:

1. **Network credentials:** Check that the WiFi name and password are correct
2. **Signal strength:** Move your GLORB closer to your router
3. **Network compatibility:** Make sure your network uses 2.4GHz (the GLORB doesn't support 5GHz)
4. **Router settings:** Check whether your router blocks new devices or multicast traffic
5. **Static IP:** Set a static IP address (see below)

## Static IP Address Configuration

A static IP address is a fixed address that doesn't change. A dynamic address may change each time your GLORB connects to the network. We recommend a static IP if you:
- Use Home Assistant or other smart home integrations
- Have multiple GLORBs that sync together
- Experience connection delays or dropouts

### Instructions

You can set a static IP address in one of two ways.

**Option 1: GLORB WiFi settings**

- Open Settings → WLED Controls → Config → WiFi Setup
- Find "Static IP (leave at 0.0.0.0 for DHCP)"
- Enter your GLORB's current IP address, shown at the top of the page or in the device settings. For example, if it shows "192.168.1.182", enter exactly that
- Click "Save & Connect" to apply

**Option 2: Your router settings**

- Open your router's admin interface (see your router's manual)
- Look for "DHCP Reservation" or "Static DHCP" settings
- Add a new reservation using:
  - IP Address: Your GLORB's current IP address
  - MAC Address: Found in GLORB's Settings → About section

> **Note:** Write the MAC address with colons between each pair of characters. For example, "1051db2dd290" becomes "10:51:DB:2D:D2:90".

## Getting Help

If you still have network issues:
- Check our [Troubleshooting Guide](/troubleshooting)
- Visit our [Community Forum](https://discord.com/invite/hnQ5V2GNjh)
- Review [Known Issues](/known-issues) for reported problems
