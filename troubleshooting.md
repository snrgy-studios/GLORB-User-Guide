---
layout: default
title: Troubleshooting
---

<div class="back-nav">
  <a href="/">← Back to Guide</a>
</div>

# Troubleshooting Guide

> This guide covers common GLORB issues and how to solve them. If you need more help, email our support team at [support@glorb.me](mailto:support@glorb.me). We want your GLORB to work perfectly, and we appreciate your patience while we sort things out. 

## Try These First

These steps solve most problems, including the app not connecting, settings not saving and parts of the GLORB staying dark.

1. **Power cycle:** unplug the GLORB, wait a few seconds and plug it back in. Close and reopen the app.
2. **Try another power adapter** with the same specs (5V/3A). See [Power and Cable](#power-and-cable).
3. **Update the firmware** in the SNRGY app, if a newer release is available. See [Firmware Updates](/firmware#snrgy-app). This keeps your presets and settings.
4. **Reinstall the firmware** with the [Web Installer](/firmware#web-installer) if the problem remains. This resets the GLORB completely and clears corrupted settings.
   - It also erases your presets and WiFi settings. [Back up your presets](#backup-and-restore-presets) first if you want to keep them.

## Connection Issues

### GLORB Not Found in App (Bluetooth)
- Make sure Bluetooth is enabled on your device
- Allow location services for the app
- Power cycle the GLORB (unplug and plug back in) and restart the app
- Disconnect any other devices that might be connected to the GLORB by switching their Bluetooth off and on

### No Access Point (AP) in WiFi List
- Power cycle the GLORB and wait for a full boot
- Turn WiFi off and on on your phone or computer to refresh the network list
- Check whether the GLORB is already [connected to WiFi](/setup). The access point turns off once it is

### Connection Failed
- Check that you're using the correct WiFi network and password
- Check that you're connecting to a 2.4GHz WiFi network (5GHz networks are not supported)
  - Most routers support both 2.4GHz and 5GHz, but you may need to check in the router settings that 2.4GHz is switched on.  
- Turn off VPNs and anything else that might interfere with the network

### GLORB Found but Won't Respond or Keeps Disconnecting
1. Power cycle the GLORB and restart the app
2. In the SNRGY app, select the GLORB, open its Settings tab and tap **Clear Cache**
3. Reconnect it to WiFi through the [GLORB Access Point](/setup#glorb-access-point)
4. If it still doesn't respond, reinstall the firmware with the [Web Installer](/firmware#web-installer)

### New Router or Changed WiFi Network
- See [Changing WiFi Network](/setup#changing-wifi-network)

## Performance Issues

### GLORB does not start
- The power supply may be faulty. Try another one with the same specs (5V/3A)
- Check whether the app finds the GLORB, or whether its access point (AP) appears in your WiFi list. If so, the GLORB is running but not lighting up. 
- Reinstall the firmware with the [Web Installer](/firmware#web-installer). If the Web Installer does not recognise the GLORB, it is probably not booting at all. 
- If it still doesn't work, contact [support](mailto:support@glorb.me) and we will replace your unit.

### GLORB starts by itself

There are two causes, and the same setting solves both:

- **After a power cut:** by default the GLORB turns on whenever it gets power, even if it was off before.
- **Randomly:** a [known firmware issue](/known-issues#random-crashes-and-reboots) can make the GLORB crash and reboot. It then turns on as if it had just been plugged in. A fix is coming in an upcoming firmware update. It is not included in release 0.14.4-1.3, so updating to that version will not solve it.

Until then, set the GLORB to stay off when it gets power:

- In the SNRGY app, open the **Settings** tab and turn off **Turn LEDs on after power up/reboot**

With this setting the GLORB also stays off when you plug it in or switch it on at the wall. Turn it on from the app instead.

### Part of the GLORB Is Dark

- **A whole half, a section or several triangles are dark:** this is usually corrupted settings and not a hardware fault. Reinstall the firmware with the [Web Installer](/firmware#web-installer) before anything else.
- **One triangle is lit but dimmer than the rest:** the LED has most likely come loose from its holder. See [How to Fix a Loose LED](/guides/repair#how-to-fix-a-loose-led) and contact support first, since the fix requires opening the GLORB.
- **Still dark after reinstalling the firmware:** contact [support](mailto:support@glorb.me) with a photo or short video and your order number.

### GLORB Flickers/Freezes/Crashes
- The power supply may be faulty. Try another one with the same specs (5V/3A)
- If you use a USB-C extension cable, remove it and plug the GLORB straight into the power adapter. See [USB-C Extension Cables](#usb-c-extension-cables)
- [Update the firmware](/firmware) and check the [Release Notes](/releases) for known issues
- Turn off smart home integrations and sync to see whether the issue goes away

## Power and Cable

### Power Requirements
- The GLORB is powered through its USB-C cable and needs a 5V/3A supply
- It has no built-in battery, so it must stay plugged in while in use
- Any USB-C adapter, power strip or power bank that delivers 5V/3A will work. A weaker supply can cause flickering, freezing or a GLORB that won't start
- You can switch the GLORB on and off with a wall switch or smart plug. It turns on when it gets power unless you have changed the [boot setting](/info/wled-controls#led-preferences). To power it from a ceiling outlet, see [Ceiling Mounting](/guides/ceiling-mount)

### USB-C Extension Cables
- Avoid USB-C extension cables. They lower the voltage that reaches the GLORB, which can cause flickering, colors that look off at high brightness, freezing and random restarts
- If you need more reach, keep the power adapter close to the GLORB and use a regular mains extension cord to the adapter
- If you must use a USB-C extension, choose a short one (about 1 m / 3 ft or less) that is rated for at least 3A

### The Included Power Adapter Doesn't Work
- Test the GLORB with another 5V/3A adapter to confirm the adapter is the problem
- Contact [support](mailto:support@glorb.me) with your order number and we will help you with a replacement

### Broken USB-C Plug or Cable
- The cable is attached to the electronics inside the GLORB and cannot be unplugged and swapped
- A broken USB-C plug at the end of the cable can be replaced. There are two options:
  - **Phone repair shop:** a local repair shop can usually cut the cable and solder on a new connector for you
  - **Do it yourself:** cut the cable and fit a solderless USB-C terminal connector, which clamps onto the wires without soldering
- Damage that happens after delivery is not covered by the warranty, but contact [support](mailto:support@glorb.me) with a photo and we will advise on the repair

## App Features

### Library, Playlists or Palettes Missing or Not Saving
1. In the SNRGY app, select your GLORB, open its Settings tab and tap **Clear Cache**. This makes the app load palettes, effects and presets from the GLORB again
2. If that doesn't help, reinstall the app and reconnect to your GLORB
3. If they are still missing, [back up your presets](#backup-and-restore-presets) and reinstall the firmware with the [Web Installer](/firmware#web-installer)

### Sync Feature
- Make sure all GLORBs are on the same network
- Turn sync off and on again
- Restart the app and the GLORBs
- Increase [UDP retransmissions](/info/wled-sync#sync-settings) if sync is unreliable
- Check that your router allows broadcast traffic between devices

### Scheduling Feature
- Scheduling needs WiFi and location services. Set your location in the device settings so the GLORB gets the correct local time. 
- You might need to restart the app after setting the location. 
- To check, go to WLED Controls → Config → Time & Macros. The time should be correct, and your events should be listed under "Time-controlled presets"

## Factory Reset Instructions

> The most reliable way to factory reset and update your GLORB is the [Web Installer](/firmware#web-installer). It resets both the firmware and everything stored on the device. 

### Using GLORB Web Installer
- You will need a computer with a USB-C port and the Chrome or Edge browser
- Go to the [Web Installer](/firmware#web-installer) section and follow the instructions

### Using WLED Controls
1. Go to Config → Security & Updates
2. Check the "Factory Reset" box
3. Click "Save" and wait for the GLORB to restart

**Note:** This deletes all presets. [Back up and restore your presets](#backup-and-restore-presets) if you want to keep them.

## Backup and Restore Presets

### Using WLED Controls

#### Backup Presets
- Go to Config → Security & Updates
- Click "Backup presets" to download a presets.json file with all your presets

#### Restoring Presets
- Go to Config → Security & Updates
- Click "Choose File" and select the presets.json file you downloaded
- Upload it and wait for it to finish

## Still Need Help?
- Visit our [Community Forum](https://discord.com/invite/hnQ5V2GNjh)
- Email: [support@glorb.me](mailto:support@glorb.me)

### What to Include in Your Email

We can help much faster if your first email includes:

- Your order number
- What you have already tried from this page
- A photo or short video of the problem
- Your phone or tablet model, and whether you use iOS or Android
- The firmware version, if you know it