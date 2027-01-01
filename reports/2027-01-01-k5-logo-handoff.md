# Thumbnail v3 handoff

The eight v2s are on [board item i157](http://10.0.1.110:4100/board#i157). k1-orc finds the AION Brand Manifesto, AION Y Plus, Cinklin and Giti v2s good; Diaz has not ruled on them yet. Keep those and every earlier file. No v3 thumbnails have been rendered or posted. The scratch directory is `/tmp/k5-logos.mwwdfi/`. Write only four new `<Film> - LOGO v3.jpg` files in Orion `6. KWF Reels/YouTube Channel/Thumbnails/Round 5 - with logos/`. The next sheet should show the four v3s plus two small clean Gajah Tunggal runners-up with timestamps. No YouTube or hosted image tools.

| Film | State and next step |
|---|---|
| Gajah Tunggal company film | Reviewed all 59 consecutive frames from 169.60 to 171.92 s at 25 fps. Full-size PNGs are in `gtc-seq/00.png` through `58.png`, with decode timestamps in `gtc-seq/info.log`. Three labelled sheets are `gtc-seq-0.jpg`, `gtc-seq-20.jpg`, `gtc-seq-40.jpg`. No locked pick yet. Start with **170.48 or 170.52 s** (22/23) for a large lead car, clear separation and sky. Compare **170.32 s** (18, bolder lead car close to the lower edge) and **170.88 s** (32, wider separation and smaller lead car) as clean runners-up. Before about 170.12 s the trailing cars overlap the lead car or feel crowded. After about 171.20 s the lead car is much smaller and the sky shallower. `gtc-scan/` contains the already-extracted 1.5-second sparse samples of the same film. Still need to inspect them for another appearance of the formation. Make the sharp client logo solid white through its original alpha, put it above the trees, and keep all three cars whole. |
| GT Proving Ground | Diaz chose `Round 4 - Diaz picks/Superless/Proving Ground aerial 2 - sunrise wide.jpg`. Inspected the frame. Place the same white client logo large in the clear sky, preferably over the darker blue part. Label this and company film **white made by us**. Use the client corporate mark as supplied, with no added Proving Ground text. |
| Honda After Sales Story 4 | Keep the v2 source frame. The black fridge door between the people has a calm patch just below the controls, roughly x670–835 starting around y585 in the 1920×1080 original. Try the H wholly inside that surface, around 155 px wide before any modest crop. Check the left person's shirt and the door seam at native size. No layout rendered. |
| INSPRINT | Keep the v2 source frame and cyan lockup. Try a modest left-anchored crop to give the logo more space relative to the technician, then place a larger lockup beside the technician around mid-height on the left, testing readability over the glass band. Keep both lines off the sleeve and away from the bottom corner. No layout rendered. |

`title.cjs` is the working v2 Sharp compositor, with existing source paths in `plan.tsv`. Copy it for v3 before changing it. It uses Sharp from `/home/kwf-admin/katawarna-web-dev/tools/import/node_modules/sharp`. Trim transparent asset padding, resize the asset, composite over a 1920×1080 frame, then save JPEG below 2 MB. Inspect the placements at native size and at 320×180. The `sheet()` helper in `title.cjs` can make a labelled board sheet. For the sized-down runners-up, use the original clean frame PNGs. For the recurrence scan, from the scratch directory run `node gtc-grids.cjs gtc-scan 54 160 90 6` and inspect the generated sheets. The full three-car source is `/mnt/nfs/Orion/4. Projects/KWF Showreels/3. FOOTAGE/3.3 CORPORATE & EVENTS/GTC_LONG_RELEASE_05_SUPERLESS_PRORES.mov`. Exact single-frame extraction uses `ffmpeg -ss 170.48 -i "$film" -frames:v 1 -pix_fmt rgb24 pick.png`.

Logo assets in scratch: `Corporate_Logo.png` (horizontal) and `Corporate_Logo_(B)-01.png` (stacked) came from the Orion Gajah Tunggal client package. Copy either to a working asset and set RGB to 255 in a Sharp raw RGBA buffer, preserving every alpha byte. `Logo H-Chrome-01.png` is the original client Honda H. `insprint-cyan.png` uses the official INSPRINT site alpha and the film end-card cyan sampled at RGB 5, 205, 255. The other v2 assets remain in scratch.

Board upload from the box uses `curl -fsS -F 'file=@<sheet.jpg>' -F 'author=k5-art' -F 'note=<review note>' http://10.0.1.110:4100/api/board`. Verify the returned item with `GET /api/board/<id>`, then send the board permalink, Gajah Tunggal pick time and reason to k1-orc.

## State after the Astra session

Diaz's exact placement instruction was “ok pull up your placement one by one”. He then asked “cant you open it here” and answered “no” when asked if the image appeared inline. He gave no placement correction or approval. The remaining conversation concerned Codex image visibility.

Only one placement draft was made, **1/8 Gajah Tunggal company film**, board i158. The served JPEG was verified byte-for-byte against the local draft.

http://10.0.1.110:4100/board/files/20270101-170048-i158.jpg

All new working files are under `/tmp/k5-logos.mwwdfi/`. No new script was saved. Inline Node used the Sharp module named above. `title.cjs` and the v2s are unchanged.

- `GTC-review-025052-01.jpg` is i158. Use `gtc-seq/23.png` at 02:50.52, original 1920×1080, no crop. Sharp trim `Corporate_Logo.png` with defaults, decode raw RGBA, set RGB to 255 preserving alpha (white made by us), resize to 1040 px wide preserving aspect, encode PNG in memory, composite at left 440, top 40. JPEG quality 96, chroma 4:4:4. `GTC-check-01.jpg` is the 800 px wide check.
- `gtc-three-review.jpg` is a local clean comparison, frames 18, 23 and 32 at 02:50.32, 02:50.52 and 02:50.88. My pick is 02:50.52 for clear separation and room below the lead car. Diaz has not picked a time. The recurrence scan is still outstanding.
- `i157-review.jpg` is the downloaded v2 sheet. `i157-review-mini.jpg` and `gtc-seq-{0,20,40}-mini.jpg` are 700 px wide inspection copies.

Next, wait for Diaz's verdict on i158 before showing Proving Ground aerial 2. Review one at a time. In Codex, give the direct board JPEG URL on its own line. No finals or new Orion files were made. On Diaz's final approval, report the film and filename to k1-orc via hc send. No hosted image tools or YouTube changes.
