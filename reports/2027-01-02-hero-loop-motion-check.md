# Hero loop motion review · 2027-01-02 · k5-art

**V06 already has uneven motion.** The clearest hitch is the rotating overhead shot at 7.64–9.16 s. Four brief holds also survive into both web versions. I found no convincing added skips in HandBrake or the phone file. The picture joins smoothly at 30 s. A separate playback problem on Diaz’s computer remains possible.

**Recommended fix** — Reconform the affected shots from their original clips in the 25 fps edit. Start with the overhead shot as a proof. Use one source frame per timeline frame where the speed change is acceptable, then check the rotation at full size before applying the same treatment elsewhere. Another compression pass on V06 will preserve the uneven steps.

## What stands out

- **7.64–9.16 s.** Watch the straight pink floor edges turn. At 7.80, 8.00, 8.20, 8.40, 8.60, 8.80 and 9.00 s the picture takes a larger step. Median block travel rises from roughly 1.4–2.0 to 2.8–3.2 pixels at 320 px wide. That regular pulse is consistent with sampling 30 fps at 25 fps.
- **9.20, 10.20, 12.36 and 13.00 s.** Frames 230, 255, 309 and 325 nearly repeat the preceding picture. Mean absolute luma changes are 0.025, 0.164, 0.006 and 0.155 on a 0–255 scale. The next steps are 7.0, 8.0, 8.0 and 5.9. The first two holds are exactly 25 frames apart, consistent with 24 to 25 fps conversion. Original rates, missing source frames and intentional retiming cannot be established from a flattened export.
- **29.96 → 0.00 s.** The car stays aligned and the red and blue lights continue downward. Master luma change across the join is 1.47, between the surrounding 1.33 and 1.54. The visible cut is at 29.60 s, when the headlights give way to the front view. A player pause on restart would need a playback test.

## Shot log

Seconds from first frame, end exclusive. The last and first rows continue the same shot. Motion changes describe the images, not verified edit settings.

| Seconds | Picture | Motion judgment |
|---|---|---|
| 0–1.40 | Car and light beams | Light builds quickly, flashes near 0.76 and 1.32. No hold. |
| 1.40–3.24 | Cars on runway | Continuous pullback. |
| 3.24–4.92 | Portrait against disc | Very slight motion. |
| 4.92–5.96 | Street crossing | Busy lateral detail, fairly regular steps. |
| 5.96–6.68 | Low car pass | Uneven larger steps at 6.08, 6.20, 6.32, 6.44 and 6.60. |
| 6.68–7.64 | Banked chase | White roof surges across frame. Larger steps at 6.88, 7.08, 7.24, 7.44 and 7.60. |
| 7.64–9.16 | Pink overhead | Strong regular hitch detailed above. |
| 9.16–10.64 | Performer and dancers | Two holds amid continuous movement. |
| 10.64–12.20 | Raised hand | Small gestures, no clear skip. |
| 12.20–12.92 | Counter | Hold at 12.36, then quick reach. |
| 12.92–13.56 | Courier | Hold at 13.00. |
| 13.56–14.44 | Backlit pair | Gentle motion. |
| 14.44–15.40 | Table | Irregular hand movement, no clear hold. |
| 15.40–16.76 | Shadow | Smooth easing. |
| 16.76–18.56 | Window silhouettes | Very little travel. |
| 18.56–20.20 | Aerial street | Mild change pulse every 3–4 frames, weak evidence of retiming. |
| 20.20–21.72 | Track flyby | Most abrupt pan. At 20.56–20.92 the blurred car sweeps right to left while the road rolls. Large continuous steps can judder at 25 fps. |
| 21.72–22.28 | Wheel | Fast local motion, no hold. |
| 22.28–23.00 | Scooter detail | Accelerates into cut, particularly 22.68–23.00. Ramp-like, also consistent with passing close. |
| 23.00–23.96 | Scooter on road | Larger steps at 23.24, 23.52 and 23.76, visible against trees. |
| 23.96–25.88 | Forest | Steady drift. |
| 25.88–26.60 | SUV entering water | Shorter steps at 25.96, 26.20 and 26.40 amid acceleration. |
| 26.60–27.92 | Spray | Continuous sweep. |
| 27.92–28.84 | Hair in motion | Brief surge near 28.60, no hold. |
| 28.84–29.60 | Headlights | Subtle movement. |
| 29.60–30.00 | Car front | Clean continuation into opening. |

## Evidence and limits

Local ffprobe and ffmpeg checks covered all 750 frames in each of V06, showreel-loop-720.mp4 and showreel-loop-540.mp4. All three have 40 ms presentation spacing throughout. Both preview downloads matched local SHA-256 hashes. I inspected frame strips for every shot, measured successive 320×136 grayscale differences and searched 16×16 blocks within ±15 pixels. Motion estimates are approximate, particularly in blur or flat areas.

Against the master within ±4 frames, the same index was the closest luma match for 740/750 desktop and 741/750 phone frames. All exceptions favored a neighbor by at most 0.105 luma levels, in quiet shots or near holds. Compression obscures subtle movement there. No sustained offset appeared.

Video Understanding inspected only V06 and HandBrake at 25 fps in the windows 6.96–7.24, 7.88–8.12, 20.56–20.92, 22.68–23.00, 29.88–30 and 0–0.12 s. The same roof, floor, track, scooter and light movements appear in both. These are frame sequences, not a real-time display test.

Both preview URLs responded HTTP 200. In site/home/src, main.js calls sc.frame on visible GSAP ticks. scene3d.js renders while the hero is visible and eligible. Flat mode bypasses 3D, automatically below 1024 px width or 1.5 aspect ratio. Haze and blurred glows exist in style.css. Their cost on Diaz’s GPU is unknown. If even the steady forest shot stutters, compare the standalone 720 file, /?hero=flat and / at the same wide viewport on Diaz’s machine. A hitch unique to the full hero would implicate rendering. No local evidence isolates WebGL as the cause.
