<p align="center">
  <img src="(logo.jpg).jpg" width="200" alt="Win-Linux-Gaming Logo">
</p>

<h1 align="center">🎮 Win Linux Gaming</h1>

<p align="center">
  <strong>Play your PC games on Linux Mint with no manual tweaking.</strong><br>
  Made in Egypt 🇪🇬 • Idea & Management: <strong>Ahmed Elmhor</strong>
</p>

<p align="center">
  <strong>English</strong> • <a href="README.ar.md">العربية</a>
</p>

---

## ✨ What does it do?

- **Smart Containers:** Each game gets its own automatic configuration tailored to the game type and your hardware.
- **Proton & Wine Together:** Starts with Proton by default. If the game shows a black screen or crashes, it automatically falls back to Wine.
- **Native Aspect Ratio:** Games open at their native resolution centered on screen. The «⛶ Fullscreen» button stretches it across the whole display.
- **Generic USB Gamepads Supported:** Any USB controller appears as an Xbox controller. Throttle on R2, left stick mapped to D-pad, plus a visual mapping screen if needed.
- **Automatic Audio Setup:** Works seamlessly with PipeWire or PulseAudio.
- **System Protection:**
  - If a heavy game runs out of RAM, only the game closes — your system stays safe.
  - The «⏹ Stop Game» button cleanly terminates the process.
- **Quick `Ctrl` Tap** while playing: Releases the mouse over the app bar (Fullscreen, Stop, Force Kill). Tap again to return to the game.
- **Super (`⊞`) Key:** Single tap minimizes to desktop. **Hold for 2 seconds** to force-kill a frozen game.
- **Full Virtual Desktop** with `C:` drive, `D:` drive for games, and a Recycle Bin.
- **Arabic / English** available right from the first menu option.

## 🧠 How does the container pick settings?

1. Reads the game executable itself: release year, DirectX version, and 32-bit vs. 64-bit architecture, while checking your GPU and RAM.
2. If the game is known, it applies tested presets from the app database and Proton's `protonfixes`.
3. If the game shows no video, the next launch opens directly in fullscreen. If it still fails, it switches to Wine.
4. If the game crashes under Proton, the next launch tries Wine. If both fail, it resets back to Proton.
5. If a game freezes your system, it remembers and warns you before launching it again.

## 📦 Installation

### Option 1: Full Bundle (Recommended) ⭐

On first launch, a «🚀 Full Setup» screen appears: click «Start Setup» once, and it automatically installs Proton, Wine, required libraries, 32-bit support, MIDI music, and `cnc-ddraw`. It asks for your password once at the beginning, then finishes on its own.

1. Download the archive from the **Releases** page.
2. Extract it to your Home folder:
   ```bash
   tar -xf win-linux-gaming-full.tar.gz -C ~
   ```
3. Install the package:
   ```bash
   sudo apt install ./win-linux-gaming_0.85_all.deb
   ```
4. Place your games inside **`~/العاب`**, and they will automatically appear inside the app as the **`D:`** drive.

### Option 2: App Only

```bash
sudo apt install ./win-linux-gaming_0.85_all.deb
```

On first run, it downloads **GE-Proton** and required libraries once and keeps them cached locally.

**Requirements:** Linux Mint 21 or newer (or Ubuntu 22.04+). Installing `wine` from the Software Manager is recommended for older games.

## ✅ Tested Games

**Test System:** AMD A8-5500B • Radeon HD 7560D (no Vulkan) • 6 GB RAM • Linux Mint 22.2

| Game | Status | Notes |
|---|---|---|
| eFootball PES 2021 | ✅ Audio & Video | On low graphics |
| GTA Vice City (GTA-8 / GTA-9) | ✅ | |
| Counter-Strike 1.6 | ✅ | |
| Counter-Strike Condition Zero | ✅ | |
| Medal of Honor | ✅ | |
| Stronghold Crusader | ✅ | |
| Road Rash | ✅ | First run: ⋮ → «📦 Install Game». Uses `cnc-ddraw` automatically |
| Disney's Tarzan | ✅ | |
| Captain Claw | ✅ | |
| Zuma Deluxe | ✅ | |
| Feeding Frenzy | ✅ | If no audio, enable sound inside game settings |
| Feeding Frenzy 2 | ✅ | |
| Chicken Invaders 5 | ✅ via Wine | Opens with Wine automatically. If needed: ⋮ → «📦 Install Game» |
| Subway Surfers | ✅ | |
| Beit Goha (بيت جحا) | ✅ | |
| El Nattat (النطاط) | ✅ | |
| AIMP (Music Player) | ✅ | Windows apps work too |

> Modern games run via Proton and perform best on a **Vulkan-capable GPU**.  
> **Steam** versions of games must be launched through Steam with your account.

## ❓ Troubleshooting

- **No sound in game:** Check in-game audio settings first, then try «🔊 Test Audio» from the container menu.
- **«Unable to create interface ISteamClient»:** This is a Steam release — launch it through Steam.
- **Mouse stuck inside the game:** Press **`Ctrl`** quickly. If the game is frozen, hold **`⊞`** for 2 seconds.
- **Controller not working:** Press the **`ANALOG`** button until the red LED turns on, then open the «Controllers» page.
- **Game won't start at all:** Click the three dots `⋮` next to the game and select «🍷 Try with Wine».

## 🙏 Credits

Inspired by **Winlator**.  
Built on **Wine**, **Proton / GE-Proton**, **protonfixes / umu-database**, and **SDL_GameControllerDB**.