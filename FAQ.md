# GameZ — Official Community Q&A

Real questions from the GameZ community — answered for **v1.1.0**.

---

## Part 1: Core Questions

### 1. How does GameZ increase FPS — does it force the phone to use more power?

GameZ is powered by **Z Frame Generator**, a lightweight native Rust + Vulkan engine running directly on your GPU. Instead of forcing the game itself to render harder, it analyzes real motion between frames and creates smooth intermediate frames in real time — turning 30 FPS into 60–90 FPS, and 60 FPS up to 120/144/165/240 FPS without touching your game files.

### 2. Is GameZ completely free, or do we have to pay?

It is **100% free for everyone**. Download the official signed **`v1.1.0`** APK right now on [GitHub Releases](https://github.com/HM-dev3/GameZ/releases/latest) — no accounts, no activation keys, and no subscriptions.

### 3. What are the device requirements — does it work on any phone?

Frame Generation and Vulkan iPad View require **Android 10+ (64-bit `arm64-v8a`)** with a **hardware Vulkan 1.1+ GPU** and **zero root**. Mid-range and budget devices automatically use **Economy Mode** (strictly capped at `2×`), while incompatible chips (32-bit, legacy PowerVR Rogue, software Vulkan, `< Vulkan 1.1`, Android 9) unlock **Tools Suite Mode** so you still get Obsidian Singularity Deep Booster, Refresh-Rate Lock, Crosshair, Touch Macros, Metrics HUD & Ping, Focus Shield, Footstep EQ, Clean Screenshot, Standard Screen Recorder, and Private Game Vault. See [COMPATIBILITY.md](COMPATIBILITY.md) for the full list.

### 4. I have a Snapdragon phone with a 120Hz display — can I get at least 90 FPS on games locked at 60?

Even better — you can hit a full **120 FPS (60 → 120 at `2×`)**, or set the **Custom Multiplier to `1.5×`** for a super-efficient 90 FPS with extra thermal headroom.

### 5. Does it support Mali, Exynos, Tensor, and Adreno 8xx (POCO F7 / OnePlus 15)?

Yes! `v1.1.0` includes cross-vendor Vulkan hardening across Snapdragon Adreno 6xx/7xx/8xx (including **POCO F7 / Adreno 825** and **OnePlus 15 / Adreno 840**), MediaTek Dimensity Mali/Immortalis (including AFBC & `VK_QUEUE_FAMILY_EXTERNAL` fixes), Samsung Exynos Xclipse (**Galaxy A55 / A56 / 2400+**), Google Tensor, and benchmark-verified modern PowerVR `BXM-8-256`.

### 6. My phone has a 60Hz screen and a Dimensity 700 — will it help me get stable 60 FPS?

Yes! You can cap your game at a steady 30 FPS and use `2×` frame generation (paired with Economy Mode `20%–35%` Flow Scale) to output a smooth 60 FPS on your 60Hz screen, while Deep Booster clears background load to prevent drops.

### 7. Does it improve FPS stability if I only want a stable 60 FPS?

Definitely. Deep Booster force-stops background apps and reclaims RAM so your phone stops stuttering mid-match, and multiplying a steady lower base FPS (like 30 → 60) keeps frame pacing flat instead of constantly jumping up and down.

### 8. How can it work in multiplayer games like PUBG / BGMI if it doesn't know whether an enemy moves left or right?

It never guesses the future. It looks at the last two real frames the game already rendered, understands the motion between them, and creates a smooth intermediate frame right in the middle — giving you cleaner camera panning and smoother visual tracking of real movement.

### 9. What about input delay / latency?

Like PC frame generation, interpolating between two real frames introduces a small technical delay, which GameZ keeps low with a fast native GPU pipeline and **Competitive Low Latency** (preserving hardware-calibrated `sfLead = 3` pacing on high-refresh displays) plus **Touch Response**. If you ever want zero frame-gen delay in a hyper-competitive fight, toggle Z-FG off in one tap while keeping Deep Booster, iPad View, Sharpness, and HDR Vibrance active.

### 10. Will it cause battery drain or overheating?

Generating higher FPS (`2×` / `3×`) makes your GPU and display do more work, so it naturally uses **more battery and produces more heat** than running at a lower frame rate. GameZ eliminates background and screen-off polling, sleeps static screens faster, auto-pauses to **0% GPU usage** when you leave a game or open notifications, and proactively eases `AUTO` Flow Scale down when your phone warms up. For long `2×` / `3×` sessions, **use a phone cooler** to prevent thermal throttling, protect battery health, and hold peak FPS steady.

### 10b. Should I turn off Game Turbo or other floating overlays?

Yes! Disable your phone's built-in gaming overlay — **Game Turbo** (POCO / Xiaomi / Redmi), **Game Booster** (Samsung), **Games Toolkit** (OnePlus / realme / OPPO), **Ultra Game Mode** (vivo / iQOO), **Moto Gametime** (Motorola), **Game Genie** (ASUS), **XArena / Game Mode** (Infinix / Tecno) — plus built-in FPS counters, chat bubbles, and any other floating overlays before launching a game with GameZ. Competing overlays interfere while GameZ generates frames and can cause stutter, flicker, or FPS drops below native.

### 11. Can GameZ get you banned in BGMI, PUBG, or other competitive games?

GameZ never modifies, patches, or injects code into game files or memory — it runs strictly externally using standard Android system capabilities. For competitive matches, enable **Fair-Play Pure Display Mode** (or **Auto Fair-Play**) in Settings to automatically lock Touch Macros, Crosshair, Tactical Filters, Mistouch Guard, Hyper Lock, Auto-Boost, and Vault Hide off, and review the built-in **Account & Anti-Cheat Safety Audit**.

### 12. What permissions does it need?

Only what is strictly required, and the setup wizard walks you through each one: **Wireless Debugging** (or Shizuku / PC ADB / optional Direct Root), **Display over other apps** (**no Accessibility Service required**), and **Notifications / Unrestricted Battery** so Android doesn't kill the engine mid-match. Microphone access is only requested if you choose `MIC` or `BOTH` in the Screen Recorder.

### 13. What data does it collect — and is there any malware or hidden info-stealing code inside?

Zero malware, zero spyware, and zero personal data collection. GameZ runs locally on your device — it does not read messages, passwords, or private files, and never uploads gameplay recordings or personal data. It checks GitHub once every 24 hours solely to verify official releases and deliver updates. Read the full [Privacy Policy](PRIVACY.md).

### 14. Where is the download link and Quick Tutorial?

- **Download `v1.1.0` APK:** [GitHub Releases](https://github.com/HM-dev3/GameZ/releases/latest)
- **Under-1-minute Quick Tutorial:** [YouTube Shorts](https://youtube.com/shorts/z59t1zYZw_Y)
- **Community Support:** [Discord Server](https://discord.gg/mwfHqfJZp)

---

## Part 2: New in v1.1.0 & Everyday Usage

### 15. How does the 3-tier iPad View (`WIDE` / `BALANCED` / `ULTRA`) work?

From the floating Command Dock's `Z-FG` tab, tap **`WIDE`**, **`BAL` (`4:3`)**, or **`ULTRA`** to expand vertical FOV live mid-match without restarting your game. Every preset is automatically `16 px` Vulkan-aligned for your display, maps touches 1:1, survives rapid switching (`21/21` consecutive switches verified), and restores your exact native phone resolution and density the moment you tap `OFF` or go Home.

### 16. How do Touch Macros and the new `XL` trigger buttons work?

Open the **`MACRO`** tab in the Command Dock (or the **Metrics** tab in the app) to create **`RAPID TAP`** (`1–100 taps/s`, `HOLD` / `TOGGLE` / `BURST`), **`MULTI COMBO`** (`2–8` sequential or `SYNC` pins), or **`RECORDED`** live touch/swipe gestures. Trigger button sizes scale across **`S`**, **`M`**, **`L`**, and **`XL`** (`116 dp`, `2×` larger than `L`). A unified `0..9` multi-touch pointer merger ensures live thumbs and macro taps work together seamlessly in UE4 (`PUBG MOBILE`) and Unity games without dropping joystick or aim input.

### 17. What changed in Deep Booster and the Command Dock in v1.1.0?

Deep Booster now runs the frameless continuous **Obsidian Singularity** animation in both the app and the in-game **`TOOLS`** dock tab (no jarring restart pop on tap, zero black box frames, and automatic protection for Shizuku/root managers). The Command Dock now uses 5 dedicated tabs (**`Z-FG · TOOLS · MACRO · HUD · AIM`**) with twin tapered hairline orbiting specular light on expandable sections, compact uniform controls, and ambient Seasonal Snow.

### 18. How do the 7 live Vulkan Visual Filters work?

Available live from both the Engine tab and the Command Dock: **Shadow / Night-Vision**, **Tactical Edge**, **True OLED Black**, **Anime / Cel-Shaded**, **Cyberpunk**, **Thermal Scope**, and **Eye-Care Warm**. They run directly on the GPU in a single NaN-safe shader pass alongside Spatial Sharpness and HDR Vibrance. Tactical filters (`NIGHT`, `EDGE`, `THERMAL`) automatically reflect Fair-Play lock status.

### 19. Does the Screen Recorder keep audio working if I Pause and Resume mid-match?

Yes! `v1.1.0` fixes mid-recording pause/resume so game audio (`192 kbps AAC`) stays live and synchronized after resuming, alongside zero-copy Vulkan **H.265** video, live premultiplied **HUD / Crosshair / Command Dock** compositing, **Clean gameplay** toggle, and **1-tap Clean Screenshot** in both Native and iPad View.

### 20. How does automatic updating and the 7-day update timer work?

GameZ checks `version.json` on GitHub and downloads verified APKs silently in the background with **SHA-256 checksum validation** — never interrupting an active match. Previous releases (`v1.0.4` through `v1.0.0-beta.41`) receive a **7-day (1-week)** update window before locking until updated to **`v1.1.0`**. When you install `v1.1.0`, the app automatically upgrades any stale background daemon cleanly with zero overlay loss.

### 21. Do I need Root or a PC to use GameZ?

No root and no PC required on Android 11–17! Activate directly using Android's built-in Wireless Debugging with the guided in-app flow (or Shizuku / optional Direct Root). On Android 10, use Shizuku, a 1-line PC USB ADB command, or optional Root.

### 22. Do I have to set up Wireless Debugging every single time I play?

No. Once paired and activated, the engine stays active automatically in the background until you reboot or disable Wireless Debugging — and reconnecting takes one tap.

### 23. Will the overlay get stuck or pause when I press Volume buttons or go Home?

In `v1.1.0`, pressing hardware **Volume Up / Down** buttons no longer pauses Frame Generation or drops overlays. Pulling down the Notification Shade, switching to Recents, or pressing Home immediately auto-pauses to **0% GPU** and clears overlays cleanly, then resumes the moment you return to your game.

### 24. What is "Flow Scale" and which setting should I pick?

Flow Scale controls motion-tracking detail: **20%–35% Economy Mode** targets smooth 30 → 60 on mid/low GPUs, **50%** balances speed and clarity, and **65%–100%** delivers maximum detail on upper-mid and flagship GPUs. **AUTO** (default) automatically adapts to keep gameplay smooth and cool.

### 25. If I hide a game in the Private GameZ Vault, will I lose my game data or login?

Not at all! Hiding a game only removes its icon from your home screen and app drawer — all your data, updates, and logins stay 100% untouched, with a one-tap **Restore All** button anytime.
