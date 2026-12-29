# How DeepSeek V4.1 Flash 1412 helped me run Age of Empires IV at 120 FPS on a Mac

*The game ran at 37 FPS, but the graphics chip was not the problem. The code protection was.*

By Felipe dos Santos, 29 December 2026

## Summary

### Problem

On my M3 Max, the game ran at about 37 FPS. The GPU needed only 8 ms of each 27 ms frame. The game's code protection raised thousands of deliberate CPU exceptions per second, and Rosetta handled each one slowly.

### Fix

With DeepSeek as my analysis and coding partner, I rebuilt the protected code as ordinary code and turned off the protection. I also removed the need for the Windows Steam client.

### Result

A small skirmish now reaches 120 FPS, the limit of the screen. It loads in 15 seconds instead of 95–163. The large Agincourt battle runs at 85–95 FPS, limited by laptop power.

**Scope:** one copy that I own, one Mac, offline play, 1352×845 at High quality. This is an experiment, not a supported Mac port.

## Why it was slow

*Age of Empires IV: Anniversary Edition* has no Mac version. I ran the Windows game through Wine, D3DMetal (Apple's layer that turns Direct3D calls into Metal), and Rosetta (Apple's translator for Intel code). In a skirmish it held 35–38 FPS, or about 27 ms per frame. The GPU finished its share in about 8 ms.

The rest was a CPU problem. The main thread was blocked 53% of the time, mostly waiting for Rosetta to handle exceptions called **traps**.

The traps are deliberate. The game's protection, Arxan/Aegis, replaces real instructions with invalid ones. Each invalid instruction raises a trap, and a handler then works out which instruction should have run. On my Mac, every trap had to pass through Wine and Rosetta's single exception thread.

**The unmodified game**

| Measurement | Value |
|---|---|
| Main thread blocked | 53% of the time |
| Traps on the main thread | about 8,500 per second |
| Traps on a protection thread | about 6,800 per second |
| Cost of each trap | 22–29 microseconds |
| Encrypted code pages in the file | 9,973 of 22,571 (44%) |

The trap counts come from a recording that slowed the game.

### What I ruled out

- **GPU:** It finished in about 8 ms of a 27 ms frame.
- **AVX2:** Only about 1 in 4,000 readable instructions used it.
- **Settings:** Metal versions, V-sync, and Rosetta options gave no meaningful gain.
- **Wine:** It added only 1–3 microseconds to each trap.

### Two smaller problems

The game required the Windows Steam client. The pointer could also leave the game window, which broke scrolling at the edge of the map view.

## How I fixed it

Every change had to pass a real launch of the game before I kept it.

### 1. Measure first

I recorded frame time, GPU time, trap counts, page faults, and Rosetta's memory use. I also checked AVX2 use and the graphics settings. The numbers pointed to the main thread and the protection code, so the work stayed there.

### 2. Remove the Steam dependency

I removed the Windows Steam client dependency for my own offline copy. I kept my existing profile, my saves, and the public branch build ID (`27519645`).

### 3. Map the protection

Aegis had two layers. The first covered 175,772 places in `.text`, the section that holds the program's code. Each had an invalid instruction where a real one belonged. An exception handler decoded the original instruction from a metadata record and ran it as a single step.

The second layer encrypted 175 whole functions. On every call, a dispatcher decrypted the function into a buffer, ran it, and raised another trap on exit. A watchdog thread ran beside the game, and other checks confirmed that it was alive.

### 4. Rebuild the code offline

I worked from data captured while the game ran: the `run7` metadata and the `d_run3` memory dump. Scripts decoded all 175,772 trap records into valid x86-64 instructions and wrote them over the invalid ones. They also decrypted all 175 functions in place.

Validation found no bad records. Eighteen entries left in `.pdata`, the function table, were data and address tables, not functions. The result is ordinary code that needs no trap handler.

### 5. Turn off the protection runtime

I patched seven startup functions to return at once (`ret`, `0xC3`). The Aegis exception handler is never registered, the watchdog never starts, and nothing modifies the code while the game runs.

The first build crashed at startup with `RIP = 0` and `RSP = 0`. A protected C runtime helper at `0x409bf9f` called a check at `0x3f5f384`. That check used `WaitForSingleObject(handle, 0)` to see if the watchdog thread was alive, with the handle stored at `0x7cd1188`. The watchdog was gone, so the check failed. The helper then cleared the stack pointer and jumped to address zero, on purpose.

A three-byte patch at `0x3f5f384` makes the check pass:

```asm
xor eax, eax    ; 33 C0
ret             ; C3
```

I left one unrelated guard in place. It uses hashes to protect system calls, and the game's own system-call wrappers depend on it.

### 6. Fix edge scrolling and test the game

A small helper, `edge.exe`, runs beside the game and checks the pointer about 60 times per second. It acts when the game is in front, no mouse button is held, and the pointer is up to 32 points outside the window. It then sends the game the nearest pixel on the edge. It never moves the real pointer or changes game files.

For the final test, I launched the game, reached the main menu, and loaded *The Battle of Tinchebray* into normal play. `warnings.log` showed no trap or anti-tamper crash.

## Who did what

### DeepSeek's part

- Helped turn dumps, disassembly, and logs into a working model of the two layers
- Helped write and debug the Python and C tools, including the rebuild and validation scripts
- Helped test ideas against the runtime logs
- Helped trace the startup crash to the watchdog check and confirm the three-byte patch

### My part

- Supplied the copy of the game, which I own
- Supplied the measurements
- Made the final decision on each change

## Results

**Small skirmish, M3 Max, 1352×845, High quality**

| Measurement | Before | After |
|---|---|---|
| Frame rate | 36–38 FPS | 120 FPS (screen limit) |
| Time to load the match | 95–163 seconds | 15 seconds |
| Page faults per second | about 43,000 | about 300 |
| Memory held by Rosetta | 1.8 GB after 7 minutes | about 0.04 GB, no growth |

This is not a perfectly controlled comparison, because the Steam-free build and the rebuilt program arrived close together. Even so, the result fits the diagnosis: when the traps went away, so did the wait.

### The next limit is power

The large Agincourt battle ran at 85–95 FPS. Both main threads were under 45% busy, so the old CPU bottleneck was gone. The GPU was busy 99% of the time, but its clock stayed between about 930 and 1,140 MHz. The laptop drew about 55–72 W with both fans at full speed. The limit is now the power that the laptop can sustain.

## Captures

**These clips show about 60 FPS, not 120.** I recorded them over Screen Sharing, which uses a 60 Hz virtual display. I measured 120 FPS in earlier tests on the Mac's built-in 120 Hz screen. The performance overlay is Apple's live Metal HUD, not an effect added later. The clips have no sound.

- [Town center pan](assets/captures/aoe4-gameplay-fps-pan-01.mp4): Skirmish start: the camera pans across the town center while the live Metal HUD shows about 60 FPS.
- [Wider sweep](assets/captures/aoe4-gameplay-fps-pan-02.mp4): A wider camera sweep over the town center, fields, rock and water, with the live Metal HUD in view.
- [Villager on the move](assets/captures/aoe4-gameplay-fps-worker-03.mp4): A villager is selected and ordered across the base while the live Metal HUD stays at about 60 FPS.

### Graphics settings

- [Display & image preset](assets/captures/aoe4-graphics-settings-01-display.png): Windowed, 1920×1080, 100% gameplay scale, Image Quality High, HDR Off.
- [Quality detail](assets/captures/aoe4-graphics-settings-02-quality.png): Animation, Shadow, Ambient Occlusion, Texture Detail, Geometry Detail, Anti-Aliasing and Physics are all set to High.
- [Frame pacing](assets/captures/aoe4-graphics-settings-03-performance.png): Detail settings High, Vertical Sync On, Framerate Limit Unlimited, Movie Quality 4K HDR.

The game lists an NVIDIA GeForce RTX 4090 because the compatibility wrapper reports a false device ID. The real GPU is the M3 Max, as the HUD shows. The 1920×1080 resolution comes from saved settings; the window was 1352×845.

## Conclusion

Age of Empires IV did not need a faster GPU on this Mac. It needed to stop raising traps.

DeepSeek V4.1 Flash 1412 helped turn measurements into scripts, patches, and a test loop that I could repeat. That worked because I could check each idea against a measurement, a real binary, or another launch.

The 120 FPS figure applies only to a small match at 1352×845 on High. I have not tested long sessions, late campaign saves, or multiplayer.

## Test setup

- **Mac:** 14-inch MacBook Pro, M3 Max, 36 GB of memory, macOS 27.3
- **Game:** Version 17.1.12465.0, in a 1352×845 window without Retina scaling. High quality, 100% scale, and V-sync on unless noted.
- **Compatibility:** Wine 11.0, Apple D3DMetal 4.0 beta 4, Rosetta
- **Performance:** `metalperftrace`, Instruments (`xctrace`), and small C programs that read GPU clock, power, fan speed, and temperature
- **Binary analysis:** Ghidra, Python with Capstone, runtime dumps, and the Wine and game logs
- **AI partner:** DeepSeek V4.1 Flash 1412
