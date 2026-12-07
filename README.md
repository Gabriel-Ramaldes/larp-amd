# larp-amd · RX 9070 XT / Zen 2 build

This is a fork of [iceboerg00/larp-amd](https://github.com/iceboerg00/larp-amd), the AMD line of the community `larp` compatibility layer. It is built and tested on one PC:

- Radeon RX 9070 XT (RDNA 4)
- Ryzen 7 3700X (Zen 2, 8 cores)
- 32 GB of RAM
- QHD screen

Branch `amd-451-big` = larp-amd **4.5.1** (`52b2746`) + the commits below. The larpcity v1.2.4 picks touch no shader code, so they do not rebuild the shader cache.

**This repository contains no game files, code or assets.** You need your own copy of the game. Everything here is GPL-3.0-or-later, like upstream.

## What this fork adds on top of larp-amd 4.5.1

| Commit | What | Origin |
|---|---|---|
| `8bd4535` | Allocator pools by size, incremental descriptor-table sweep, VRAM placement headroom. Fights the slowdown over long sessions. The 2 s shadow eviction from the original PR is **left out**, because 4.5.1 reverted it for issue 236. | larp-amd PR #106 by **hereweareagain12345-afk** |
| `245f9c2` | DirectStorage: each worker reads through its own file handle, so archive reads no longer queue behind one synchronous handle | larp-amd PR #134 by **SleepyYui** |
| `9807e7a` | Build fix: drops a stray release-build use of `raw` that #106 brings onto 4.5.1 | this fork |
| `fd97d56` | **amdxc64 crash on RX 9000 at the first shader build** (`amdxc64.dll+0x861b9f`, null read at 0x8). The DXIL optimiser no longer merges the non-uniform heap index of a buffer-size query with the equal uniform index of the loads' handle. | port of [larpcity/larp](https://github.com/larpcity/larp) PR #1723 by **snakeed** |
| `d393492` | A stale `.tmp-*` file left by a crashed run no longer blocks the pipeline cache: it retries with a fresh name | larpcity/larp #2161 by **amazedturnip** |
| `dab970e` | The title window's procedure is kept inside the process instead of a Win32 window property, so a full global atom table no longer hangs the game at frame 1 | larpcity/larp #2322 by **eaglescoutmaster** |
| `7e30efc` | An empty Opus drain or Flush hands out only buffered audio (no up-to-120 ms filler) | port of larpcity/larp #2036 by **AntoanBG3** |
| `d904f4b` | DirectStorage lanes keep their pending-command list memory between submissions | larpcity/larp #1984 by **suicidal** (benchmark left out) |
| `b8cbc51`…`720254e` | Lock-free drive lookup for ordinary host paths, and verbatim/UNC path fixes | larpcity/larp #1952 by **RussianSanta12**, original work by **SteamEngineAmur** |

Without `fd97d56`, plain 4.5.1 crashed on our RX 9070 XT about 2 minutes into the first start. With it, we got a 3 h 25 min session without a crash.

Offline check: all 2,680 compute shaders saved from a play session translate and validate exactly as before (`larp translate --validate --list`). Unit tests: larp-gpu 65, larp-hle DirectStorage 11, larp-shader 43, all pass.

## Recommended settings for RX 9070 XT (environment, no rebuild)

```bat
set "LARP_HEAP_FIRST_LANE=1"      rem green water / green light tiles fix (see below)
set "LARP_PIPELINE_WAIT_MS=8"     rem caps per-frame pipeline waits: removes >=0.5 s hitches
set "LARP_SUBRENDER_WORKERS=5"    rem the title's own recording-thread setup
set "LARP_DSP_GAIN=0.5"           rem keeps reverb (TVs, phone calls) without crackle
set "LARP_DS_TRIGGERS=1"          rem DualSense adaptive triggers ...
set "LARP_SDL_PATH=%~dp0no-sdl"   rem ... point SDL at an EMPTY folder so the HID path is used
set "LARP_D3D12_DRED=1"           rem crash breadcrumbs, as the 4.5.1 package does
```

## What we found (investigation notes)

### Green water and green light tiles (RX 9070 XT)

- **Symptom:** bright green rectangular tiles on water around boats, and a green glow from sunlit windows.
- **What did not fix it:**
  - the 16-bit interpolation fix (`v_interp_p2_f16` writing the op_sel high half, as in Gimzzy 2.0 / Whiplash 2.0);
  - wave32 translation.
- **Fix:** heap first-lane applied to **pixel programs only** (larp-amd 5d7f95f), switched on with `LARP_HEAP_FIRST_LANE=1`. 4.5.1 turns it on by default only on RDNA 2, so RDNA 4 needs the variable. Lead from larp-amd issue #112, confirmed in play here.

### Audio crackle

- The crackle comes from the CPU convolution reverb's output level.
- larp-amd scales it by `2/2048 × LARP_DSP_GAIN`. `LARP_DSP_GAIN=0.5` matches Gimzzy's lowered gain.
- It removes the crackle and keeps TV and phone-call audio, which `LARP_DSP_CONVOLVE=0` silences.
- What sounded like audio glitches in cutscenes turned out to be frame drops.

### DualSense adaptive triggers

- Button prompts switched to PlayStation, but the triggers had no resistance.
- **Cause:** when `SDL3.dll` loads, input goes through the SDL path, and that path forwards rumble only. The title's trigger effects are sent only on the native HID path, and only with `LARP_DS_TRIGGERS=1`.
- **Fix:** pointing `LARP_SDL_PATH` at an empty folder forces the HID path. Resistance confirmed in play.

### amdxc64 crashes (AMD shader compiler)

AMD's DXIL compiler dies at the same offset for several distinct reasons, and fork authors who test on NVIDIA never see it. We found these patterns by delta-debugging shaders offline with `larp translate --pipelines` over saved shaders:

| Pattern | What crashes the compiler | Fix |
|---|---|---|
| A | a `getDimensions` result reused in a block below the one that read it | Darner/DexNom: `size_view_handle` gives the size query its own handle |
| B | two `createHandleFromHeap` of one heap slot, annotated differently, sharing one index value | snakeed, #1723 (`fd97d56`) |
| C | BVH-skinning tree-anim shaders | larp-amd leaves them out on AMD |

### Performance: where the frame goes (CPU and GPU)

We measured on earlier VIctory-lineage bases (Belobug, RDNA) and then on larp-amd. On a Zen 2 + RX 9070 XT these ports were **CPU-bound**.

**On the older bases:**

- **GPU share.** With per-command GPU timestamps (DRED + GPU timing), the GPU took about 71 ms of a 220–260 ms frame, about 30%.
- **Serial submission.** Each submission drained the previous one, so CPU preparation and GPU work barely overlapped. About a third of the submitting thread's samples were fence waits.
- **Copy-back.** The CPU reads GPU-written memory back by comparing about 515 MB per frame of mostly 64 KiB tiles, and 89–91% of them are identical. A single lock made it effectively one thread. Splitting the compare across 3 threads gave 1.3× (13→17 GB/s), but it is memory-bandwidth bound on DDR4. Checked in play: 5 M tiles, 0 disagreements.
- **Refresh copies.** About 600 MB per frame were copied CPU-side, and about 83% changed nothing:
  - Edge pages, deliberately left stale, were recopied on every call. Fixing that cut copies from 33.7 to 27.8 ms.
  - A "GPU wrote it" stamp covered the whole declared range instead of the pages actually written (about 190 MB/frame echo).
- **Watch-lock contention.** Real, but not on the critical path: bitmaps cut watch time 15–20% with no frame gain.
- **Translator facts** (26,503 programs):
  - no program uses scratch, so no alloca reaches the driver;
  - wave64 is not split on RDNA 4;
  - dynamic constant-buffer loads emit one load plus 3 selects per dword, a vectorising candidate.

**On larp-amd (this fork's base):**

- The CPU preparation per frame fell to 5–13 ms, against about 50 ms on the old bases.
- The remaining long hitches were pipelines re-created on the title's threads. `LARP_PIPELINE_WAIT_MS=8` and 4.5.1's keep-drawn pipeline cache handle them.

### Play results on the test PC

The routes are free play, so the scenes differ between runs. Numbers count only gameplay windows (more than 1,000 draws per frame).

| Run | Build | Mean fps | p10 fps | CPU prep | Windows with a frame > 0.5 s | Worst frame |
|---|---|---|---|---|---|---|
| 1 | larp-amd 05e4140 | 25.2 | 17.4 | ~11.5 ms | 14% | 9.4 s |
| 3 | amd-4.1 + recording threads | 28.4 | 22.2 | 9.0 ms | 3.0% | 4.5 s |
| 5 | amd-big-test (QHD) | 26.6 | 20.6 | 6.2 ms | 1.0% | 3.6 s |
| **6** | **this branch (4.5.1 + 4 commits, QHD)** | **26.8** | 19.0 | **5.7 ms** | **0.1%** | **0.63 s** |

Run 6 lasted 3 h 25 min, about 99 minutes of it gameplay. There was no crash, no device loss, no green water, and the triggers worked. The fps dip late in that run was in heavier scenes (about 6,900 draws), not a slowdown over time.

The older VIctory-lineage bases ran the same kind of route at about 10–12 fps, with a p95 frame of 211 ms.

## Thanks

This build stands entirely on other people's work. Thank you to:

- **Marvisak** and the [VIctory](https://github.com/Marvisak/VIctory) contributors, for the original compatibility layer.
- **CNF** and the [larpcity/larp](https://github.com/larpcity/larp) community (formerly gamingwithhomie/larp), with **gamingwithhomie**, for `larp` and its community line.
- **iceboerg00** and the larp-amd contributors, for the AMD line this fork is built on.
- **tyr0nsur** and the [Darner](https://github.com/tyr0nsur/Darner) contributors, including **DexNom** (`size_view_handle` fix), for DualSense HID, prompts and the first amdxc64 fixes.
- **snakeed**, for the RX 9000 amdxc64 fix (#1723).
- **amazedturnip**, **eaglescoutmaster**, **AntoanBG3**, **suicidal**, **RussianSanta12** and **SteamEngineAmur**, for the larpcity v1.2.4 fixes picked here.
- **hereweareagain12345-afk** (#106) and **SleepyYui** (#134), for the performance PRs merged here.
- **Gimzzy**, for the audio gain and 16-bit interpolation research, and the **Whiplash** researchers.
- **Belobug** and **Slaktarn700**, for the forks where much of the CPU/GPU investigation above was done.
- The larp-amd issue #112 tester, who found the pixel-only first-lane fix for green water.
- **ivall** and the [XCL](https://github.com/ivall/xcl) contributors, as a behavioural reference.
- Every author in this branch's history: larp-amd-fix, gamingwithhomie, vanya890, owsware, yyc160, Kassadd, SteamEngineAmur, smacket-dev, IndianStalker, Kal0s-design, Logard0, PrincessStellar, Sanjeev Kumar, Sans0001010, ABDULKADİR ATEŞ, Arno, Bruno Magalhães, Christopher Helmbold, H-Bole, Matthias (SleepyYui), Molier, Reece, Robbie Groenewoudt, SophieTheDoe, Ssionn, Yve, ZerefDragnee1l, ambrosia-works, c4k3ss, compl3xity1337, feng, gabrielcorreabsb, gunvalk, morphberry, nathan, smacket, viceframe.

This fork's investigation, ports and testing were done by Gabriel Ramaldes with Claude Code (Anthropic).

---

*Below is the upstream larp-amd README, unchanged.*

---

# larp (Community Enhanced Fork)

A modified version of [VIctory](https://github.com/Marvisak/VIctory), a
compatibility layer that runs an Xbox Series title natively on Windows from
files the user supplies.

**This repository contains no game files, code or assets.** You need your own
copy of the game. It is not affiliated with or endorsed by the game's
developer or publisher.

---

## Documentation Hub

| Guide | What It Covers |
|---|---|
| **[Setup, Quick Start & Save Migration](docs/setup-and-quickstart.md)** | Required `Larp\` folder structure, `nv-profile`, VRAM presets (`series-s` vs `series-x`), laptop iGPU fix, save transfers, AmericasLauncher |
| **[Troubleshooting, Exit Codes & Crash Offsets](docs/troubleshooting-and-crashes.md)** | Instant fixes for `-2005270523`, `-1073741819` (AMD), `-1073740791` (`WaterTarget`), `-2147483645` (`+0x3e42541`, `+0x247af2d`, etc.) |
| **[Controls, Mouse & Keyboard, DualSense & Mods](docs/controls-and-input.md)** | Raw Input mouse capture, default PC GTA keys, custom [`controls.example.ini`](docs/controls.example.ini), native DualSense USB/BT, `mods\` loader |
| **[Community FAQ (Q&A)](docs/faq.md)** | Why RAM/FPS is better (UMA), Ray Tracing & resolution defaults, 5–10 min 8 GB crash fix, Profile Inspector `victory.exe` mistake, building from source |
| **[CLI & Environment Variables Reference](docs/environment-variables.md)** | Every `larp.exe` command and `LARP_*` environment switch |

---

## Original Stock Source vs. Enhanced Fork

Both the **untouched original `larp` release (`1c2a608`)** and our **Community Enhanced Fork** are preserved in this repository:

| Version | Branch / Release | Direct Source ZIP |
|---|---|---|
| **Enhanced Fork (Recommended)** | [`main`](https://github.com/gamingwithhomie/larp/tree/main) / [**Latest Release**](https://github.com/gamingwithhomie/larp/releases/latest) | [Download Enhanced Source (.zip)](https://github.com/gamingwithhomie/larp/archive/refs/heads/main.zip) |
| **Original Stock `larp` (`1c2a608`)** | [`stock-original`](https://github.com/gamingwithhomie/larp/tree/stock-original) / [`v1c2a608-stock-original`](https://github.com/gamingwithhomie/larp/releases/tag/v1c2a608-stock-original) | [Download Stock Source (.zip)](https://github.com/gamingwithhomie/larp/archive/refs/tags/v1c2a608-stock-original.zip) |

---

## 5-Step Quick Start

> **Important:** Do **not** run `larp.exe` in an empty folder! You need the full Larp runtime folder (`configure.cmd`, `series-s.cmd`, `series-x.cmd`, `bin\dlss\`, `bin\fsr\`, `bin\shader-replace\`), then replace **`Larp\bin\larp.exe`** with the binary from [**Releases**](https://github.com/gamingwithhomie/larp/releases/latest).

1. **Extract base Larp package** and replace `Larp\bin\larp.exe` with the latest Enhanced `larp.exe`.
2. **Run `configure.cmd`** and select your unpacked game folder (containing `game_scarlett_master.exe` and `.rpf` files).
3. **NVIDIA GPUs — Set Shader Heap once** (open **Windows PowerShell as Administrator** and paste one line):
   ```powershell
   & "C:\path\to\Larp\bin\larp.exe" nv-profile --mb 2048
   ```
   *(Use `--mb 1024` for 8 GB VRAM cards; no NVIDIA Profile Inspector needed!)*
4. **Laptops / CPUs with Integrated Graphics:** Go to **Windows Settings > System > Display > Graphics**, add `Larp\bin\larp.exe`, and set it to **High Performance** (your dedicated GPU).
5. **Launch via `series-s.cmd`** (recommended for 8–12 GB VRAM) or **`series-x.cmd`** (16 GB+ VRAM). **Wait for the shader compilation counter at the top of the window to reach 100%** — keyboard, mouse, and controller input are intentionally held until compilation finishes!

---

## Fast Self-Diagnosis (Most Common Issues)

*(Full details and register/offset tables in **[docs/troubleshooting-and-crashes.md](docs/troubleshooting-and-crashes.md)**.)*

| Symptom / Error | Cause & Fix |
|---|---|
| **`exit -2005270523`** (`0x887A0005` after loading screen) | **GPU Device Removed.** On NVIDIA, run `& "C:\path\to\Larp\bin\larp.exe" nv-profile --mb 2048` (or `1024`) from **Admin PowerShell**. On 8–12 GB cards, use `series-s.cmd` and set `stream_budget = 2500` in `options.ini`. |
| **`exit -1073741819`** (`0xC0000005` on **AMD RX 9060 XT / 9070 / 9070 XT**) | **AMD `amdxc64` shader compiler crash.** Replace `Larp\bin\larp.exe` with [**v2+**](https://github.com/gamingwithhomie/larp/releases/latest) AND **delete the entire `Larp\cache` folder** before launching so broken cached DXIL is rebuilt. |
| **`exit -1073740791`** (`WaterTarget: no host copy`) | **Wrong GPU or out of VRAM.** Force `Larp\bin\larp.exe` to **High Performance** in Windows Graphics Settings (fixes laptops/iGPUs), launch `series-s.cmd`, and set `stream_budget = 2000` in `options.ini`. |
| **`exit -2147483645`** (`+0x3e42541` in `crashes.log` after title screen) | **Missing texture DB file.** Verify `<game_dir>\data\ttdb\graphics\ttdb_graphics.ttpf` (`34,411,776` bytes) exists — some repacks omit the `graphics\` subfolder. |
| **`exit -2147483645`** (`+0x247af2d` at `System Init`, Frame 0) | **Custom output resolution assert.** **Fixed in [v4+](https://github.com/gamingwithhomie/larp/releases/latest)** (`2560x1440`, `1920x1080`, `1664x936`, `1280x720` now launch cleanly via legacy UI layout + 2 MiB-aligned UI pool sizing). On older builds, delete `resolution = ...` from `settings.ini`. |
| **`Error: no replacement shaders: none of these folders exists`** | You ran `larp.exe` outside the full Larp package. Place `larp.exe` inside **`Larp\bin\`** next to `shader-replace\`, `dlss\`, and `fsr\`, and launch via `series-s.cmd` / `series-x.cmd`. |
| **Keyboard / Mouse / Controller doesn't respond at startup** | Wait for the pipeline compilation bar at the top of the screen to finish! For DualSense/controllers, also **close Steam and DS4Windows** so they don't hijack the controller. |
| **Where is `controls.ini`? / How to transfer Darner saves?** | `controls.ini` is optional — copy [`docs/controls.example.ini`](docs/controls.example.ini) to `Larp\controls.ini` to customize keys. For saves, copy **both** `saves\` and `storage\` into `Larp\data\7952987A\` ([guide](docs/setup-and-quickstart.md#4-migrating-game-saves-darner--victory--foxhound--larp)). |
| **Missing voice audio on phone calls** | **Fixed in [v5+](https://github.com/gamingwithhomie/larp/releases/latest)** — ported `DECODE_CONVERT_OPUS` + `CONVERT_PCM` sample-rate conversion (`xapu.dll`) and XMA2 overlap carry/resume (`acphal.dll`). Update `Larp\bin\larp.exe` to the latest release. |

---

## Reporting Bugs (`larp zip-logs`)

If you hit an issue not covered above, generate a sanitized log archive (your **Windows username is automatically stripped**):

```powershell
& "C:\path\to\Larp\bin\larp.exe" zip-logs
```

Attach the generated `Larp\logs\larp-logs-*.zip` along with your GPU, driver version, CPU, RAM, and launcher (`series-s` / `series-x`) in **[GitHub Issues](https://github.com/gamingwithhomie/larp/issues)**.

---

## What's Added in This Fork

Features ported from **Darner** (`GPL-3.0-or-later`) and community patches into `larp.exe`:

- **Phone Call & Voice Audio Fix (`xapu.dll` + `acphal.dll` + XMA2)** — full `DECODE_CONVERT_OPUS` and `CONVERT_PCM` sample-rate/pitch conversion, unaligned output safety, `ApuHeapGetState`, and XMA2 overlap-buffer carry/resume so in-game phone calls play cleanly.
- **Custom Output Resolution Fix (`1440p` / `1080p` / `936p` / `720p`)** — prevents the `System Init` Frame 0 (`+0x247AF2D`) assert when setting custom output resolutions in `settings.ini` or `F10`.

- **7-Language UI Localisation (`--lang` / `LARP_LANGUAGE` / `F10` Language Menu)** — English, Deutsch, Français, Polski, Türkçe, 简体中文, and 繁體中文 with automatic OS language detection and Unicode/CJK overlay rendering (PR #13).
- **Standalone CPU DSP Reverb (`chad.dll`)** — real partitioned frequency-domain FFT convolution for room/tunnel/environment acoustic reverb instead of dry silence (PR #1).
- **Opt-in Stutter-Free Pipeline Wait Budget (`LARP_PIPELINE_WAIT_MS=8`)** — caps per-frame graphics pipeline compilation wait so new shaders while driving don't hitch the render thread (PR #3).
- **Full Mouse & Keyboard Support (`LARP_CONTROLS=auto|mnk|pad`)** — Raw Input (`WM_INPUT`) mouse look, LMB/RMB triggers, MMB/XButton1/XButton2, scroll-wheel cycling, sensitivity/invert options, and custom `controls.ini`.
- **Native DualSense / DualSense Edge / DualShock 4 HID** (USB & Bluetooth) with rumble, lightbar (`LARP_DS_LIGHTBAR=RRGGBB|off`), **adaptive triggers** (`LARP_DS_TRIGGERS=1`), and trigger rumble (`LARP_DS_TRIGGER_RUMBLE=1`).
- **PlayStation & PC Keyboard Button Prompts** (`LARP_PROMPTS=auto|playstation|keys|xbox`).
- **Auto NVIDIA Shader Heap Fix (`larp nv-profile`)** — sets `0x001ABC0F` (`1024` or `2048` MiB) via NVAPI without NVIDIA Profile Inspector.
- **AMD `amdxc64` Crash Fixes** — includes both the DXIL `size_view_handle` non-uniform buffer query fix and automatic skip of `cad3ecfdcdcf2a7d` on AMD GPUs (`LARP_LEAVE_OUT` also supported).
- **MFGUnlocker Support (`LARP_MFG_UNLOCKER=1`)** — unlocks DLSS Frame Gen / Multi-Frame Gen on RTX 30-series GPUs.
- **Built-in `mods\` DLL/ASI Loader + Z-ROX Controller Hold (`LARP_TRAINER=1`)**.
- **Display Mode, Refresh Rate & Dark Title Bar** (`LARP_DISPLAY_MODE=borderless|fullscreen|windowed`, `LARP_DISPLAY_REFRESH=<Hz>`, `LARP_DARK_TITLE=auto|1|0`).
- **Live Exposure / Brightness Slider (`LARP_EXPOSURE` + `F10` Menu)** (`-2.0` to `+2.0` EV live).
- **Native HDR10 Output (`LARP_HDR=1`)** (`DXGI_COLOR_SPACE_RGB_FULL_G2084_NONE_P2020`).
- **Startup Hardware & Driver Advisor** + **One-Click Log Packager (`larp zip-logs`)** + **DirectStorage & Preload Thread Tuning** (`LARP_DSTORAGE_WORKERS`, `LARP_DSTORAGE_STAGING_MB`, `LARP_PRELOAD_THREADS`).

---

## Building from Source

Requirements: Windows 10/11 x64, Rust (`1.98+` or latest `stable`), Visual Studio 2022 C++ Build Tools, and Windows 10/11 SDK (`dxc.exe`).

```powershell
$env:RUSTUP_TOOLCHAIN = 'stable'
cargo build --release -p larp
# Then copy target\release\larp.exe into your Larp\bin\ folder!
```

---

## Credits & License

- **[VIctory](https://github.com/Marvisak/VIctory)** by Marvisak and contributors (`GPL-3.0-or-later`).
- **[Darner](https://github.com/tyr0nsur/Darner)** and contributors (`GPL-3.0-or-later`) for DualSense HID, button prompts, `nv-profile`, HDR10, exposure, AMD `amdxc64` fixes, and Z-ROX controller hold.
- **[XCL](https://github.com/ivall/xcl)** by ivall and contributors (`GPL-2.0-only`) as behavioral reference.

Licensed under **GPL-3.0-or-later**. See [LICENSE](LICENSE).
