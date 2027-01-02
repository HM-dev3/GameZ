# GameZ — Official Community Q&A

Real questions from the GameZ community — answered for **v1.0.0**.

---

## Part 1: Core Questions

### 1. How does GameZ increase FPS — does it force the phone to use more power?

GameZ is powered by **Z Frame Generator**, a lightweight native engine running directly on your GPU. Instead of forcing the game itself to render harder, it analyzes real motion between frames and creates smooth intermediate frames in real time — turning 30 FPS into 60–90 FPS, and 60 FPS up to 120/144/165/240 FPS without touching your game files.

### 2. Is GameZ completely free, or do we have to pay?

It is **100% free for everyone**. Download the official signed `v1.0.0` APK right now on [GitHub Releases](https://github.com/HM-dev3/GameZ/releases/latest) — no accounts, no activation keys, and no subscriptions.

### 3. What are the device requirements — does it work on any phone?

GameZ requires **Android 10+ (64-bit `arm64-v8a`)** with a **hardware Vulkan 1.1+ GPU** and **zero root**. Mid-range and budget devices automatically use **Economy Mode** (strictly capped at `2×`), while incompatible chips (32-bit, PowerVR, software Vulkan, `< Vulkan 1.1`) are honestly blocked from Frame Generation and unlocked into **Lightweight Performance Mode** so you still get Deep Booster, Sharpness + HDR Vibrance, Refresh-Rate Lock, Crosshair, and Metrics HUD without extra lag. See [COMPATIBILITY.md](COMPATIBILITY.md) for the full list.

### 4. I have a Snapdragon phone with a 120Hz display — can I get at least 90 FPS on games locked at 60?

Even better — you can hit a full **120 FPS (60 → 120 at `2×`)**, or set the **Custom Multiplier to `1.5×`** for a super-efficient 90 FPS with extra headroom.

### 5. Does it support Mali and Exynos GPUs (MediaTek Dimensity / Samsung)?

Yes! GameZ includes dedicated cross-vendor tuning for Snapdragon (Adreno), MediaTek Dimensity (Mali / Immortalis), and Samsung Exynos (Xclipse) — including dedicated **Samsung Galaxy A56 (`Exynos 1580` / `Xclipse 540`)** optimization in `v1.0.0`.

### 6. My phone has a 60Hz screen and a Dimensity 700 — will it help me get stable 60 FPS?

Yes! You can cap your game at a steady 30 FPS and use `2×` frame generation (paired with Economy Mode `20%–35%` Flow Scale) to output a smooth 60 FPS on your 60Hz screen, while Deep Booster clears background load to prevent drops.

### 7. Does it improve FPS stability if I only want a stable 60 FPS?

Definitely. Deep Booster force-stops background apps and reclaims RAM so your phone stops stuttering mid-match, and multiplying a steady lower base FPS (like 30 → 60) keeps frame pacing flat instead of constantly jumping up and down.

### 8. How can it work in multiplayer games like PUBG / BGMI if it doesn't know whether an enemy moves left or right?

It never guesses the future. It looks at the last two real frames the game already rendered, understands the motion between them, and creates a smooth intermediate frame right in the middle — giving you cleaner camera panning and smoother visual tracking of real movement.

### 9. What about input delay / latency?

Like PC frame generation, interpolating between two real frames introduces a small technical delay, which GameZ keeps low with a fast native GPU pipeline and the unified **Competitive Low Latency** toggle (which preserves hardware-calibrated `sfLead = 3` pacing on 120 Hz Android 17). If you ever want zero frame-gen delay in a hyper-competitive fight, you can toggle Z-FG off in one tap while keeping Deep Booster, Sharpness, and HDR Vibrance active.

### 10. Will it cause battery drain or overheating?

Generating higher FPS (`2×` / `3×`) makes your GPU and display do more work, so it naturally uses **more battery and produces more heat** than running at a lower frame rate. GameZ eliminates background and screen-off polling, sleeps static screens faster, auto-pauses to **0% GPU usage** when you leave a game or open notifications, and proactively eases `AUTO` Flow Scale down when your phone warms up. For long `2×` / `3×` sessions, **use a phone cooler** to prevent thermal throttling, protect battery health, and hold peak FPS steady.

### 10b. Should I turn off Game Turbo or other floating overlays?

Yes! Disable your phone's built-in gaming overlay — **Game Turbo** (POCO / Xiaomi / Redmi), **Game Booster** (Samsung), **Games Toolkit** (OnePlus / realme / OPPO), **Ultra Game Mode** (vivo / iQOO), **Moto Gametime** (Motorola), **Game Genie** (ASUS), **XArena / Game Mode** (Infinix / Tecno) — plus built-in FPS counters, chat bubbles, and any other floating overlays before launching a game with GameZ. Competing overlays interfere while GameZ generates frames and can cause stutter, flicker, or FPS drops below native.

### 11. Can GameZ get you banned in BGMI, PUBG, or other competitive games?

GameZ is built to stay safe: it never modifies, patches, or injects code into game files or memory. It runs strictly externally as a system-level overlay using standard Android capabilities. For competitive matches, you can also enable **Fair-Play Pure Display Mode** (or **Auto Fair-Play**) in Settings to lock Crosshair, Tactical Filters, Mistouch Guard, Hyper Lock, Auto-Boost, and Vault Hide off automatically, and inspect the built-in **Account & Anti-Cheat Safety Audit**.

### 12. What permissions does it need?

Only what is strictly required, and the app walks you through each one on first launch: **Wireless Debugging** (or Shizuku / PC ADB on Android 10 — one-time setup for non-root engine activation, Deep Booster, and Refresh-Rate Lock), **Display over other apps** (used solely for the external overlay and instant auto-pause — **no Accessibility Service required**), and **Notifications / Unrestricted Battery** so Android doesn't stop the engine mid-match. Microphone access is only requested if you choose `MIC` or `BOTH` in the Screen Recorder.

### 13. What data does it collect — and is there any malware or hidden info-stealing code inside?

Zero malware, zero spyware, and zero personal data collection. GameZ runs locally on your device — it does not read messages, passwords, or private files, and never uploads gameplay recordings or personal data. It checks GitHub once every 24 hours (and on reboot) solely to verify official app integrity and check for updates. No accounts, no paid subscriptions, and no activation keys. Read the full [Privacy Policy](PRIVACY.md).

### 14. How does GameZ benefit flagship phones?

Even top flagships get held back by game-side 60 FPS locks on 120Hz / 144Hz / 165Hz / 240Hz screens. GameZ unlocks 60 → 120 FPS and smooth **`3×`** high-refresh modes effortlessly, lets flagships push higher `65%–100%` Flow Scale for crisp motion, adds high-refresh Spatial Sharpness + HDR Color Vibrance + 7 live Vulkan Visual Filters, locks refresh rates, and provides live 1% Low and frame-time graphs while running cooler.

### 15. Where is the download link?

Download the official signed `v1.0.0` APK directly from [GitHub Releases](https://github.com/HM-dev3/GameZ/releases/latest). Install it, finish the in-app setup wizard, and you're ready to play.

---

## Part 2: New in v1.0.0 & Everyday Usage

### 16. How do the 7 live Vulkan Visual Filters work?

Available live from both the Engine tab and the in-game Command Dock: **Shadow / Night-Vision**, **Tactical Edge**, **True OLED Black**, **Anime / Cel-Shaded**, **Cyberpunk**, **Thermal Scope**, and **Eye-Care Warm**. They run directly on the GPU in a single NaN-safe shader pass alongside Spatial Sharpness and HDR Vibrance. Tactical filters (`NIGHT`, `EDGE`, `THERMAL`) automatically show Fair-Play lock indicators when Fair-Play Mode is enabled.

### 17. How does the Ultra-Light Screen Recorder work — and does it record the HUD?

Yes! The recorder uses a **zero-copy Vulkan pipeline** with **hardware H.265** by default, sublinear auto-bitrate, and **192 kbps AAC audio** to minimize CPU, GPU, and storage usage without hurting visual quality. Your **Metrics HUD, Tactical Crosshair, and Command Dock** are composited into the recording via premultiplied-alpha GPU quads so optical flow and live gameplay stay 100% clean. Toggle **Clean gameplay (hide HUD in recording)** anytime, or tap **Clean Screenshot** in the Command Dock for an instant HUD-free capture. All recordings and screenshots stay strictly on your device.

### 18. How does automatic updating work?

GameZ checks `version.json` on GitHub and downloads verified updates silently in the background with **SHA-256 checksum validation**. It never interrupts an active game session — when an update is ready, it either installs safely when idle or on reopen using a 3-tier installer, then shows a post-update **What's New** summary.

### 19. Why are low-end devices capped at `2×` and incompatible chips blocked?

Frame generation has real GPU compute budgets per frame. On low-end chips, pushing past `2×` causes dropped frames, stutter, and severe heat — so GameZ enforces a **sealed `2×` cap** (which cannot be bypassed or spoofed). Similarly, chips that physically cannot run real-time Vulkan 1.1+ compute (32-bit-only, PowerVR, software Vulkan) are honestly marked **Not Supported** for Frame Generation while keeping **Lightweight Performance Mode** utilities available.

### 20. Do I need Root or a PC to use GameZ?

No root and no PC required on Android 11+! Everything activates directly on your phone using Android's built-in Wireless Debugging with a step-by-step guide inside the app. On Android 10, you can use Shizuku, a quick one-line PC USB ADB command, or optional Root.

### 21. Do I have to set up Wireless Debugging every single time I play?

No. Once you pair and activate the engine, it stays active automatically in the background unless you manually turn off Wireless Debugging or reboot your phone — and reconnecting takes just one tap.

### 22. Does GameZ work on ALL games, or only PUBG / BGMI?

It works with virtually any Android game or app — you can even add any title manually using the **+ Add** library picker and save a dedicated Auto-Profile per game.

### 23. Will the overlay get stuck or block my screen when I reply to messages or go Home?

Never. The moment you pull down your notification shade, swipe to Recents, or go Home, GameZ instantly auto-pauses and clears the overlay, then seamlessly resumes the second you return to your game.

### 24. What is "Flow Scale" and which setting should I pick?

Flow Scale controls motion-tracking detail: **20%–35% Economy Mode** targets smooth 30 → 60 on mid/low GPUs, **50%** balances speed and clarity, and **65%–100%** delivers maximum detail on upper-mid and flagship GPUs. **AUTO** (default) automatically adapts to keep gameplay smooth and cool.

### 25. If I hide a game in the Private GameZ Vault, will I lose my game data or login?

Not at all! Hiding a game only removes its icon from your home screen and app drawer — all your data, updates, and logins stay 100% untouched. It launches directly from GameZ and includes a one-tap **Restore All** button anytime.

---

## Part 3: Troubleshooting

### 26. The APK download or the in-app update fails. What should I do?

First check that your phone has enough free storage and a stable internet connection. If the in-app update still fails, download the `v1.0.4` APK directly from [GitHub Releases](https://github.com/HM-dev3/GameZ/releases/latest) and install it over your current version. If the problem continues, report it with a **GameZ Device Report** so the updater logs can be checked.

### 27. The app shows "Wireless Bridge offline" or the engine does not arm. What should I do?

GameZ needs **Wireless Debugging** to stay ON while you play. After a reboot, or when Android turns Wireless Debugging off, reconnect inside GameZ. Also allow GameZ to run in the background: set battery to *Unrestricted* and allow autostart. On Infinix / Tecno, keep *USB Debugging* ON next to *Wireless Debugging*. See the OEM Tips in [README.md](README.md#oem-tips).

### 28. The overlay says "Capture blocked · Frame Gen inactive" in every game. What does it mean?

This message means the engine is active, but something that overlaps or blocks the screen is stopping frame generation. Turn OFF your phone's built-in gaming overlay (**Game Turbo**, **Game Booster**, **Games Toolkit**, **Ultra Game Mode**, **Moto Gametime**, **Game Genie**, **XArena / Game Mode**, and similar), close other screen recorders or mirroring apps, and open the game again. If it still fails, copy a **GameZ Device Report** and attach it to a new issue — the report shows the exact blocker.

### 29. The app says my device is incompatible or the features are locked. Why?

If your hardware cannot run Frame Generation (32-bit only, legacy PowerVR Rogue, software Vulkan, `< Vulkan 1.1`, Android 9, or a GPU that fails the real-time benchmark), GameZ switches to **Tools Suite Mode**. Frame Generation and GPU filters stay locked, but Deep Booster, Metrics HUD, Crosshair, Refresh Lock, Focus Shield, Footstep EQ, Clean Screenshot, Standard Screen Recorder, and Private Game Vault stay available. See [COMPATIBILITY.md](COMPATIBILITY.md) for the full list. If you think your chip should be supported, open an issue and paste the full **GameZ Device Report**.

### 30. The Metrics HUD, Crosshair, or Command Dock does not appear. What should I do?

Check that **Display over other apps** is allowed for GameZ. Check that **Fair-Play Mode** is off — it turns Crosshair and tactical filters off for competitive games. Also turn off competing OEM overlays. The HUD, Crosshair, and Command Dock open from the **Edge Beacon** at the screen edge; if the beacon is hidden, bring GameZ to the front and return to the game. If it still fails, attach a **GameZ Device Report** to a new issue.

### 31. Do I need Wi-Fi for Wireless Debugging? I only have mobile data.

Yes. Android's *Wireless Debugging* needs a Wi-Fi connection. A mobile data connection alone is not enough. Use a Wi-Fi network or a hotspot from another phone. On Android 10, GameZ shows a dedicated setup path (Shizuku, one-line PC USB ADB command, or optional Root).

### 32. Can I use an older version of GameZ?

The [Releases](https://github.com/HM-dev3/GameZ/releases) page publishes only the current official version. Older builds are not offered there. If a new version runs slower on your phone than an earlier one, open an issue with a **GameZ Device Report** — that helps the developer find and fix the regression.

### 33. Why does GameZ not work on Android 8 or older?

GameZ needs **Android 9 or higher** (Tools Suite Mode on Android 9). Frame Generation needs **Android 10 or higher** with a 64-bit `arm64-v8a` CPU and a hardware Vulkan 1.1+ GPU. Android 8.1 or older (`API < 28`) is not supported. See [COMPATIBILITY.md](COMPATIBILITY.md).
