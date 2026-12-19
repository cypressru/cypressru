# Cypress

I write games and low-level software for old consoles, mostly in C: Dreamcast,
N64 and Genesis homebrew, plus Linux tools when hardware won't work the way I want.

## Projects

### [DCNetBoot](https://github.com/cypressru/DCNetBoot)
<img src="https://github.com/cypressru/DCNetBoot/raw/main/docs/images/architecture.png" width="420" align="right" alt="DCNetBoot architecture">

Network boot platform for the Sega Dreamcast. A loader on the disc fetches signed
payloads over the Broadband Adapter, checks an Ed25519 signature chain and a
BLAKE2s hash, then runs them.

- **When:** August 2026
- **Stack:** C23, SH-4, KallistiOS, Python host tools
- **Highlights:** content-addressed asset store, one multiplexed TCP transport, payload memory-map checks

<br clear="right">

### [HD60 Linux Driver](https://github.com/cypressru/hd60-linux-driver)
<img src="https://github.com/cypressru/hd60-linux-driver/raw/main/docs/images/raw-vs-decoded.png" width="420" align="right" alt="Raw USB data next to the decoded frame">

Userspace Linux driver for the Elgato HD60 S capture card, which has no official
Linux support. I worked out the protocol from USB captures. It shows up as a normal
V4L2 camera and PipeWire audio source, so OBS and ffmpeg just work.

- **When:** August to September 2026
- **Stack:** C, libusb, v4l2loopback, PipeWire, GTK
- **Highlights:** stream parser with mode detection, offline test harness that runs the real decoder on recorded captures

<br clear="right">

### [Murph's Gemsplosion](https://github.com/cypressru/MurphsGemsplosion)
<img src="https://github.com/cypressru/MurphsGemsplosion/raw/main/docs/images/gameplay.gif" width="420" align="right" alt="Murph's Gemsplosion gameplay">

Falling-gem puzzle game for the Sega Genesis / Mega Drive, with 1-player and
2-player modes, chains and a mascot who gets dizzy when gems pop.

- **When:** January to August 2026
- **Stack:** C, SGDK, 68000
- **Play:** any Genesis emulator (BlastEm recommended), or a flash cart on real hardware

<br clear="right">

### [BotBoy!64](https://github.com/cypressru/BotBoy64)
<img src="https://github.com/cypressru/BotBoy64/raw/main/docs/images/gameplay-factory.jpg" width="420" align="right" alt="BotBoy!64 gameplay">

3D platformer for the Nintendo 64, made with Nevedeven for the N64brew Game Jam
2025. BotBoy loses his limbs early on, and each body part you get back changes how
he moves.

- **When:** December 2025 to February 2026
- **Stack:** C, libdragon, tiny3d, Python asset pipeline
- **Play:** ares, or a SummerCart64 / EverDrive on real hardware

<br clear="right">

### [fluid-sim-asm](https://github.com/cypressru/fluid-sim-asm)
<img src="https://github.com/cypressru/fluid-sim-asm/raw/main/docs/images/fire.png" width="420" align="right" alt="Fire simulation">

Real-time 2D smoke and fire with the solver written in x86-64 assembly, with
scalar SSE and AVX2 paths. A test suite checks it against a C reference, and the
assembly output matches it exactly.

- **When:** December 2025, rewritten December 2026
- **Stack:** NASM, C, SDL2
- **Highlights:** AVX2 gathers for advection, register-clobber checks in the tests, `make bench`

<br clear="right">

### [Mintrat VMU](https://github.com/cypressru/Mintrat-VMU)
<img src="https://github.com/cypressru/Mintrat-VMU/raw/main/docs/images/murph_fishing.gif" width="300" align="right" alt="VMU animation from Murph's Big Puddle Fishin">

Pixel editor for the Dreamcast VMU's 48x32 screen, made with Haikuno. Draw
animations and export C headers and save-file icons for KallistiOS.

- **When:** July 2024, reworked December 2026
- **Stack:** C, raylib, raygui
- **Highlights:** export layouts checked against the KallistiOS source, Dreamcast demo, tests

<br clear="right">
