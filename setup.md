---
layout: default
title: Initial Setup
---

<div class="back-nav">
  <a href="/">← Back to Guide</a>
</div>

# Setting Up Your GLORB

## First-Time WiFi Connection

### Bluetooth
<div class="platform-card">
    <h3>📱 Using SNRGY App</h3>
    <ol>
        <li>Open the SNRGY app (<a href="https://apps.apple.com/us/app/snrgy/id6587549578">iOS</a> or <a href="https://play.google.com/store/apps/details?id=com.snrgy.studio&pli=1">Android</a>) and select your device on the start screen</li>
        <li>Go to Modes → Connect to WiFi</li>
        <li>Wait for the WiFi scan to complete</li>
        <li>Choose your network and enter your password</li>
        <li>Wait for connection (see <a href="#verifying-connection">Verifying Connection</a>)</li>
    </ol>
</div>

### GLORB Access Point
<div class="platform-card">
    <h3>🤖 Using WLED</h3>
    <ol>
        <li>Plug in your GLORB. It creates its own WiFi access point (AP)</li>
        <li>Connect to <code>WLED-AP</code> (or <code>GLORB-AP</code>) in your WiFi list
            <ul>
                <li>Password: <code>wled1234</code> (or <code>glorb1234</code>) if prompted</li>
            </ul>
            <div class="img-center"><img src="/assets/images/wled-ap.png" alt="WLED Access Point"></div>
        </li>
        <li>Click "WiFi Settings" in the popup that appears
            <ul>
                <li>Go to <code>http://4.3.2.1</code> in a browser if not automatically redirected</li>
            </ul>
            <div class="img-center"><img src="/assets/images/wled-welcome.png" alt="WLED Welcome Screen"></div>
        </li>
        <li>Enter your network name (SSID) and password under "Connect to existing network". Press "Save & Connect", then reconnect your phone or computer to your home network.
            <ul>
                <li>Leave all other settings as they are, especially the WiFi sleep settings</li>
            </ul>
            <div class="img-center"><img src="/assets/images/wled-wifi.png" alt="WLED WiFi Settings"></div>
        </li>
        <li>Wait for connection (see <a href="#verifying-connection">Verifying Connection</a>)</li>
    </ol>
</div>

## Verifying Connection

<div class="platform-card">
    <h3>📱 Using SNRGY App</h3>
    <ol>
        <li>Restart the SNRGY app</li>
        <li>Select your device and go to Settings (⚙️)</li>
        <li>Look for an IP address in the info section
            <ul>
                <li>IP address listed: the GLORB is connected</li>
                <li>No IP address: repeat the connection steps</li>
            </ul>
        </li>
    </ol>
    <p>Once connected, you can also open the GLORB in a browser at <code>http://[IP_ADDRESS]</code>, or find it in the <a href="https://play.google.com/store/apps/details?id=ca.cgagnier.wlednativeandroid&hl=en">WLED Native app</a>.</p>
</div>

## Changing WiFi Network

<div class="platform-card">
    <h3>🔁 New Router, New Password or New Home</h3>
    <ul>
        <li><strong>Using the SNRGY app:</strong> connect over Bluetooth and repeat the steps under <a href="#bluetooth">Bluetooth</a> to choose the new network</li>
        <li><strong>Without the app:</strong>
            <ol>
                <li>Unplug the GLORB, wait a few seconds and plug it back in</li>
                <li>When the GLORB cannot reach its old network, it opens its own access point again. Look for <code>WLED-AP</code> (or <code>GLORB-AP</code>) in your WiFi list</li>
                <li>Follow the steps under <a href="#glorb-access-point">GLORB Access Point</a> to enter the new network name and password</li>
            </ol>
        </li>
        <li>If the old network is still available, you can also switch networks in WLED Controls → Config → WiFi Setup</li>
    </ul>
    <p>Smart home integrations may need to be set up again after the GLORB joins a new network.</p>
</div>

## Troubleshooting Connection Issues

<div class="platform-card">
    <h3>⚠️ Common Issues</h3>
    <ul>
        <li>Make sure you have Bluetooth enabled</li>
        <li>Restart your GLORB, the app, or both</li>
        <li>Check that your WiFi password is correct</li>
        <li>Make sure your network is 2.4GHz (5GHz networks are not supported)</li>
        <li>See our full <a href="/troubleshooting#connection-issues">troubleshooting guide</a></li>
    </ul>
</div> 