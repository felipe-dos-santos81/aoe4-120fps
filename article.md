# How DeepSeek V4.1 Flash 1412 Helped Me Run Age of Empires IV at 120 FPS on a Mac

*From 37 FPS to the display limit by removing a CPU bottleneck, not a graphics one.*

## TL;DR

- **The problem:** *Age of Empires IV: Anniversary Edition* has no native Mac version. On an M3 Max MacBook Pro, the game ran through Wine, D3DMetal, and Rosetta at 36-38 FPS, while the GPU needed only about 8 ms per frame. Arxan/Aegis code protection raised thousands of deliberate illegal-instruction exceptions (traps) per second, and Rosetta handled each one slowly. The game also required the Windows Steam client.
- **The fix:** With DeepSeek V4.1 Flash 1412 as my analysis and coding partner, I rebuilt the protected code in plaintext, disabled the Aegis runtime, and removed the Steam launch dependency.
- **The result:** The tested one-versus-one skirmish ran at 120 FPS, the display limit. Match loading fell from 95-163 seconds to 15 seconds. The large Agincourt battle ran at 85-95 FPS and was limited by laptop power, not the old CPU bottleneck.
- **The scope:** One locally owned copy, one M3 Max Mac, offline play, at 1352x845 on High quality. This is a local experiment, not a supported Mac port.

## Tools used

| Area | Tools |
|---|---|
| Analysis and coding | DeepSeek V4.1 Flash 1412 |
| Mac and runtime | 14-inch MacBook Pro with M3 Max, 36 GB RAM, macOS 27.3; Wine 11.0; Apple D3DMetal 4.0 beta 4; Rosetta |
| Performance measurement | `metalperftrace`; Instruments (`xctrace`); small C programs that read GPU clock, power, fan speed, and temperature |
| Binary analysis | Ghidra; Python with Capstone; runtime dumps (`run7` and `d_run3`); Wine and game logs |
| Playability | `edge.exe`, a small Windows helper for edge scrolling |

Test settings: 1352x845 window, no Retina scaling, High quality, 100% scale, and V-sync on unless noted. Game version: 17.1.12465.0.

## Problem statement

Two separate problems blocked the game from reaching 120 FPS.

The first was performance. A settled skirmish ran at 35-38 FPS, or about 27 ms per frame. The GPU finished its work in about 8 ms. The main thread was blocked 53% of the time, mostly waiting for Rosetta's single exception thread to handle deliberate illegal-instruction traps. In a recording that slowed the game, the main thread raised about 8,500 traps per second, and a second protection thread raised about 6,800. Each trap cost 22-29 microseconds through Wine and Rosetta.

| Measurement on the unmodified game | Result |
|---|---|
| Skirmish frame rate | 35-38 FPS |
| GPU time per frame | about 8 ms |
| Main thread blocked | 53% |
| Traps per second | about 8,500 main, 6,800 protection thread (while recording) |
| Cost per trap under Wine and Rosetta | 22-29 microseconds |
| Encrypted code pages in the file | 9,973 of 22,571 (44%) |

This was not an AVX2 problem: only about 1 in 4,000 readable instructions used it. The GPU had headroom. Metal versions, V-sync, and Rosetta settings gave no meaningful gain, and Wine added only 1-3 microseconds per trap. The scrambled code, self-modifying pages, and encrypted function bodies pointed to Arxan/Aegis protection.

The second problem was access. The wrapper launched the game through the Windows Steam client, which the game required. Edge scrolling also needed a fix because the pointer could leave the game window.

## Concise fix steps

DeepSeek V4.1 Flash 1412 was the analysis and coding partner throughout. It helped read disassembly and memory dumps, write and debug Python and C tools, test hypotheses against runtime logs, and trace the final startup crash. I supplied the owned game copy, the measurements, and the final go/no-go checks. Every change had to pass a real launch test.

1. **Measure first and rule out false causes.** Confirm the frame time, GPU time, trap counts, page-fault rate, and Rosetta memory use. Check AVX2 use and graphics settings. This kept the work focused on the main thread and the protection code.

2. **Remove Steam from the launch path.** I removed the Windows Steam client dependency for my own offline copy, keeping my existing profile, saves, and the public branch build ID (`27519645`).

3. **Map the two Aegis layers.** The first layer held 175,772 trap sites in `.text`, each with an invalid instruction in place of real code. A vectored exception handler decoded the original instruction from metadata and single-stepped it. The second layer held 175 encrypted function bodies. A dispatcher decrypted each body into a buffer on every call, ran it, and trapped on exit. The runtime also started a worker/watchdog thread and ran liveness checks.

   *DeepSeek's help:* it helped turn the dumps, disassembly, and logs into this working model of the protection.

4. **Rebuild `.text` offline.** Use the `run7` metadata and the `d_run3` runtime dump. Decode all 175,772 trap records into valid x86-64 instructions and write them over the trap sites. Decrypt all 175 function bodies in place. Validation found zero bad record sites. Eighteen leftover `.pdata` entries turned out to be data and RVA tables, not functions. The result is ordinary code that needs no trap handler.

   *DeepSeek's help:* it helped write and iterate the reconstruction and validation scripts.

5. **Disable the Aegis runtime.** Patch the seven static initializer entry points to a single `ret` (`0xC3`). The Aegis exception handler is never registered, the watchdog thread never starts, and the runtime never modifies code.

   The first build still crashed with `RIP = 0` and `RSP = 0`. The cause was a protected CRT helper at `0x409bf9f`. It called `0x3f5f384`, which checked whether the watchdog thread handle at `0x7cd1188` was alive with `WaitForSingleObject(handle, 0)`. With the watchdog gone, the check failed and a fail-fast stub zeroed the stack pointer and jumped through zero. The fix was one three-byte patch at `0x3f5f384`:

   ```asm
   xor eax, eax    ; 33 C0
   ret             ; C3
   ```

   One unrelated hash-based syscall guard stayed in place because the game's own syscall wrappers use it.

   *DeepSeek's help:* it helped trace this crash from the fail-fast stub back to the watchdog liveness check and confirm the minimal patch.

6. **Restore edge scrolling and verify the whole path.** Run `edge.exe` beside the game. About 60 times per second, when the game is in front, no mouse button is held, and the pointer is within 32 points outside the window, it posts the nearest edge pixel to the game. It never moves the real pointer or changes game files. Verify the launch, the main menu, and *The Battle of Tinchebray* in normal gameplay. `warnings.log` must show no trap or anti-tamper crash.

### Result

| Measurement | Unmodified | After the fix |
|---|---|---|
| Small skirmish | 36-38 FPS | 120 FPS (display limit) |
| Loading that match | 95-163 seconds | 15 seconds |
| Page faults per second | about 43,000 | about 300 |
| Memory held by Rosetta | 1.8 GB after 7 minutes | about 0.04 GB, no growth |

The comparison is not perfectly controlled: the Steam-free build and the rebuilt executable arrived close together. Even so, the result matches the earlier diagnosis. Removing the exception-driven decoder from the hot path removed the wait.

The large Agincourt battle showed a different limit. It ran at 85-95 FPS, with both main threads under 45% busy. The GPU was busy 99% of the time but held between about 930 and 1,140 MHz, while total laptop power stayed around 55-72 W with both fans at full speed. The next limit was the laptop's sustained power budget, not the old trap overhead.

## Captures

Three short clips show the game running with the live Metal Performance HUD visible. The HUD is part of the capture, not added in post-production.

- [Town centre pan](assets/captures/aoe4-gameplay-fps-pan-01.mp4) - 11 seconds, 1352x844, 60 fps.
- [Wider sweep](assets/captures/aoe4-gameplay-fps-pan-02.mp4) - 11 seconds.
- [Villager on the move](assets/captures/aoe4-gameplay-fps-worker-03.mp4) - 11 seconds.

The clips were recorded at 1352x845 on a 60 Hz Screen Sharing Virtual Display, so the HUD reads about 60 FPS. The 120 FPS test ran on the built-in 120 Hz display. The clips are silent.

The Graphics tab scrolls, so three screenshots cover the full page:

- [Display and image preset](assets/captures/aoe4-graphics-settings-01-display.png)
- [Quality detail](assets/captures/aoe4-graphics-settings-02-quality.png)
- [Frame pacing](assets/captures/aoe4-graphics-settings-03-performance.png)

The graphics screen reports "NVIDIA GeForce RTX 4090" because the compatibility wrapper supplies a spoofed device ID; the HUD shows the real M3 Max. The listed 1920x1080 resolution comes from the saved settings, while the launcher opens a 1352x845 window.

## Conclusion

Age of Empires IV did not need a faster GPU on this Mac. It needed the protection layer out of the hot path and the Steam dependency out of the launch path. DeepSeek V4.1 Flash 1412 helped turn the measurements into scripts, patches, and a repeatable test loop, from the two Aegis tiers to the three-byte watchdog fix.

The tested skirmish rose from about 37 FPS to 120 FPS, and loading fell from 95-163 seconds to 15 seconds. That 120 FPS applies to the small match at 1352x845 on High; the large battle ran at 85-95 FPS under a power limit. This was an offline experiment on one locally owned copy, and long sessions, deep campaign saves, and multiplayer remain untested. Even with those limits, it shows how much an AI partner can add when every idea is tied to real measurements, real binaries, and repeated tests.
