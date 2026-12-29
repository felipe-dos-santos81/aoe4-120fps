# AoE4 capture set

Captured on 29 December 2026 from `~/Games/Strategy/AoE4AE.app`.

*Age of Empires IV: Anniversary Edition* version 17.1.12465.0.

## Files

### Videos

| File | Length | What it shows |
|---|---:|---|
| `aoe4-gameplay-fps-pan-01.mp4` | 11 s | Skirmish start; camera pans across the town centre while the Metal Performance HUD shows about 60 FPS. |
| `aoe4-gameplay-fps-pan-02.mp4` | 11 s | Wider camera sweep across the town centre, fields, rock and water; HUD visible throughout. |
| `aoe4-gameplay-fps-worker-03.mp4` | 11 s | A villager is selected and ordered to walk across the base; HUD visible throughout. |

All three videos are H.264 MP4, 1352x844, 60 fps, silent, and cropped to the game window. The FPS overlay is the live Metal Performance HUD captured with the game; no FPS graphics were added in post-production. The HUD reads about **59-60 FPS** in these clips.

### Graphics settings screenshots

The Graphics tab scrolls, so three clean PNGs cover the full page. The Metal HUD is hidden in all three.

| File | Settings shown |
|---|---|
| `aoe4-graphics-settings-01-display.png` | Display: Windowed, resolution 1920x1080, gameplay resolution scale 100%, lock mouse Off; Image Quality High, HDR Off. |
| `aoe4-graphics-settings-02-quality.png` | Performance & Quality: Animation, Shadow, Ambient Occlusion, Texture Detail, Geometry Detail, Anti-Aliasing and Physics all set to High. |
| `aoe4-graphics-settings-03-performance.png` | Detail settings to High; Vertical Sync On; Framerate Limit Unlimited; Movie Quality 4K HDR. |

Screenshots are 1352x845 PNGs at the game's native window resolution.

## Capture conditions

- **Mac:** 14-inch MacBook Pro with Apple M3 Max, 36 GB RAM, macOS 27.3.
- **Runtime:** Wine 11.0, Apple D3DMetal 4.0 beta 4 (Game Porting Toolkit 4.0b4), Rosetta.
- **Game mode:** Skirmish, Solo Battle vs A.I., 1v1 Standard, Ancient Spires; Chinese (player) vs Mongol A.I. (Intermediate).
- **Graphics:** 1352x845 window, High quality, 100% scale, VSync On, Framerate Limit Unlimited.
- **FPS overlay:** Metal Performance HUD (`MTL_HUD_ENABLED=1`). It reports the displayed frame rate and frame interval.

## Why the clips show 60 FPS, not 120 FPS

This capture session ran on a **Screen Sharing Virtual Display at 1920x1080, 60 Hz**. With VSync On, the game and the Metal HUD cap at 60 FPS on that display, so the clips show about 59-60 FPS. The 120 FPS result in the article came from earlier tests on the Mac's built-in 120 Hz display. The built-in display was not available as an extended display in this remote session.

To record 120 FPS clips, run the same capture on the built-in ProMotion display set to 120 Hz.

## Notes on the screenshots

- The Graphics screen reports **"NVIDIA GeForce RTX 4090 | 28.1 GB VRAM | 36 GB RAM"**. The AoE4AE wrapper supplies spoofed NVIDIA device IDs to D3DMetal. The real GPU is the Apple M3 Max, as shown in the Metal HUD in the videos.
- The Graphics screen lists **Resolution 1920x1080** from the saved game configuration, while the launcher opened a **1352x845** window with `-window -width 1352 -height 845`. The Metal HUD in the videos reports the actual window size: 1352x845.
- The idle-villager reminder at the lower left of the first two videos is the game's own tutorial hint. It was left in so the clips show the unedited game UI.
