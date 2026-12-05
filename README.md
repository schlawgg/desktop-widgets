# desktop-widgets
# Desktop Widgets

macOS-style widgets for the Windows desktop: frosted-glass cards that sit on your wallpaper, show what matters at a glance and stay out of the way.

**[⬇ Download the latest version](https://github.com/schlawgg/desktop-widgets/releases/latest)** — run `DesktopWidgets_x.y.z_x64-setup.exe`. No admin rights needed; updates install themselves.

## Widgets

| | Widget | What it shows |
|---|---|---|
| 🕒 | **Clock & Calendar** | Analog or digital clock, time and this month at a glance |
| ⛅ | **Weather** | Current conditions, hourly and 7-day forecast |
| 🔋 | **Batteries** | Charge of your wireless mouse and headphones, with low-battery alerts |
| 📊 | **System** | CPU, memory and disk usage as activity rings |
| 🔊 | **Sound** | Volume and output switching — one click to move sound to your headphones |
| 📶 | **Network** | Live download and upload speed with history |
| 🎵 | **Now Playing** | Whatever is playing in Spotify, your browser or any player |
| 📝 | **Notes** | A sticky note you can type right on the desktop |
| ✅ | **Reminders** | A to-do list: add, tick off and clear tasks |
| 🖼️ | **Photos** | A slideshow of pictures from any folder |
| 🌍 | **World Clock** | Time in up to six cities |
| ⏳ | **Countdown** | Days, hours and minutes until something you're waiting for |
| ⏱️ | **Timer** | Pomodoro focus sessions with breaks, or a stopwatch with laps |
| 📅 | **Up Next** | Your next meetings from Google, Outlook or iCloud Calendar |
| ⚡ | **Quick Toggles** | Wi-Fi, Bluetooth, microphone, dark mode and power mode in one tap |
| 🚨 | **Air Alert** | Air raid alerts in your region of Ukraine, a map of all regions and a notification when an alert starts and ends |
| 🎮 | **Games** | Your recently played Steam and Epic games — one click to play |
| 🗂️ | **Smart Stack** | Several widgets in one place — scroll to flip between them |

Most widgets come in four sizes: extra small, small, medium and large.

## Features

- **Lives on the desktop** — widgets stay under your windows, like icons, and never steal focus.
- **Drag, resize, arrange** — hold a widget to edit the layout; widgets snap to a grid and never overlap.
- **Widget sets** — keep several layouts (work, games, …) and switch with a hotkey.
- **Multiple monitors** — each screen has its own widgets.
- **Game Mode** — widgets hide and stop working while a full-screen game runs.
- **Light and dark themes**, adjustable glass and accent colour.
- **Light on resources** — one shared renderer, hidden widgets sleep, optional software rendering.
- **Automatic updates** — signed updates are downloaded from this page's releases.

## Shortcuts

- **Show / hide widgets** and **next widget set** — set your own keys in Settings → Behavior.
- Right-click a widget for its menu: settings, size, remove.

## Requirements

Windows 10 or 11 (64-bit). The WebView2 runtime is built into Windows 11 and installed automatically on Windows 10 if needed.

## Data and privacy

Everything runs on your computer; there are no accounts and no analytics. The app only goes online for:

- weather — [Open-Meteo](https://open-meteo.com/);
- air raid alerts — [ubilling.net.ua](https://ubilling.net.ua/aerialalerts/), every 30 seconds while the Air Alert widget is on;
- calendars — only the calendar links you add yourself;
- updates — this GitHub repository.

> The Air Alert widget is a convenience, not a replacement for official warnings. Keep the official Air Alert app installed.

## Credits

- Built with [Tauri](https://tauri.app/) and Rust.
- Map of Ukraine: [geoBoundaries](https://www.geoboundaries.org/), © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, ODbL 1.0.
