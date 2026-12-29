<p align="center"><b>English</b> | <a href="README.ar.md">العربية</a></p>

<p align="center"><img src="logo.png" alt="Win Linux Gaming logo" width="200"></p>

# 🎮 Win Linux Gaming

**Play old and new PC games on Linux Mint — no manual tweaking.**

Made in Egypt 🇪🇬 • Idea & direction: **Ahmed Elmhor**

---

## Why this project?

In many places internet is slow and expensive, and many people have old computers that can't run a modern OS well.
Win Linux Gaming is built for exactly that:

- **Everything is downloaded once and kept.** Proton, Wine and the libraries are stored on your machine — no re-downloading every time you start a game.
- **Made for old hardware.** Developed and tested on a machine **without Vulkan support**, with protections so a heavy game never freezes the whole computer.
- **No knowledge needed.** You don't need to know what Wine or Proton is — the app picks and adjusts everything by itself.

## ✨ Features

- **Smart containers:** every game gets its own settings automatically, based on the game and your hardware.
- **Proton and Wine together:** Proton is used first. If a game shows no picture or crashes, the app switches to Wine by itself.
- **Original screen size:** games open at their real resolution, centered. The "⛶ Fullscreen" button fills the whole screen.
- **Cheap controllers work:** any USB gamepad (including cheap generic ones) appears to games as an Xbox controller. Sprint on R2, left stick doubles as the D‑pad, plus a visual mapping screen if needed. Keyboard games such as GTA get keyboard + mouse only.
- **Automatic sound:** works with PipeWire or PulseAudio, and if a game's sound stutters, the audio buffer grows for that game on its own next time.
- **System protection:**
  - If a heavy game runs out of RAM, only the game is closed — not your computer.
  - "⏹ Stop game" really stops it.
- **Ctrl** (quick tap, alone) while playing: the mouse appears over the app's menu (fullscreen, pause, close game). Tap again to return to the game.
- **⊞ key:** tap = minimize the game and go back to the desktop. **Hold for 2 seconds** = force-close a frozen game.
- **Installers just work:** game installers (e.g. ones that download files from the internet) install inside the game's own folder, and afterwards **the same icon** opens the installed game and gets renamed to the real game name.
- **Full desktop:** C: drive, D: drive for your games, Recycle Bin.
- **Arabic / English** interface — first option in the side menu.

## 🧠 How the container chooses settings

1. It reads the game file itself: release year, DirectX version, 32 or 64‑bit — and checks your graphics card and RAM.
2. Known games get ready-made settings from the app's own database and from Proton's protonfixes.
3. If a game shows no picture, next time it opens in direct fullscreen. If it still fails, it runs with Wine.
4. If a game crashes with Proton, next time it runs with Wine. If it crashes with both, it goes back to Proton.
5. If a game froze the computer, the app remembers it and asks before running it again.

Containers report Windows 7 (runs both old and new games). Old games that need 98/XP get it for themselves only, and installers get Windows 10.

## 📦 Installation

**Requirements:** Linux Mint 21 or newer (or Ubuntu 22.04+).

1. Download `win-linux-gaming_0.86_all.deb` from the [**Releases** page](https://github.com/AhmedElmhorSoniyur/Win-Linux-Gaming/releases).
2. Install it:
   ```bash
   sudo apt install ./win-linux-gaming_0.86_all.deb
   ```
3. Open **Win Linux Gaming** from the applications menu.
4. The first time, "🚀 Full setup" appears: press **Start setup** once. It prepares Proton, Wine, the libraries, 32‑bit support, MIDI music and cnc-ddraw by itself. It asks for your password once at the beginning — then just let it finish.
5. Put your games in the **~/العاب** folder — they show up inside the app as drive **D:**.

### 💡 Expensive internet? Share by USB stick

Everything the app downloads lives in `~/.local/share/winlinux`.
Copy the `runners` and `cache` folders from a friend who already has the app, and the setup will use them instead of downloading again.

## ✅ Tested games

**Test machine:** AMD A8-5500B • Radeon HD 7560D (no Vulkan) • 6 GB RAM • Linux Mint 22.2

| Game | Status | Notes |
|---|---|---|
| eFootball PES 2021 | ✅ picture + sound | low graphics settings |
| GTA Vice City (GTA-8 / GTA-9) | ✅ | keyboard + mouse |
| Counter-Strike 1.6 | ✅ | |
| Counter-Strike Condition Zero | ✅ | |
| Medal of Honor | ✅ | |
| Stronghold Crusader | ✅ | |
| Road Rash | ✅ | first time: ⋮ → "📦 Install game". Rendering via cnc-ddraw automatically |
| Disney's Tarzan | ✅ | |
| Captain Claw | ✅ | |
| Zuma Deluxe | ✅ | |
| Feeding Frenzy | ✅ | if there's no sound, enable sound in the game's own options |
| Feeding Frenzy 2 | ✅ | |
| Chicken Invaders 5 | ✅ with Wine | opens with Wine automatically |
| Subway Surfers | ✅ | |
| AIMP (music player) | ✅ | regular programs work too |

> Modern games run through Proton and perform best on a graphics card with **Vulkan** support.
> **Steam** copies of games must be run from inside Steam with your account.

## ❓ Common problems

- **No sound in a game:** first check the sound settings inside the game, then try "🔊 Sound test" from the container menu.
- **"Unable to create interface ISteamClient":** this is a Steam copy — run it from Steam.
- **Mouse is stuck in the game:** quick-tap **Ctrl**. If the game froze, hold **⊞** for 2 seconds.
- **Gamepad doesn't work:** press the **ANALOG** button until the red light turns on, then open the "Controllers" page.
- **"This program does not support the version of Windows…":** close it and run it again — the app adjusts it by itself.
- **A game won't start at all:** from the ⋮ menu next to the game choose "🍷 Try with system Wine", or "↺ Reset this game's learned settings".

- **Want to see error details?** Settings → turn on **🐞 Bug log**. It's off by default, so normal users never see technical popups.

Found a game that doesn't work? Open an **Issue** with the game name and a screenshot — every fixed game gets added to the app's database for everyone.

## 📄 License

Win Linux Gaming is **free to download and use**, but it is **not open source** — see [LICENSE](LICENSE).
Third-party tools it downloads (Wine, Proton, etc.) keep their own licenses.

## 🙏 Credits

Inspired by **Winlator**.
Built on **Wine**, **Proton / GE-Proton**, **protonfixes / umu-database**, **SDL_GameControllerDB** and **cnc-ddraw**.
