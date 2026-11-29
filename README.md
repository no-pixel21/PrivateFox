# 🦊 Private Fox

A Firefox-based browser with a built-in ad and tracker blocker (uBlock Origin)
and a **protection level from 0 to 4** that you switch with one click.
No telemetry, no ads on the new tab page, no data collection. Dark mode by default.

> **Two programs:** `privatefox.exe` is the normal browser. `private_browsing.exe` opens a private window
> that keeps no history – use it only when you want that.

🌐 **Website:** <https://no-pixel21.github.io/PrivateFox/>

## ⬇️ Download

### **[→ Download the latest version](https://github.com/no-pixel21/PrivateFox/releases/latest)**

Pick the right file under "Assets":

| System | File |
|---|---|
| **Windows** (64-bit) | `…win64.installer.exe` to install, or `…win64.zip` for the portable version |
| **macOS** (Apple M1/M2/M3/M4) | coming soon |

> The macOS version is coming soon. There will be no build for Intel Macs for now.

## Installation

### Windows

1. Download the `.exe` and run it.
2. Windows shows "Windows protected your PC" because Private Fox is not code-signed.
   Click **More info → Run anyway**.
3. Click through the installer. Done.

Portable version: unzip the `.zip` and run `privatefox.exe` inside the folder.

### macOS (coming soon)

1. Open the `.dmg` and drag **Private Fox** into your **Applications** folder.
2. Open Terminal once and paste this command:
   ```
   xattr -cr "/Applications/Private Fox.app"
   ```
   Without this step macOS claims the app is "damaged". It isn't, it's just not signed by Apple.
3. Start Private Fox as usual.

On first launch Private Fox automatically installs uBlock Origin. This takes a few seconds.

## Choosing a protection level

There's a **shield with a number** on the right side of the toolbar. Click it, pick a level,
and Private Fox restarts.

| Level | Name | What it does |
|---|---|---|
| 0 | Off | Nothing is blocked (telemetry stays off anyway). |
| 1 | Balanced | Ads and trackers gone, every site works. |
| 2 | **Strong** (default) | Also blocks malware and phishing sites, encrypted DNS, hides your IP in video calls, strips tracking parameters from links. |
| 3 | Extreme | Also removes cookie banners, HTTPS-only, fingerprinting protection, camera and microphone blocked. Some sites may misbehave. |
| 4 | Paranoid | Blocks everything that doesn't come from the site you're visiting. Cookies are deleted on exit. Many sites will break. |

**A site doesn't work?** Click the uBlock icon (red shield) and hit the big blue power button.
That turns filtering off for that one site only.

## VPN (optional)

Private Fox comes with the [Proton VPN](https://protonvpn.com) browser extension preinstalled.
It's off until you use it: click the Proton VPN icon in the toolbar, sign in with a free
Proton account (no payment details needed) and connect. Only Private Fox goes through the
VPN, your other programs keep using your normal connection.

- The free plan has the basics only. Paid features such as choosing any country or Secure Core
  need a Proton subscription.
- While the VPN is connected, DNS goes through Proton instead of Private Fox's encrypted DNS.
- Don't want it? Open `about:addons` and turn Proton VPN off.

Private Fox isn't affiliated with Proton. The extension comes straight from Mozilla's add-on
site and updates itself.

## Language

Private Fox ships in English. To use another language, install the matching
language pack in Private Fox: `about:addons` → search for e.g. "German language pack",
then pick the language under Settings → Language.

## Updates

Private Fox **updates itself**, like Firefox. It checks for new versions in the background,
downloads them and installs them the next time you restart it. New versions with the latest
Firefox security fixes are built automatically.

Updates are signed – Private Fox only installs updates signed with the project's key.
On Windows you may be asked for administrator permission once per update if Private Fox is
installed in "Program Files".

> Versions downloaded before automatic updates were added (v161.0-13 and earlier) can't update
> themselves. Download the latest version once by hand.

---

Want to change something or build it yourself? → [DEVELOPMENT.md](DEVELOPMENT.md)

Private Fox is based on Mozilla Firefox and, like Firefox, licensed under the Mozilla Public License 2.0.
Private Fox is not a Mozilla product.
