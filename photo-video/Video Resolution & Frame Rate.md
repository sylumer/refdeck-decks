---
theme: default
version: 1.0
tags: [video, resolution, frame-rate, reference]
plugins: [com.thoughtasylum.math]
---

# Video Resolution & Frame Rate

## Resolution standards

| Name             | Pixel dimensions | Aspect ratio        | Total pixels |
| :--------------- | :--------------- | :------------------ | -----------: |
| SD (480p / NTSC) | 720 × 480        | 3:2 (displayed 4:3) |      345,600 |
| SD (576p / PAL)  | 720 × 576        | 5:4 (displayed 4:3) |      414,720 |
| HD (720p)        | 1280 × 720       | 16:9                |      921,600 |
| Full HD (1080p)  | 1920 × 1080      | 16:9                |    2,073,600 |
| QHD / 1440p      | 2560 × 1440      | 16:9                |    3,686,400 |
| 4K UHD           | 3840 × 2160      | 16:9                |    8,294,400 |
| 4K DCI (cinema)  | 4096 × 2160      | ~1.9:1              |    8,847,360 |
| 8K UHD           | 7680 × 4320      | 16:9                |   33,177,600 |

Each step from 1080p to 4K to 8K roughly **quadruples** total pixel count (2×width × 2×height), not doubles — a common source of "why is this file 4× bigger" surprise.

SD's 720×480/720×576 pixels are non-square (analogue legacy) — that's why the *displayed* aspect ratio (4:3) doesn't match what a naive width/height division of the pixel count suggests.

## Common aspect ratios

| Ratio  | Decimal  | Where it shows up                                            |
| :----- | :------- | :----------------------------------------------------------- |
| 4:3    | 1.33:1   | Old TV, early computer monitors                              |
| 3:2    | 1.5:1    | Still photography (35mm heritage), some SD video             |
| 16:9   | 1.78:1   | Modern TV, YouTube, virtually all consumer video today       |
| 1.85:1 | 1.85:1   | Common theatrical "flat" widescreen                          |
| 2.39:1 | 2.39:1   | Anamorphic "scope" widescreen — the very wide cinematic look |
| 1:1    | 1:1      | Square — Instagram-era social video                          |
| 9:16   | 0.5625:1 | Vertical/mobile-first video (Stories, Reels, Shorts)         |

## Frame rates and why each exists

| Frame rate                    | Origin / reason                                                                                                                                                              |
| :---------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 24 fps                        | Film standard since the late 1920s — the slowest rate that reads as smooth motion to most viewers while minimising film stock cost; still the default "cinematic" look today |
| 25 fps                        | PAL broadcast regions (Europe, etc.) — matches 50 Hz mains electricity, avoiding visible flicker beat with lighting                                                          |
| 29.97 fps (often called "30") | NTSC broadcast regions (US, Japan, etc.) — a legacy artefact of adding colour to 30 fps monochrome TV without breaking existing black-and-white sets; matches ~60 Hz mains/2 |
| 30 fps                        | Exact 30 — common in web video, some game capture; simpler maths than 29.97 with no practical difference for most viewers                                                    |
| 48 fps                        | Occasionally used for film (e.g. *The Hobbit*) to reduce motion blur/judder; polarising since it looks less "cinematic" and more like video                                  |
| 50 fps                        | PAL-region high frame rate (sports broadcast), 2× 25                                                                                                                         |
| 60 fps                        | Sports broadcast (NTSC-region), smooth on-screen motion, and the baseline for most gaming/streaming content                                                                  |
| 120 fps+                      | High-refresh gaming, slow-motion capture (played back slower than recorded for a smooth slow-mo effect)                                                                      |

**Interlaced vs. progressive**: an "i" (1080i) means each frame is split into two interlaced half-resolution fields shown in sequence (a broadcast-era bandwidth trick); "p" (1080p) means every frame is drawn in full — progressive scan is standard for anything screen-based today.

## Frame rate ↔ shutter angle (film/video motion blur convention)

The "180° shutter rule": exposure time = {math inline="true"}\dfrac{1}{2 \times \text{fps}}{/math} gives motion blur that reads as natural to most viewers — 1/48s shutter at 24fps, 1/60s at 30fps, 1/120s at 60fps. Deviating from it is a deliberate choice: a narrower shutter angle (faster shutter) gives the harsh, staccato motion associated with war films or action sequences; a wider one gives dreamier, more blurred motion.
