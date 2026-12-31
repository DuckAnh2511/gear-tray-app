<p align="right"><a href="README.md">Tiếng Việt</a> · <b>English</b></p>

![Gear Tray on a PC, an iPad and a phone](anh/tong-quan-en.png)

<h3 align="center"><a href="https://github.com/DuckAnh2511/gear-tray-app/releases/latest/download/GearTray-Setup.exe">⬇ Download Gear Tray for Windows</a></h3>
<p align="center">Free · Windows 10/11 64-bit · one file, about 10 MB · no admin rights needed</p>

## The parts of Gear Tray

<table>
<tr>
<td width="50%" valign="top"><img src="anh/gear-en.png" alt="Gear"><br><b>Gear</b><br>Battery of your mouse, keyboard, headset and gamepad, as one number in the tray or one ring icon per gear. Change DPI, polling rate and lights, per game if you like.</td>
<td width="50%" valign="top"><img src="anh/am-thanh-en.png" alt="Lights and sound"><br><b>Lights and sound</b><br>A 10-band EQ for any speaker or headphones, and lights synced across monitor, mouse and keyboard. Hotkeys to switch speakers or mute the mic.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="anh/fps-en.png" alt="Computer and games"><br><b>Computer and games</b><br>In-game FPS, temperatures, drive health, a log of network drops and a one-click PC check. Nothing is injected into games.</td>
<td width="50%" valign="top"><img src="anh/bang-nut-en.png" alt="Button board on iPad"><br><b>Button board on iPad</b><br>Your own buttons: open apps, switch EQ, mute the mic, skip a song, lock the PC. Scan a QR code to open it.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="anh/ipad-en.png" alt="iPad and phone"><br><b>iPad and phone</b><br>See your PC over the same Wi-Fi, even on an iPad Air from 2013. The iPad can also be an extra Windows screen.</td>
<td width="50%" valign="top"><img src="anh/ban-may-en.png" alt="Two themes"><br><b>Two themes</b><br>Console with an LED dot display and knobs (the default), or dark cards you can drag around. Colors can be changed.</td>
</tr>
</table>

<sub>Pictures use sample data. EQ needs Equalizer APO; the app has a button to install it.</sub>

## Install

1. Download and open `GearTray-Setup.exe`.
2. Click **Install**. Done.

The app updates itself (turn that off in **Settings → General**). To see CPU temperature and fan speed, turn on admin rights in **Settings → General**.

> **Windows shows a warning?** The app isn't code-signed yet, so SmartScreen asks again: click **More info → Run anyway** if you downloaded it from this page. The SHA-256 of every version is on the [Releases](https://github.com/DuckAnh2511/gear-tray-app/releases) page. A PC with **Smart App Control** on will block the app. Don't turn that protection off just to run this app.

## Supported gear

**Tested on real hardware**

| Gear | What works |
|---|---|
| Logitech G Pro Wireless | Battery, DPI, polling rate, lights |
| Aula F75 (2.4G receiver) | Battery |
| Sony WH-1000XM5 | Battery, noise canceling, ambient sound, EQ |
| AirPods | Battery of each bud and the case |

**Experimental:** built from public documentation, not tried by the developer on real hardware. Numbers may be missing or wrong.

| Brand | Models | What it should do |
|---|---|---|
| Logitech | Other mice and keyboards over LIGHTSPEED, Unifying, Bolt | Battery, DPI, polling rate, lights |
| Logitech G | PRO X, PRO X 2, G533, G535, G633, G635, G733, G933, G935 | Battery, sidetone, auto-off (by model) |
| Razer | DeathAdder V3 Pro and other Razer mice | Battery, DPI, polling rate |
| ATK, VXE, VGN, MCHOSE, Ajazz, Akko, Zowie | Wireless mice | Battery |
| SteelSeries | Arctis 1, 7, 7+, 7X, 7P, Pro, Nova 5, Nova 7, Nova Pro Wireless | Battery, sidetone, auto-off (by model) |
| HyperX | Cloud II, II Core, III, III S, Alpha (wireless) | Battery, sidetone, auto-off (by model) |
| JBL | Quantum with a USB receiver | Battery, noise canceling, lights (by model; the controls are being fixed) |
| Corsair | Wireless mice, keyboards, headsets | Battery |
| Soundcore | R50i NC (P30i) | Noise canceling in 5 levels, ambient sound, EQ, touch controls, game mode, auto-off |
| Samsung | Galaxy Buds | Battery, noise canceling, EQ |
| Gamepads | Xbox, PS4, PS5 | Battery |
| Other | Aula F75 lights, Skydimo lights, CUKTECH 10 Ultra charger | Change colors; view and switch each charger port |

**Your gear isn't showing?** Open **Gear** and click **My gear isn't showing**. The app checks, tells you why, and sends a report if you agree.

## Privacy

- No account, no ads, no usage tracking.
- The app goes online to check for new versions on GitHub, fetch gear pictures from the makers' sites and measure your network. Google speaker, headphone correction and CUKTECH pairing connect only when you use them.
- Reports and feedback are sent only when you press the button, and you can see exactly what will be sent.
- Settings and history stay on your PC. Back them up to a file in **Settings → General**.

## Uninstall

**Windows Settings → Apps → Gear Tray → Uninstall.** The app, settings, history, shortcut and autostart are all removed.

<sub>Open source software used: [THIRD-PARTY.txt](THIRD-PARTY.txt). Gear Tray is a personal project, not affiliated with Logitech, Razer, Sony, Apple or any brand named here.</sub>
