---
layout: default
title: WLED Sync Guide
---

<div class="back-nav">
  <a href="/">← Back to Guide</a>
</div>

# Understanding WLED Sync

Sync lets multiple GLORBs on the same network share colors and effects. When it is enabled, a change made on one GLORB is applied to all the others.

> **Note:** Sync passes on the changes you make, such as a new effect or color. Each GLORB still generates its pattern on its own.

## How It Works

GLORBs communicate using UDP messages to share updates about:
- Current colors and effects
- Brightness levels
- Effect settings

## Sync Settings

Detailed sync settings are under Settings → WLED Controls → Config → Sync Interfaces. Restart your GLORB after changing them.

### Sync Groups

Create independent clusters of GLORBs using sync groups. Assign each device a group number (1-8) to control which GLORBs sync together.

Each GLORB can be set to:
- **Send & Receive:** Broadcasts and responds to updates (default)
- **Receive Only:** Only listens for updates
- **Send Only:** Only broadcasts changes

### Important Settings
- **Send notifications on direct change:** Sets whether sync is on by default after a reboot
- **UDP packet retransmissions:** How many times each update is sent to the other devices
  - Higher (3-5): More reliable, but uses more bandwidth
  - Lower (0-2): Faster, but updates can get lost 

<div class="img-center">
    <img src="/assets/images/sync_setup.jpeg" alt="WLED Sync Settings">
</div>

## Troubleshooting

If sync isn't working properly:
- Make sure all GLORBs are on the same network
- Turn sync off and on again
- Restart the app and the GLORBs
- Increase UDP retransmissions if sync is unreliable
- Check that your router allows broadcast traffic between devices

> **Remember:** Sync works best on a stable network.