# GameZ — Device & Processor Compatibility (v1.1.0)

## Minimum Requirements

- **Android 10 or higher (64-bit `arm64-v8a`)** · **Hardware Vulkan 1.1+ GPU** · **Zero Root needed** (Android 9 supported in Tools Suite Mode)
- **Android 11–17 activation:** Built-in Wireless Debugging, Shizuku, PC ADB, or optional Direct Root.
- **Android 10 activation:** One-tap Shizuku detection, copyable 1-line PC USB ADB command, or optional Root if present.
- **APK packaging:** Universal release APK (`arm64-v8a` + `armeabi-v7a`). Frame Generation and Vulkan iPad View require 64-bit hardware with Vulkan 1.1+ compute support.

## Automatic Hardware Verification, 7/7 Live Self-Test & 3-Tier Verdict

On first launch, GameZ benchmarks your device's real-world graphics performance and displays an upfront **3-tier Compatibility Verdict** (plus a 1-tap **Run Live Self-Test** in Settings verifying engine bridge, permissions, capture exclusion, and Vulkan compute):

- **Guaranteed · Verified Working** — Proven hardware path with full Frame Generation and 3-tier iPad View support.
- **Driver Check** — Emerging or variable driver path; GameZ runs conservatively and checks driver behavior before pushing higher multipliers.
- **Tools Suite Mode (Feature-Scoped)** — Incompatible chip or insufficient hardware compute budget (32-bit-only `armeabi-v7a`, legacy PowerVR Rogue GPUs, software Vulkan renderers, `< Vulkan 1.1`, or GPUs exceeding the real-time compute budget). Frame Generation and GPU post-processing shaders remain strictly locked with a clear per-device explanation, while non-FG gaming tools remain unlocked and usable. Only **Android 8.1 or older** (`API < 28`) blocks the app completely.

GameZ also displays clear in-app **Frame-Gen blocker diagnostics** whenever a competing OEM gaming overlay, invalid capture state, thermal/display constraint, or unsupported GPU prevents frame generation from running.

Behind the scenes, GameZ automatically selects the fastest safe engine tier:

1. **Flagship** — Full performance mode with `2×`, `3×`, and Custom multipliers (up to 240 Hz, panel-dependent), live 3-tier **iPad View (`WIDE` / `BALANCED` / `ULTRA`)**, plus `50%–100%` Flow Scale headroom.
2. **Upper-Mid** — Balanced mode with automatic `AUTO` Flow Scale tuning (with `35%` cap on Vulkan 1.1 compatibility paths and `1.5K` `3.1M` px fallback on **POCO X6 Pro** / **Redmi Turbo 3**).
3. **Economy Mode (`20%–35%` Flow Scale, sealed `2×` cap)** — Lightweight Vulkan 1.1 frame generation tuned for mid-range and budget GPUs targeting smooth `30 → 60` (`2×`) gameplay. Low-end devices are **strictly capped at `2×`** (cannot be spoofed or bypassed) to keep frame pacing stable and avoid overload drops.
4. **Tools Suite Mode** — Feature-scoped mode for Android 9+ devices whose hardware cannot run Frame Generation; clearly explains why Frame Generation, Flow Scale, GPU post-processing filters, and FPS-blended recording are locked while keeping **Obsidian Singularity Deep Booster, Metrics HUD & Ping, Aim Sight Crosshair, Touch Macros (`S / M / L / XL`), Refresh-Rate Lock, Focus Shield (DND / Brightness / Mistouch), Footstep EQ, Clean Screenshot, Standard Screen Recorder, and Private Game Vault** unlocked and working.

## Fully Supported & Recommended

### Snapdragon (Adreno 7xx / 8xx)
- e.g., Snapdragon 7+ Gen 2 (POCO F5 / Adreno 725) / 7 Gen 3 / 7+ Gen 3, 8 Gen 1 / 2 / 3, 8s Gen 3 / 4 (**POCO F7 / Adreno 825** with `v1.1.0` black-screen & HyperOS iPad View fixes), 8 Elite series (incl. **OnePlus 15 / Adreno 840** with `v1.1.0` Android 17 / ColorOS 17 iPad & overlay fixes)

### MediaTek Dimensity (8000 & 9000 Series)
- Modern Mali / Immortalis GPUs (e.g., Dimensity 8100, 8200, 8300, 8400, **8500-Ultra / POCO X8 Pro (`Mali-G720 MC8`)**, 9000, 9200, 9300, 9400, **9500s / `Mali-G925-Immortalis`**) with `v1.1.0` Mali AFBC & `VK_QUEUE_FAMILY_EXTERNAL` hardening

### Samsung Exynos (Xclipse GPU)
- Newer Exynos chips including **dedicated Samsung Galaxy A56 (`Exynos 1580` / `Xclipse 540`)** and **Galaxy A55 (`Exynos 1480` / `Xclipse 530`)** tuning, plus Exynos 2200 and 2400+

## Mid-Range & Economy Mode (Sealed `2×` Cap on Low-End)

- Supported mid-range and budget GPUs — including **Adreno 710, Adreno 702, Adreno 619, Adreno 610, Mali-G57 / G68 / G77 / G78 / G610 / G615**, benchmark-verified modern **Imagination B-Series (`BXM-8-256` on Dimensity 7020 / 7025)**, and chips such as **Snapdragon 4s Gen 2 / 680 / 685 / 695 / 720G / 778G / 865 / 870 / 888**, **Exynos 1280**, **Dimensity 700 / 6080 / 6100+ / 6300 / 7050 / 7200 / 7300**, **Helio G85 / G99 / G99 Ultra / G100 / G200** (including **Infinix Hot 60 Pro / XOS 15 144 Hz**), **iQOO Neo 7 (Mali-G610 MC6)**, **Vivo Y28s**, **Redmi 13C**, **Tecno Spark 20 Pro+**, **Galaxy M33**, **Galaxy A03**, **OPPO A5x**, **OnePlus Nord**, **Realme 9 SE**, **Nothing Phone 1**, **Xiaomi Pad 7**, and **Google Tensor** — automatically switch into Economy Mode when needed.
- **Recommended settings:** leave **Flow Scale on `AUTO`** (or `20%–35%` Economy Mode), `2×` multiplier (`30 → 60` on 60 Hz panels), and `0%` Sharpness.

## Recommended Setup for Best Thermals & Smoothness

- **Turn OFF your phone's built-in gaming overlay:** Disable **Game Turbo** (POCO / Xiaomi / Redmi), **Game Booster** (Samsung), **Games Toolkit** (OnePlus / realme / OPPO), **Ultra Game Mode** (vivo / iQOO), **Moto Gametime** (Motorola), **Game Genie** (ASUS), **XArena / Game Mode** (Infinix / Tecno), built-in FPS counters, chat bubbles, and other floating boosters before playing. Competing overlays fight GameZ while it generates frames and can cause stutter, flicker, or FPS drops.
- **Use a phone cooler during Frame Generation:** Higher FPS (`2×` / `3×`) drives extra GPU and display throughput, which naturally increases battery drain and heat. Pairing GameZ with an active phone cooler prevents thermal throttling, protects battery health, and holds boosted FPS steady.
- **Keep Flow Scale on `AUTO`:** GameZ automatically eases Flow Scale down when your phone warms up and steps back up once temperatures cool.

## Not Supported for Frame Generation (Tools Suite Mode Only)

- 32-bit-only (`armeabi-v7a`) devices
- Legacy PowerVR Rogue GPUs (e.g., PowerVR Rogue GE8320, GE8322, GM9446)
- Software / CPU Vulkan renderers
- Devices lacking **Vulkan 1.1+** hardware graphics drivers
- Android 9 (API 28)

---

If your phone is Android 10+ (64-bit `arm64-v8a` with Vulkan 1.1+), GameZ will automatically verify your hardware and pick the fastest safe mode on first launch. Need help with a specific phone? Join our [Discord Community](https://discord.gg/mwfHqfJZp) or watch the [Quick Tutorial](https://youtube.com/shorts/z59t1zYZw_Y).
