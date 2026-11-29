---
layout: default
title: Smart Home Integration
---

<div class="back-nav">
  <a href="/">← Back to Guide</a>
</div>

# Smart Home Integrations

> **Recommendation:** Set a static IP address for your GLORB before setting up smart home integrations. It makes the connection to automation systems more reliable. See the [Network Settings Guide](/info/network-settings#static-ip-address-configuration) for instructions.

## What Is Supported

The GLORB firmware is built on [WLED](https://kno.wled.ge/), so smart home integrations work through WLED. HomeKit is the exception: we added it ourselves.

| Platform | Supported | How |
|---|---|---|
| Home Assistant | Yes | WLED integration |
| HomeKit | Yes | Built into the GLORB firmware |
| Amazon Alexa | Yes | WLED Alexa emulation |
| Philips Hue | Color sync only | WLED Hue sync |
| Homey | Yes | WLED |
| Google Home | No | Not supported |

All integrations require the GLORB to be [connected to WiFi](/setup).

<details markdown="1" class="expandable-section">
<summary><h2>Home Assistant</h2></summary>

Home Assistant is supported through its WLED integration. A detailed step-by-step guide for this page is coming soon. In the meantime:

1. Make sure the GLORB is [connected to WiFi](/setup) on the same network as Home Assistant
2. In Home Assistant, go to **Settings** → **Devices & services**. The GLORB is usually discovered automatically as a WLED device
3. If it is not discovered, add the **WLED** integration manually and enter the GLORB's IP address

The GLORB appears as a WLED device, so you will not find "GLORB" or "SNRGY" in Home Assistant's list of integrations.
</details>

<details markdown="1" class="expandable-section">
<summary><h2>HomeKit</h2></summary>

### Prerequisites

- **Firmware Version:** Make sure your GLORB is running firmware release 0.14.4-GLORB.1.2 or later. To update, see the [firmware update guide](/firmware).

### GLORB Setup

1. Open the SNRGY app on your mobile device
2. Go to **Settings** → **WLED Controls** → **Config** → **Usermods**
3. Scroll down to the **HomeKit** section
4. Check the **Enable** box
5. Press **Save**
6. Wait for your GLORB to reboot

### HomeKit Setup

1. Open the **Home** app on your iOS device
2. Tap **Add Accessory**
3. Scan the QR code below or enter the setup code manually
4. Follow the on-screen instructions to finish the setup

> **Note:** This is not a certified HomeKit implementation. You will see a warning about this during setup, and you can safely press **"Add Anyway"** to continue.

<div class="homekit-image-container">
    <img src="/assets/images/homekit/homekit.jpeg" alt="HomeKit Integration">
</div>

</details>

<details markdown="1" class="expandable-section">
<summary><h2>Amazon Alexa</h2></summary>

The GLORB can be controlled with Amazon Alexa through WLED's built-in Alexa emulation. You need an Echo device for the setup. 

### GLORB Setup

1. Go to WLED Controls → Config → Sync Interfaces
2. Find the "Alexa Voice Assistant" section
3. Enable "Emulate Alexa device"
4. Enter the name you want to use in the "Alexa invocation name" field
5. Set the number of presets to 0 for best performance (see below)
6. Save the configuration
7. Restart your GLORB to apply the changes

<div class="img-center">
    <img src="/assets/images/wled-alexa.png" alt="WLED Alexa Integration">
</div>

### Preset Control

To control GLORB presets with Alexa, enable preset emulation in the Alexa settings. This creates a virtual device for each of the first 1-9 presets in your preset list. We recommend keeping it disabled, as it can be unreliable.

If you do use presets, manage their IDs and names under WLED Controls → Presets. Use simple, clear names that Alexa can understand. 

<div class="img-center img-narrow">
    <img src="/assets/images/wled-presets.png" alt="WLED Presets">
</div>

### Alexa Setup

Once the GLORB is configured, add it in the Alexa app:

1. Open the Alexa app on your mobile device
2. Set up your Echo device (if not already paired)
3. Tap "Devices" at the bottom of the screen
4. Tap the "+" (plus) icon in the top right corner
5. Select "Add Device"
6. Scroll down and select "Other" at the bottom of the list
7. Choose "WiFi"
8. Press "Discover Devices" and wait while Alexa searches
9. Your GLORB appears with the name you configured
10. Follow the on-screen instructions to complete the setup

<br>

<div class="image-grid">
    <img src="/assets/images/alexa/alexa2.png" alt="Alexa Setup Step 2">
    <img src="/assets/images/alexa/alexa3.png" alt="Alexa Setup Step 3">
</div>

### External Links

For a video walkthrough of setting up WLED devices with Alexa, see this guide by Chris Maher:

<div class="video-embed">
    <iframe src="https://www.youtube.com/embed/3WrfmZXny7c" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

</details>

<details markdown="1" class="expandable-section">
<summary><h2>Philips Hue</h2></summary>

This feature makes your GLORB follow the color of one of your Hue lights. It does not let you control the GLORB from the Hue app.

For more about this integration, see the [WLED Knowledge Base](https://kno.wled.ge/interfaces/philips-hue/).

### GLORB Setup

1. Go to WLED Controls → Config → Sync Interfaces
2. Scroll down to the "Philips Hue" section
3. Enter the IP address of your Hue bridge
4. Enter the Light ID of your Hue light
   > Note: Newer versions of the Hue app no longer show light IDs in the "About" section. To find the ID, we recommend the **Hue Config Viewer** app, available on the [Play Store](https://play.google.com/store/apps/details?id=com.life4hue.hueconfigviewer) and [App Store](https://apps.apple.com/app/id1145977453).
5. Press Save and reboot the GLORB

<div class="img-center">
    <img src="/assets/images/wled-philips-hue.png" alt="WLED Philips Hue Integration">
</div>

</details>

<details markdown="1" class="expandable-section">
<summary><h2>Homey</h2></summary>

Homey is supported through WLED. A step-by-step guide for this page is coming soon.
</details>

<details markdown="1" class="expandable-section">
<summary><h2>Google Home</h2></summary>

Google Home is not supported.
</details>

<details markdown="1" class="expandable-section">
<summary><h2>Other Platforms</h2></summary>

Because the GLORB runs WLED, platforms and apps that support WLED devices will generally work with it. See the [WLED Documentation](https://kno.wled.ge/) for the available interfaces.
</details>
