---
layout: default
title: Known Issues
---

<div class="back-nav">
  <a href="/">← Back to Guide</a>
</div>

# Known Issues

This page lists currently known issues with GLORB hardware, firmware, and apps. For solutions to common problems, see our [Troubleshooting Guide](/troubleshooting).

## Important Notice

Before reporting an issue, please make sure you are running the latest versions:

### Check Your Versions
1. **GLORB Firmware**: [Update to the latest version](/firmware)
2. **Mobile Apps**: See [Getting Started](/#getting-started) for app downloads

See our [Release Notes](/releases) for details on the latest improvements and fixes.

## Hardware Issues

### Loose Panels
- Panels can come loose during shipping
- Panels can be reattached without opening the GLORB. See the [Repair Guide](/guides/repair#how-to-fix-a-loose-panel) for instructions
- Panels are held in place by tabs only. There is no adhesive, so do not glue or tape them
- If your GLORB arrived with loose panels and you cannot get them to snap in, email [support@glorb.me](mailto:support@glorb.me) with a photo and your order number

### Dark Sections and Dead LEDs
- If a whole half, a section or several triangles are dark, reinstall the firmware with the [Web Installer](/firmware#web-installer) first. This is usually corrupted settings and not a hardware fault
- If an LED is lit but noticeably dimmer than the rest, it has most likely come loose inside rather than failed. See the [Repair Guide](/guides/repair#how-to-fix-a-loose-led) for how to fix it
- A single LED that stays dark after reinstalling the firmware can be caused by a faulty LED or an assembly error. Email [support@glorb.me](mailto:support@glorb.me) with a photo and your order number

## Firmware

### Random Crashes and Reboots
- The GLORB may crash and reboot at random or under heavy load (for example frequent app requests)
- After a reboot the GLORB turns on by itself, even if it was off before
- This is caused by memory fragmentation in the firmware. A fix is coming in an upcoming firmware update. It is not included in release 0.14.4-1.3
- **Workaround**: If the reboots disturb you, set the GLORB to stay off when it starts:
  - In the SNRGY app, open the **Settings** tab and turn off **Turn LEDs on after power up/reboot**

### HomeKit Shows "No Response"
- After the GLORB reconnects to WiFi, Apple Home can show it as "No Response"
- If you remove the GLORB from Apple Home while it is in this state, it cannot be found and added again. Restarting or factory resetting does not clear this on the current firmware, so leave it in Apple Home
- A fix is coming in an upcoming firmware update

## Mobile App

### Library, Playlists or Palettes Missing or Not Saving
- Saved items can disappear from the app, or new ones fail to save
- See [Troubleshooting](/troubleshooting#library-playlists-or-palettes-missing-or-not-saving) for the fix

## Reporting Issues
Found a bug not listed here? Help us improve:
- Join our [Discord Community](https://discord.com/invite/hnQ5V2GNjh)
- Email [support@glorb.me](mailto:support@glorb.me)
