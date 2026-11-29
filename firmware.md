---
layout: default
title: Firmware Updates
---

<div class="back-nav">
  <a href="/">← Back to Guide</a>
</div>

# Updating Your GLORB Firmware

> **Important:** Only install GLORB firmware. The files are named `GLORB_0.14.4-x.x.bin` and are listed in our [Release Notes](/releases). Standard WLED builds from the WLED website or GitHub, including newer WLED versions, are not made for the GLORB and can stop it from working.

## SNRGY App
<div class="platform-card">
    <h3>📱 Using the SNRGY App</h3>
    <ol>
        <li>Open the SNRGY app (<a href="https://apps.apple.com/us/app/snrgy/id6587549578">iOS</a> or <a href="https://play.google.com/store/apps/details?id=com.snrgy.studio&pli=1">Android</a>) and select your GLORB on the start screen</li>
        <li>Go to Settings (⚙️)</li>
        <li>Make sure the GLORB is connected to WiFi (see <a href="/setup#verifying-connection">Verifying WiFi Connection</a>)</li>
        <li>Go to Firmware updates and select the latest release</li>
        <li>Select the bin file under Assets (its name starts with <code>GLORB_</code>). Press Update and wait for completion</li>
    </ol>
    <p>Updating through the app keeps your presets and settings.</p>
</div>

## Web Installer
<div class="platform-card">
    <h3>🌐 Using the Web Installer</h3>
    <ul>
        <li>You will need a computer with a USB-C port and the Chrome or Edge browser. Phones, tablets and other browsers may not be able to connect to the GLORB
            <ul>
                <li>Keep your computer plugged into power during the update</li>
            </ul>
        </li>
        <li>Visit the <a href="https://snrgy-studios.github.io/GLORB-WebInstaller/">GLORB Web Installer</a> and follow the instructions
            <ul>
                <li>See our <a href="#" onclick="openVideoModal(); return false;">video guide</a> for a step-by-step walkthrough</li>
            </ul>
        </li>
        <li>The Web Installer erases everything on the GLORB, including presets and WiFi settings. <a href="/troubleshooting#backup-and-restore-presets">Back up your presets</a> first, and <a href="/setup">connect to WiFi</a> again afterwards</li>
    </ul>
</div>

## Installed the Wrong Firmware?

<div class="platform-card">
    <h3>🛟 Recovering Your GLORB</h3>
    <ul>
        <li>If you installed a standard WLED build or another firmware and the GLORB no longer starts or responds, run the <a href="https://snrgy-studios.github.io/GLORB-WebInstaller/">GLORB Web Installer</a> to restore the GLORB firmware</li>
        <li>If the Web Installer does not recognise the GLORB, contact <a href="mailto:support@glorb.me">support</a></li>
    </ul>
</div>

<div class="modal" id="videoModal">
    <div class="modal-content">
        <button class="close-modal" onclick="closeVideoModal()">×</button>
        <video controls>
            <source src="/assets/videos/glorb-web-installer.mp4" type="video/mp4">
            Your browser does not support the video tag.
        </video>
    </div>
</div>

<script>
function openVideoModal() {
    document.getElementById('videoModal').classList.add('active');
}

function closeVideoModal() {
    const modal = document.getElementById('videoModal');
    const video = modal.querySelector('video');
    video.pause();
    modal.classList.remove('active');
}

// Close modal when clicking outside
document.getElementById('videoModal').addEventListener('click', function(e) {
    if (e.target === this) closeVideoModal();
});
</script>
