# Changelog

All notable changes to GameZ are documented in this file.

## v1.1.0 — 2027-01-02

Major feature, UI, cross-vendor Vulkan, iPad View, and Touch Macro release — completing a full forensic audit across all 551 historical issues and live multi-device validation across Android 10–17.

> **7-Day Update Notice:** All previous builds (`v1.0.4`, `v1.0.3`, `v1.0.2`, `v1.0.1`, `v1.0.0`, and `v1.0.0-beta.41`) are automatically notified and have a **7-day (1-week)** update window to upgrade to **v1.1.0** before locking until updated. `v1.0.0-beta.40` and earlier require an immediate update.

- **Unified 3-Tier iPad View (`WIDE` / `BALANCED` / `ULTRA` + `OFF`) & Zero Black-Screen Engine:**
  - Replaced legacy manual/experimental iPad sizing with three hardware-calibrated, Vulkan `16 px`-aligned presets (`WIDE`, `BALANCED` `4:3`, `ULTRA`) switchable live mid-match from the floating Command Dock with clean native resolution/density restoration on exit or Home.
  - Fixed POCO F7 (`Adreno 825` / HyperOS 2–3) complete black screen on iPad Mode activation and eliminated OnePlus 15 (`Adreno 840` / ColorOS 17 / Android 17) mid-match overlay disappearance when customizing iPad View or upgrading over a live background daemon.
  - Added automatic stale-daemon detection & seamless self-handoff across `versionCode`, protocol version, and APK path changes, paired with backward-compatible VirtualDisplay fallback (`PrivilegedVirtualDisplayCompat`) so users updating from `v1.0.4` never lose overlays or resize support.
  - Fixed multi-task game liveness detection so in-game sign-in or billing dialogs never falsely trigger iPad auto-exit, debounced transient OEM focus blips so open Command Docks stay pinned, and raised heavy UE4/Unity swapchain resize timeouts.
- **Gaming-Tier Touch Macros (`RAPID TAP`, `MULTI COMBO`, `RECORDED`) + `XL` Triggers:**
  - Added full external Touch Macro engine supporting `1–100 taps/s` Rapid Tap (`HOLD` / `TOGGLE` / `BURST`), `2–8` pin Multi Combo (sequential or synchronized `SYNC`), and live gesture recording (`0.25×–4.0×` playback) with optional timing/position variance.
  - Built a dynamic `0..9` Unified Multi-Touch Pointer Merger engineered for Unreal Engine 4/5 (`PUBG MOBILE`) and Unity so simultaneous human fingers and macro pins never drop inputs or trigger `ACTION_CANCEL`.
  - Added **`XL` (`116 dp`, `2×` Large)** macro trigger button size (`S | M | L | XL`), automatic Fair-Play Mode lockout, and transparent PvP disclosure in the Anti-Cheat Safety Audit.
- **Frameless Continuous Obsidian Singularity Deep Booster:**
  - Replaced static boost progress bars with a continuous `dt`-integrated monochrome Obsidian Singularity animation (`IDLE → LOCKING → IMPLODING → SUPERNOVA → SETTLED`) rendering completely frameless over GameZ's native obsidian and Liquid Glass surfaces in both the app and the in-game Command Dock `TOOLS` tab — zero restart pop on tap and smooth non-clipping progress text.
  - Protected Shizuku and root managers from accidental background force-stop during Deep Boost.
- **Upgraded 5-Tab Liquid Glass Command Dock & Visual Polish:**
  - Reorganized the floating Command Dock into five clean tabs (`Z-FG · TOOLS · MACRO · HUD · AIM`), upgraded expandable sections (`VISUALS`, `REC SETTINGS`, macro cards) with twin tapered hairline orbiting specular light and compact uniform segmented controls, restored ambient Seasonal Snow inside the live dock, removed duplicate quick actions from `Z-FG`, and replaced circular crosshair frames with angular tactical **`BRACKET`** styling.
  - Fixed `Settings` status-bar clearance on tall camera-island displays, eliminated spurious `"Usage Access missing"` self-test warnings when the privileged engine is active (`7 passed · 0 warnings · 0 failed`), and fixed `CENTER DOT` dock toggling.
- **Pre-Launch Quick Tutorial & Optional Community Discord:**
  - Added an optional, skippable **Quick Tutorial** screen (`https://youtube.com/shorts/z59t1zYZw_Y`) right before entering the dashboard (also replayable anytime from Settings).
  - Added an optional **Discord Community** card (`https://discord.gg/mwfHqfJZp`) directly beneath the one-time YouTube / Instagram / TikTok verification gate (while keeping Discord strictly optional).
- **Deep Cross-Vendor Vulkan, Recorder & Stability Hardening (551-Issue Forensic Audit):**
  - Eliminated a 4-thread `AImageReader` teardown deadlock & use-after-free during rapid back-to-back iPad preset switches (`21/21` consecutive dock switches verified with `0` CloseGuard/ANR issues).
  - Fixed `VK_QUEUE_FAMILY_EXTERNAL` fallback, `vkGetAndroidHardwareBufferPropertiesANDROID` pre-bind memory requirements, non-`DEVICE_LOCAL` AHB heap support, `AHardwareBuffer` double-release, retired swapchain teardown order, `rcas_present.frag` uniform control flow, and FP32 probe fallback across Adreno 8xx UBWC, Mali AFBC, Exynos Xclipse, Tensor, and PowerVR Android 9–17 devices.
  - Fixed Screen Recorder pause killing audio threads (audio now stays synchronized across Pause & Resume), VirtualDisplay resume `CLOCK_BOOTTIME` freeze, portrait alignment/cap swapping, 450 ms screenshot timeout deadlock, hardware Volume-key non-pause, Footstep EQ transient latch, direct game-to-game Fair-Play profile switching, buffered self-update writes, and Wireless ADB IPv6/ephemeral SPKI trust recovery.

### Release File
- `GameZ-v1.1.0.apk` (`8,058,249` bytes, universal `arm64-v8a` + `armeabi-v7a`)
- SHA-256: `a7848aa68edbc03410135d577eab946d1fb3bb296d5c7f5bc9f1d9976f99c96a`
- Signing Cert SHA-256: `5b1b33741cf3338ed8687f59b61a915624ae9a196ec50b5f9477ebfed2c6e1b3`

---

## v1.0.4 — 2026-12-30

Major first-launch reliability, unstoppable Frame Generation, mid-range performance, and professional Tools Suite Mode release across Android 9+ devices.

> **Update Notice:** Existing users on `v1.0.3`, `v1.0.2`, `v1.0.1`, `v1.0.0`, and `v1.0.0-beta.41` are automatically notified and GameZ automatically downloads and stages **v1.0.4** in the background (24-hour update window); `v1.0.0-beta.40` and earlier require an immediate update.

- **Instant First-Launch Frame Generation:**
  - Eliminated startup race conditions between portrait-to-landscape rotation, capture surface attachment, initial configuration sync, and dark splash-screen guards so Frame Generation starts immediately without leaving and returning to the game.
  - Expanded HyperOS 3 / 4 overlay exclusion, root surface-layer lookup, trusted-overlay fallback, and system opacity unlock, while moving capability probing off the main thread.
- **Unstoppable Frame Generation Under Heat & Load:**
  - Removed 60 Hz, thermal, and overload engine detaches and permanent black-screen lockouts so Frame Generation keeps recovering and running continuously under heavy load or high temperatures.
- **Faster Mid-Range & 2K Synthesis + Dedicated HDR Fast Path:**
  - Automatically routes downscaled captures (including Adreno 619, Adreno 610, Adreno 640 2K, and Mali-G57) through fast capture-resolution compute synthesis with a lightweight upscale pass, eliminating upscaled fragment-warp overhead and mid-match stalls.
  - Added a dedicated lightweight 1-tap HDR vibrance shader path to avoid heavy multi-filter shader spills on mid-range GPUs, and gated acquire-timeout swapchain resets to prevent unnecessary freezes.
  - Added Transsion HiOS 16 `refresh_rate_mode` support and fixed Shizuku service version and pre-warmed capability reporting in Device Reports.
- **Professional Tools Suite Mode:**
  - Devices whose hardware cannot run Frame Generation (32-bit Android, legacy PowerVR Rogue, software Vulkan, `< Vulkan 1.1`, or GPUs exceeding the real-time compute budget) now keep **Deep Booster, Metrics HUD & Ping, Aim Sight Crosshair, Refresh Rate Lock, Focus Shield, Footstep EQ, Clean Screenshot, Standard Screen Recorder, and Private Game Vault** unlocked, with clear per-device explanations of why Frame Generation features are locked.

### Release File
- `GameZ-v1.0.4.apk` (`8,195,574` bytes, universal `arm64-v8a` + `armeabi-v7a`)
- SHA-256: `7c064a93d98ccab4979735130c4bb342208b2501f8c6c75436e9551ec12a9056`
- Signing Cert SHA-256: `5b1b33741cf3338ed8687f59b61a915624ae9a196ec50b5f9477ebfed2c6e1b3`

---

## v1.0.3 — 2026-12-30

Major stability, reliability, and cross-ROM compatibility release removing aggressive anti-tamper friction, fixing OEM overlay/shade/recorder detection issues, and hardening Vulkan recovery across Android 9+ devices.

> **Update Notice:** Existing users on `v1.0.2`, `v1.0.1`, `v1.0.0`, and `v1.0.0-beta.41` are automatically notified and GameZ automatically downloads and stages **v1.0.3** in the background (24-hour update window); `v1.0.0-beta.40` and earlier require an immediate update.

- **Zero False Integrity Blocks & Offline-Ready Launch:**
  - Removed aggressive anti-hooking heuristics, live memory scanning, hidden mid-game traps, and offline/post-reboot lockouts so legitimate devices running OEM Game Boosters, Shizuku, Developer Options, or custom ROMs never hit false blocks or silent exits.
  - Removed brittle custom TLS CA allowlisting in the updater (relying on Android's standard OS TLS validation plus strict SHA-256 and release-certificate checks on downloaded APKs), fixing update download failures behind AdGuard, private DNS, or custom ROM certificate stores.
- **OEM Overlay, Notification Shade & External Recorder Fixes:**
  - Removed blanket auto-mirror virtual-display flagging so OEM background virtual displays (Transsion SmartPanel, ColorOS/Oplus CarLink, HyperOS Mirror) no longer falsely pause GameZ as an external screen recorder.
  - Added Android 12–14 hex window-flag (`FLAG_NOT_FOCUSABLE`) parsing and foreground-focus guards in notification-shade detection so collapsed OEM shades never keep the overlay stuck paused over games.
  - Fixed floating-window detection alongside GameZ's active VirtualDisplay and enabled foreground polling unconditionally in tools-only mode.
- **OS-Agnostic Core, Sandboxed OEM Add-Ons & Vulkan Recovery:**
  - Isolated optional OEM/hidden Android APIs behind a runtime capability sandbox so any ROM-blocked toggle disables itself cleanly without crashing or flickering frame generation; added external-format `VkSamplerYcbcrConversion` fallback and `AttachedSurfaceControl` HyperOS 3 exemption.
  - Added automatic Vulkan swapchain recreation after repeated acquire timeouts on stalled Mali, Unisoc, and MediaTek buffer queues, plus automatic Safe Mode recovery (`FP32`, `25%` Flow Scale, filters off) and 1-tap structured failure diagnostics in Device Report.
  - Completed modern PowerVR `BXM-8-256` unblock, added OriginOS refresh keep-alive, promoted fast Unisoc T820 (`<= 3.0 ms`) GPUs to native capture resolution, raised proven-session dark-scene grace to `8.0s`, fixed Flow Scale pause/resume sync, and paired MediaCodec `KEY_LEVEL` with `KEY_PROFILE` so saved recordings play cleanly in Samsung / MediaTek / Exynos video players.

### Release File
- `GameZ-v1.0.3.apk` (`8,107,402` bytes, universal `arm64-v8a` + `armeabi-v7a`)
- SHA-256: `56f9a7a44972b13e42153e886cba4f8815d165c567f42255265d2cf62feb61f7`
- Signing Cert SHA-256: `5b1b33741cf3338ed8687f59b61a915624ae9a196ec50b5f9477ebfed2c6e1b3`

---

## v1.0.2 — 2026-12-29

Comprehensive post-launch regression & stability release fixing every verified issue reported between the beta builds and `v1.0.0` / `v1.0.1` across frame pacing, Android 16/17 overlays, Wireless Debugging discovery, GPU probing, and HUD alerts.

> **Update Notice:** Existing users on `v1.0.1`, `v1.0.0`, and `v1.0.0-beta.41` are automatically notified to update to **GameZ v1.0.2** (24-hour update window); `v1.0.0-beta.40` and earlier require an immediate update.

- **Frame-pacing stutter & jitter fix (`CaptureDupFilter`):**
  - Disabled duplicate precheck on `60 Hz` displays where `16.67 ms` capture cadence is normal (fixing massive frame drops on `60 Hz` phones).
  - Added clean-motion streak decay so isolated single-frame pauses during long matches never accumulate into a false trigger, tightened burst activation (`4` consecutive interleaved hits), and shortened clean-motion deactivation from `300` to `45` frames.
  - Lowered precheck fence wait from `12 ms` to `2–4 ms` (`refresh_ns / 3`) and auto-deactivated precheck after `2` consecutive timeouts so it can never stall a `120 Hz` / `144 Hz` / `165 Hz` GPU pipeline.
- **Android 16 / 17 overlay, HUD & notification-shade detection fix:**
  - Anchored foreground package detection strictly to `Display: mDisplayId=0` so GameZ's own `VirtualDisplay` can no longer truncate `mCurrentFocus` on Android 16/17 devices, and fixed the `dumpsys activity activities` fallback when `dumpsys window` yields an empty focus.
  - Fixed notification-shade detection to skip `WindowStateAnimator{NotificationShade}` entries and reject zero-surface / hidden / non-ready shade layers (`mHasSurface=false`, `mDrawState=NO_SURFACE`, `isReadyForDisplay()=false`, `mViewVisibility=0x4/0x8`) that falsely held games paused on One UI 9.0 / Android 17.
  - Promoted `MEDIA_PROJECTION` foreground service type immediately on service start when capture consent/projection is staged and waited briefly for overlay initialization before switching to the launched game activity.
- **Clean in-game HUD, auto-dismissing 60 Hz / bypass notices & solid Edge Beacon:**
  - Auto-dismisses non-fatal `60 Hz`, native-max-Hz, and advisory alert pills after `5 seconds` per session instead of keeping them permanently pinned over gameplay, and tailors copy for native `60 Hz` panels vs high-Hz panels locked to `60 Hz`.
  - Restricted `"FG BLOCKED"` on the FPS HUD to genuine hard blockers (never shown for advisory or `60 Hz` passthrough notices).
  - Upgraded the in-game **Edge Beacon** from a `SurfaceView` to a hardware-accelerated `View` so the floating bar never vanishes on static menus or flickers on the screen edge.
  - Increased `60 Hz` swapchain acquire timeout headroom (`14 ms` real / `10 ms` generated) to eliminate spurious `60 Hz` acquire timeouts.
- **Mali FP16, HyperOS 3 exclusion, `mid-low` Flow Scale & `Adreno 610` probe fixes:**
  - Raised runtime FP16 probe corruption threshold (`2 -> 4` consecutive failures with `realSum >= 20.0`), cleared stale `.precision` files when the hardware benchmark validates FP16, and routed Mali FP16 fallback to fast `VK11` instead of slow `FP32` (fixing Pixel 8a / `Mali-G715` FPS drops).
  - Extended root `SurfaceControl` extraction (`AttachedSurfaceControl` hidden-API exemption + `getViewRootImpl()` + `mBlastSurfaceControl` fallback) to eliminate false `80% opacity` blockers on HyperOS 3, refreshed the settle watchdog timer when upgrading capture stages (preventing false `"Capture blocked"` trips), and migrated stale oversized manual `mid-low` Flow Scale values (`> 22%`) back to `AUTO` (`20%`).
  - Benchmarked `mid-low` GPUs directly at their true `20%` runtime workload with a dedicated deadline (`HW_VERDICT_SCHEMA = 28`, `PROBE_SCHEMA_VERSION = 27`, keeping the strict `15.0 ms` real-time cutoff intact).
- **Wireless Debugging mDNS recovery, dismissible notifications & faster manifest failover:**
  - Fixed `WirelessAdbDiscovery` state wedge on `onStartDiscoveryFailed`, serialized async `stopServiceDiscovery` → `start` with a `500 ms` fallback, added exponential watchdog backoff (`8s -> 15s -> 30s -> 60s`), and surfaced an actionable recovery card when Android's `adb_wifi_enabled` stops broadcasting.
  - Detached foreground service on failed pairing notifications and added a **Dismiss** button so notifications can always be cleared cleanly.
  - Prioritized GitHub Contents API and `hasibm.com` ahead of cached `cdn.jsdelivr.net@main` with `5s/6s` per-tier failover timeouts and automatic uncached retry on stale CDN responses.

### Release File
- `GameZ-v1.0.2.apk` (`8,105,658` bytes, universal `arm64-v8a` + `armeabi-v7a`)
- SHA-256: `dc6f78966b0c5c5376f1d3bd46f4482f181660df660497e028ba77957670e878`
- Signing Cert SHA-256: `5b1b33741cf3338ed8687f59b61a915624ae9a196ec50b5f9477ebfed2c6e1b3`

---

## v1.0.1 — 2026-12-29

Targeted compatibility, account-verification reliability, and Vulkan 1.1 optical-flow stability update fixing proven post-launch issues from `v1.0.0`.

> **Update Notice:** Earlier builds (`v1.0.0` and `v1.0.0-beta.41`) are automatically notified to update to **GameZ v1.0.1** (24-hour update grace window); `v1.0.0-beta.40` and earlier require an immediate update.

- **Real-time `2×` VK11 compute budget fix (`Adreno 610` & `Mali-G57`):** Raised the Economy `2×` VK11 benchmark cutoff from `11.5 ms` to `15.0 ms` (matching the `16.67 ms` budget of `30 → 60 FPS` and accounting for the heavier non-fused benchmark pass), keeping `mid-low` GPUs strictly sealed at `2×` for stability. Automatically invalidates stale `v1.0.0` verdicts (`HW_VERDICT_SCHEMA = 27`, `PROBE_SCHEMA_VERSION = 26`) so affected phones re-verify cleanly on first launch.
- **Benchmark-driven modern Imagination B-Series (`BXM-8-256`) support:** Stopped blanket-blocking all Imagination vendor IDs before benchmarking. **Legacy PowerVR Rogue GPUs** (`GE83xx`, `GM9xxx`, etc.) remain strictly rejected, while modern **B-Series (`BXM-8-256` on Dimensity 7020 / 7025)** now runs the real Vulkan compute benchmark and unlocks **`Supported · 2× Balanced`** only when verified.
- **Persistent follow-verification across OS background kills:** Synchronously commits pending verification timestamps to disk when opening YouTube, Instagram, or TikTok and reconciles them on launch and resume (with reboot clock-reset safety) so verification never resets to `0/3` on devices that close background apps aggressively.
- **Samsung Galaxy A55 (`Exynos 1480` / `Xclipse 530`) mode-switch distortion & duplicate-filter fix:**
  - Automatically clears stale Vulkan 1.1 temporal flow history and enforces a full 2-frame warmup on Frame-Gen multiplier changes and scene cuts.
  - Re-reads live config after the duplicate pre-filter fence wait so mid-frame multiplier changes never feed stale settings.
  - Tightened `CaptureDupFilter` (`55 ms` max heartbeat, `3` interleaved fast-cadence frames, arrival-interval check) so normal `30 FPS` frames on `120 Hz` displays are never dropped.

### Release File
- `GameZ-v1.0.1.apk` (`8,094,486` bytes, universal `arm64-v8a` + `armeabi-v7a`)
- SHA-256: `8fd2ce4a324ac5f8e75926deb1e54d11889d1db94481229f06949696a8662f2e`
- Signing Cert SHA-256: `5b1b33741cf3338ed8687f59b61a915624ae9a196ec50b5f9477ebfed2c6e1b3`

---

## v1.0.0 (Official Release) — 2026-12-29

Official global release of **GameZ v1.0.0** — native Rust + Vulkan Frame Generation, 7 upgraded live visual filters, ultra-light zero-copy screen recorder, smart background auto-updater, Fair-Play Mode, and complete gaming performance suite for Android (Zero Root).

> **Important Update Notice:** Earlier beta builds will prompt you to update to **GameZ v1.0.0**. **`v1.0.0-beta.41` has 24 hours** to update before locking until updated; **`v1.0.0-beta.40` and earlier** require an immediate update to continue.

- **Official release polish:** Removes all beta labels across the app and graduates the pure monochrome Obsidian Black & Pearl White Liquid Glass interface, synced Boot Splash audio, refreshed chrome Z logo, and unified Low Latency toggle layout.
- **7 upgraded live Vulkan visual filters:** Stronger, sharper, single-blend, NaN-safe rendering across **Shadow / Night-Vision**, **Tactical Edge**, **True OLED Black**, **Anime / Cel-Shaded**, **Cyberpunk**, **Thermal Scope**, and **Eye-Care Warm** — with explicit Fair-Play lock indicators on tactical filters.
- **Ultra-light zero-copy Vulkan screen recorder:** Hardware **H.265** default with sublinear auto-bitrate, **192 kbps** AAC audio (simplified clean UI with no bitrate clutter), and live premultiplied **HUD / Crosshair / Command Dock** overlay compositing with zero frame-generation interference, plus a **Clean gameplay** toggle and **1-tap Clean Screenshot**.
- **Smart background auto-updater:** Silent background download with **SHA-256 verification**, 3-tier install engine, reopen-to-install safety, anti-boot-loop protection, and a post-update **What's New** dialog.
- **Cross-device stability & hardware protection:**
  - Android 10–17 overlay exclusion and trusted-opacity fix so HUD and Command Dock stay crisp and never double inside optical flow.
  - Adaptive zero-copy duplicate-frame pre-filter for clean cadence and optical flow on 120 Hz VirtualDisplay capture.
  - Preserves hardware-calibrated `sfLead = 3` and 2 in-flight generated frames with **Low Latency ON** on high-refresh Android 17 devices.
  - Dedicated **Samsung Galaxy A56 (`Exynos 1580` / `Xclipse 540`)** tuning alongside broader Adreno, Mali, Immortalis, and Xclipse compatibility.
  - Strict incompatible-chip rejection (32-bit, PowerVR, software Vulkan, `< Vulkan 1.1`) and sealed **2× low-end cap** with clear Frame-Gen blocker notices.
- **Fair-Play Mode & Anti-Cheat Footprint Audit:** Optional competitive Fair-Play mode locking Crosshair, Tactical Filters, Mistouch Guard, Hyper Lock, Auto-Boost, and Vault Hide off, paired with a transparent environment audit in Settings.

### Release File
- `GameZ-v1.0.0.apk` (`8,090,902` bytes, universal `arm64-v8a` + `armeabi-v7a`)
- SHA-256: `a83c11e15df2b3bad54858f7937954c5c82f1cf5a291269473286d02630b0b0b`
- Signing Cert SHA-256: `5b1b33741cf3338ed8687f59b61a915624ae9a196ec50b5f9477ebfed2c6e1b3`

---

## v1.0.0-beta.41 (Open Beta) — 2026-12-23

**One-time support gate.** After installing this update, GameZ asks you once to follow GameZ on YouTube, Instagram, and TikTok — the only support we ask for — and unlocks once all three are opened. The gate is shown only once and never again; everything else is unchanged from v1.0.0-beta.40.

> Earlier beta builds have **24 hours** to update to **v1.0.0-beta.41** before they lock until updated.

- **One-time Follow Gate on first launch:** A new first-launch screen asks you to **Subscribe on YouTube** (`@Hasib_on`), **Follow on Instagram** (`@hasib_on_`), and **Follow on TikTok** (`@hasib_on`). Each card opens the profile and marks itself done when you return; **Continue** unlocks only after all three are opened. The screen states: *"This is the only support we want."*
- **Asked once, never again:** The gate is stored locally after completion (`support_gate_done`) and never reappears on later launches or updates. A fresh install shows the same one-time gate before the permission setup.
- **Unchanged from v1.0.0-beta.40:** Pure monochrome Obsidian Black & White Liquid Glass UI, 3-tier Compatibility Verdict, cross-device ghosting fix, Mali / Vulkan 1.1 fixes, and the signed 24-hour daily online check-in.

### Release File
- `GameZ-v1.0.0-beta.41.apk` (SHA-256: `957600541c1c515b56c6dcb7810707bd5652d9c56e2b21df5a721f62e4202157`)

---

## v1.0.0-beta.40 (Open Beta) — 2026-12-23

Final pre-release polish, **pure monochrome Obsidian Black & White Liquid Glass UI overhaul**, cross-device 80%-opacity ghosting fix, Mali / Vulkan 1.1 probe & FPS-drop fixes (including **iQOO Neo 7**, **POCO X6 Pro**, **Realme 9 SE**, **Nothing Phone 1**), hardened daily check-in, and crystal-clear 3-tier Compatibility Verdict.

> Earlier beta builds have **24 hours** to update to **v1.0.0-beta.40** before they lock until updated.

- **Pure monochrome Obsidian Black & White Liquid Glass UI:** Redesigned the entire app and in-game Floating Command Dock with Aperture Boot Splash, multiplier-reactive 3D hero, monochrome Boost Reactors, streamlined Edge Beacon, updated 4-scene Field Guide, once-per-fresh-launch `2×` / `3×` / cooler advisory, and upfront **3-tier Compatibility Verdict** (`Guaranteed · Verified Working`, `May Not Work · Beta`, or `Not Working · Unsupported`).
- **Cross-device 80%-opacity ghosting / bleed-through fix:** Applied `maximum_obscuring_opacity_for_touch = 1.0` first in the privileged daemon with `cmd settings` fallback, forced two-step alpha relayout, re-applied when Sharpness/HDR toggles on mid-game, and added `350 ms / 900 ms / 2000 ms` retries for slow OEM observers. Scoped `TRANSFER_SRC` strictly to generated outputs to restore Adreno UBWC compression.
- **Mali / Vulkan 1.1 probe starvation & FPS-drop fixes:** Fixed `vk11Ms=-1.0` false-unsupported detection across **iQOO Neo 7** (`Mali-G610 MC6`), **Vivo Y28s**, **Redmi 13C**, **Tecno Spark 20 Pro+**, **Galaxy M33**, **Galaxy A03**, and **OPPO A5x** (`PROBE_SCHEMA_VERSION = 14`). Capped Vulkan 1.1 `AUTO` Flow Scale at `35%` (including `Mali-G610` and `Adreno 642`) to stop full-native saturation that lowered FPS below native on **iQOO Neo 7**, **Realme 9 SE**, **Nothing Phone 1**, and **iQOO Z5**. Lowered upper-mid `1.5K` fallback threshold to `3.1M` px (**POCO X6 Pro**, **Redmi Turbo 3**), included `passthrough_direct` in below-native bypass (`14` / `10` ticks), and shipped pure `highp` Vulkan 1.1 shaders.
- **Cross-OEM stability, diagnostics & security:** Fixed Android 17 refresh-change silent reacquisition (**Galaxy S24 Ultra**), ColorOS `1 -> 0` refresh unlock (**Realme 12 Pro+**), HyperOS Focus Shield & mistouch drag (**Redmi Turbo 3**), dock z-order (**Redmi 13C**), sub-20 FPS passthrough floor (**Infinix GT 30**), Adreno 610 clarity (**Redmi Note 12 4G**), tablet probe dimensions (**Xiaomi Pad 7**), and manual-mode thermal safety (**Galaxy S23+**). Upgraded **Copy Device Report** diagnostics and hardened Ed25519 daily online check-in + APK certificate pinning + anti-rollback.

### Release File
- `GameZ-v1.0.0-beta.40.apk` (SHA-256: `8b75892000936ab1a933b0e0d34ad6253de22cf95d166b6887c627dd7b95f71f`)

---

## v1.0.0-beta.39 (Open Beta) — 2026-12-22

Major stability, anti-flicker, and Vulkan 1.1+KHR regression fix release covering Xiaomi 14T Pro (144 Hz HyperOS 3), Redmi Note 14 series, OnePlus Nord 3 (Mali-G710), and cross-device efficiency.

> Earlier beta builds have 24 hours to update to **v1.0.0-beta.39** before they lock until updated.

- **Vulkan 1.1+KHR upper-mid Mali regression fix:** Preserved benchmarked compatibility markers at runtime, allowed upper-mid Vulkan 1.1+KHR runtime fallback, upgraded the compatibility benchmark to a 7-sample median, and bumped the automatic hardware probe schema (`v12`) — fixing the beta.37/38 drop from 120 FPS to 90–98 FPS on OnePlus Nord 3 (Dimensity 9000 / Mali-G710 MC10) and similar devices.
- **144 Hz / HyperOS anti-jitter & refresh harmonization:** Harmonized fallback refresh-rate keys when 144 Hz panels settle near 120 Hz (preventing conflicting `min=144` vs `peak/miui=120` settings), classified `Mali-G720-Immortalis` GPUs as flagship (Xiaomi 14T Pro / Dimensity 9300+), stabilized fractional cadence drift and immediate-present handling on 144 Hz / LTPO displays, and reset warmup cleanly after static-frame sleep and scene cuts.
- **Overlay stability, leak fixes & pure-`highp` shader accuracy:** Deduplicated overlay surface layout/resume transitions, fixed `SurfaceControl` and `Transaction` handle leaks in the privileged daemon, hardened `linkToDeath` and root-daemon startup timeouts, synchronized telemetry snapshot reads, and kept Spatial Sharpness and compatibility motion estimation in pure `highp` to eliminate Adreno precision artifacts and black/dimmed frames.
- **Lower CPU, binder & thermal overhead:** Merged privileged shell queries and HyperOS refresh broadcasts, added adaptive lightweight telemetry polling (`500 ms` when the HUD and drawer are hidden), and calmed refresh watchdog intervals to reduce heat and battery drain without losing responsiveness.

### Release File
- `GameZ-v1.0.0-beta.39.apk` (SHA-256: `1c50c606b2be76d5ca6fa347f2e6cdc7f3632be13cadf5cc430c40aab0a03332`)

---

## Previous Beta Highlights

### v1.0.0-beta.38 (Open Beta) — 2026-12-21
- Rewrote the Vulkan 1.1 compatibility motion engine (branchless shaders with explicit image barriers and single in-flight generated draw pacing) eliminating scope FPS spikes and stutter on Adreno 710, Adreno 610, Adreno 642L, and Exynos Mali-G68, fixed Samsung One UI 8 Adaptive 120 Hz, legacy OxygenOS 11 90 Hz (OnePlus 7T), and Motorola 90/120/144 Hz refresh keys, strengthened overload native-FPS protection, eliminated the 5–10 s game launch UI freeze, and improved combat FPS accuracy.

### v1.0.0-beta.37 (Open Beta) — 2026-12-21
- Enabled the full Z Frame Generator backend on Vulkan 1.1 + KHR drivers (including Android 17 HyperOS 4.0 ports on Adreno 7xx) via in-memory SPIR-V 1.4 compatibility patching, fixed Vulkan 1.1 motion synthesis, fixed Spatial Sharpness brightness/contrast shifting (`highp` float and corrected anti-ringing), and fixed Android 17 HyperOS 4.0 overlay dimming.

### v1.0.0-beta.36 (Open Beta) — 2026-12-21
- Fixed jitter and dropped generated frames on 120/144 Hz screens with fractional cadence and two in-flight generated frames on Vulkan 1.3, tightened Arm Mali capture acquire-semaphore sync ordering, cleared stale lightweight fallback markers and removed double-exposure ghost blending on upper-mid GPUs, fixed overlay drawer opening and Recents game switching, extended HyperOS PowerKeeper refresh overrides to the overlay package, and silenced false 60 Hz warnings during LTPO idle and loading screens.

### v1.0.0-beta.35 (Open Beta) — 2026-12-21
- Fixed HyperOS and ColorOS screen-recorder collisions with virtual-display detection and auto-resume, added HyperOS `secure/user_refresh_rate` and PowerKeeper overrides, fixed 60 Hz ColorOS 12.1 overlay blinking and collapsed status-bar false pauses, reset stuck consent-capture flags, and restored the previous minimalist white boot splash animation.

### v1.0.0-beta.34 (Open Beta) — 2026-12-21
- Fixed the ~10-second drop back to native FPS on Mali-G68, Adreno 618, and Snapdragon 8 Gen 2, kept cadence locked across 100–350 ms game hitches (Minecraft), kept healthy native capture active without startup downgrades, fixed Adreno 740 cold-clock probe misclassification, sped up Sharpness/HDR shaders, respected manual Screen Sharing stops, and simplified Engine and Control Dock notices.

### v1.0.0-beta.33 (Open Beta) — 2026-12-21
- Native Vivo / iQOO (OriginOS & FuntouchOS) RMS refresh-rate locking and anti-dimming protection, Dimensity 7200 / 7300+ stability and anti-glow fixes, older flagship tier upgrades (Snapdragon 855/865/870/888, Exynos 2100, Dimensity 1200), Adreno 618 acquire-timeout recovery, OxygenOS 17 touch-swipe fix, HyperOS 4.0 stale-daemon upgrade fix, and reworked boot splash and Field Guide animations.

### v1.0.0-beta.32 (Open Beta) — 2026-12-21
- Economy Mode motion-tracking & Adreno 618 / Android 12 overlay visibility fixes, Adreno 610 / Snapdragon 685 FPS-drop & sync-stall fixes, Infinix Hot 60 Pro (Helio G200 / XOS 15 144 Hz) & Dimensity 6080 / 6100+ / 6300 / Adreno 702 support, and live update countdown timer.

### v1.0.0-beta.31 (Open Beta) — 2026-12-21
- Flagship stability & pacing fixes (incl. POCO F7), OnePlus 9R & Adreno 6xx / OxygenOS black-screen fixes with 4-stage capture fallback, Motorola (Hello UI / Moto Gametime), Helio G99 Ultra & Redmi Note 13 / Note 12 (Adreno 610) Economy Mode support, faster/cooler engine, and redesigned checklist dialogs.

### v1.0.0-beta.30 (Open Beta) — 2026-12-21
- Lighter Vulkan 1.1 Economy Mode for budget and mid-range Adreno, Mali, Exynos, and Dimensity chips, Adreno 618/619/640 anti-blink & Mali-G610 fixes, improved Android 16/17 capture fallback, and Infinix / Tecno (XOS / HiOS) stability & XArena coexistence fixes.

### v1.0.0-beta.29 (Open Beta) — 2026-12-21
- Added automatic chip & phone OS compatibility detection with an animated Open Beta notice, daily (24 h) GitHub online verification with remote update grace deadlines, and hardened Ed25519 signed policy & official-APK integrity checks.

### v1.0.0-beta.28 — 2026-12-21
- Fixed mid-match permanent Frame Generation shutoff (`#157`) with escalating auto-recovery and high-Hz recovery probing after thermal 60 Hz dips, fixed swapchain acquire-timeout stutter on fallback-timing devices (`#152`), and expanded in-app phone gaming overlay guidance.

### v1.0.0-beta.27 — 2026-12-21
- Battery drain & thermal efficiency improvements (zero screen-off/background polling, faster static-frame GPU sleep, proactive warm-temperature `AUTO` Flow Scale capping), heavy AAA Vulkan pacing fixes, and interactive motion-graphic Cooler & Overlay Performance Guide.

### v1.0.0-beta.25 — 2026-12-21
- Improved high-refresh & Mali GPU frame-delivery efficiency, faster automatic fallback to lightweight mode, smarter overload bypass handling, and POCO/Xiaomi/Redmi Game Turbo OFF guidance.

### v1.0.0-beta.24 — 2026-12-20
- Fixed an overload loop on high-refresh 90–165 Hz devices (including POCO X7 Pro / Dimensity 8400) that could cut native FPS below baseline, added automatic native-FPS passthrough when a game already runs near max refresh rate, and improved high-resolution Mali stability.

### v1.0.0-beta.23 — 2026-12-20
- Faster automatic mode selection for mid-range Mali & Adreno GPUs, smoother mid-range defaults & overload handling, fixed recurring screen-capture prompts after crashes, and improved background engine upgrades.

### v1.0.0-beta.22 — 2026-12-20
- Major high-refresh **`3×` Frame Generation** reliability upgrade for 120 / 144 / 165 Hz displays, critical stability crash fixes on modern Android & flagship devices, flagship GPU auto-detection fix, **OnePlus / OxygenOS 17** 60 Hz lock & overlay opacity fixes, smoother **Metrics HUD dragging**, and improved slow-pan & thermal stability.

### v1.0.0-beta.21 — 2026-12-20
- Expanded support down to **Android 10+** with a dedicated Android 10 activation path (Shizuku, one-line PC USB ADB, or optional Root).
- Added **20% Economy Flow Scale**, automatic hardware tier detection, **Lightweight Performance Mode** for ultra-low-end devices, and smoother frame pacing across supported chipsets.

### v1.0.0-beta.20 — 2026-12-20
- Fixed restricted overlay permission prompts on **OnePlus 15 / OxygenOS 17** and newer Android installs, and streamlined the Setup flow so actions stay visible without scrolling.

### v1.0.0-beta.19 — 2026-12-20
- Added one-tap restricted-overlay unlock helper, multi-source in-app update alerts, improved refresh-rate alignment, screen-recorder coexistence, and broader Mali / Dimensity / Adreno compatibility.

### v1.0.0-beta.18 — 2026-12-20
- Major frame-pacing smoothness update, automatic Flow Scale tuning, dynamic per-device refresh-rate detection (60–240 Hz), and `25%` Flow Scale support.

### v1.0.0-beta.17 — 2026-12-20
- Fixed Edge Beacon visibility and vertical dragging, and simplified the Control Dock layout.

### v1.0.0-beta.16 — 2026-12-20
- Major cross-device stability update fixing flicker, black frames, resize glitches, overlay dimming, landscape HUD placement, Wireless Debugging reliability, and game auto-detection.

### v1.0.0-beta.15 — 2026-12-19
- Faster engine startup on slower devices and refreshed Edge Beacon accent styling.

### v1.0.0-beta.14 — 2026-12-19
- Improved in-place upgrade handling, stale pairing recovery, optional Battery setup guidance, and zero-frame capture recovery.

### v1.0.0-beta.13 — 2026-12-19
- Added built-in compatibility backend broadening support for older Adreno and Mali GPUs.

### v1.0.0-beta.12 — 2026-12-19
- Improved 90 Hz drop recovery, screen-capture consent fallback on OriginOS, color accuracy, and added the **All foreground apps** toggle.

### v1.0.0-beta.11 — 2026-12-19
- Fixed Android 16 overlay sizing, improved high-refresh lock reliability across major OEM ROMs, and strengthened Wireless Debugging error reporting.

### v1.0.0-beta.10 — 2026-12-19
- Improved refresh-rate lock stability across Honor, Samsung, and Xiaomi devices, added screen-recording coexistence, and promoted manual connect-port controls.

### v1.0.0-beta.9 — 2026-12-19
- Improved heavy-load protection on mid-range GPUs, smoother refresh detection, and expanded Copy Device Report diagnostics.

### v1.0.0-beta.8 — 2026-12-19
- Reduced flicker and out-of-order frames across Mali and Adreno devices, improved Samsung high-refresh lock behavior, and improved game launching reliability.

### v1.0.0-beta.7 — 2026-12-19
- Fixed high-FPS passthrough pacing, added manual connect-port fallback, and improved landscape capture initialization.

### v1.0.0-beta.6 — 2026-12-19
- Removed Accessibility Service requirement completely (now 3 standard permissions only), moved to permanent release signing, and improved auto-pause stability.

### v1.0.0-beta.5 — 2026-12-19
- Fixed landscape display distortion on Dimensity GPUs, improved Samsung 120 Hz handling, and strengthened black-screen protection.

### v1.0.0-beta.1 – beta.4 — 2026-12-19
- Initial free open beta releases introducing Z Frame Generator, Spatial Sharpness & HDR Vibrance, Floating Command Dock, Metrics HUD, Tactical Crosshair, Deep Booster, Focus Shield, Refresh-Rate Lock, Private Game Vault, zero-root Wireless Debugging setup, and early pairing/black-screen fixes.
