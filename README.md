
<p align="center">
  <img src="(logo.jpg).jpg" width="200" alt="Win-Linux-Gaming Logo">
</p>

<h1 align="center">🎮 Win Linux Gaming</h1>

<p align="center">
  <strong>Play your PC games on Linux Mint with no manual tweaking.</strong><br>
  Made in Egypt 🇪🇬 • Idea & Management: <strong>Ahmed Elmhor</strong>
</p>

<p align="center">
  <a href="#-english"><strong>English</strong></a> • <a href="#-العربية"><strong>العربية</strong></a>
</p>

---

## 🇬🇧 English

### ✨ What does it do?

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

### 🧠 How does the container pick settings?

1. Reads the game executable itself: release year, DirectX version, and 32-bit vs. 64-bit architecture, while checking your GPU and RAM.
2. If the game is known, it applies tested presets from the app database and Proton's `protonfixes`.
3. If the game shows no video, the next launch opens directly in fullscreen. If it still fails, it switches to Wine.
4. If the game crashes under Proton, the next launch tries Wine. If both fail, it resets back to Proton.
5. If a game freezes your system, it remembers and warns you before launching it again.

### 📦 Installation

#### Option 1: Full Bundle (Recommended) ⭐

On first launch, a «🚀 Full Setup» screen appears: click «Start Setup» once, and it automatically installs Proton, Wine, required libraries, 32-bit support, MIDI music, and `cnc-ddraw`. It asks for your password once at the beginning, then finishes on its own.

1. Download the archive from the **Releases** page.
2. Extract it to your Home folder:
   ```bash
   tar -xf win-linux-gaming-full.tar.gz -C ~
