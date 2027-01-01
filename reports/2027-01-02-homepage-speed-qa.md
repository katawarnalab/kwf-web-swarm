# QA: homepage after the speed work

**FAIL: two fixes needed before it goes further.** The speed work itself is sound: layout, scrolling, the resting page loop, themes, pictures and build all hold up. It fails on the showreel's Stop control, and on how the glows look on phones.

- **Verifier:** `k9-qa` · 2027-01-02 · **Brief:** `briefs/2027-01-02-homepage-speed-qa.md`
- **Tested:** uncommitted changes on `9c73e16`, preview `:4200`, with `?lite=0` (full) and `?lite=1` (light). The old version was the backup bundle from `ref/backups/hero-speed-20270102/`, loaded into the same page.
- **Not proven here:** speed on a normal computer. This box has no graphics card.

## Findings

### 1. High: the showreel cannot be stopped by mouse or touch (older bug, worse in the light version)
- **Reproduce:** click Play showreel, then click or tap the centre of the film. It keeps playing. In the full version, also scroll to the video panel and click its round Play button: nothing starts.
- **Cause:** the empty `#page` layer inside `#app` (`z-index: 2`) lies over `#hero-reel` (`z-index: 0`) and takes every click. Hovering never reveals Stop for the same reason.
- **Where:** full, light, the old version, and the prototype on `:4000` for the panel button. The speed work did not cause it.
- **In the light version there is no clear way to stop.** On a computer no control is visible. On a phone a round button sits over the film the whole time, shows a play triangle although it means Stop, and does not respond. Escape does nothing in any version.
- **What does stop it:** scrolling away, the film ending, or the keyboard (finding 3).
- **Suggested fix:** let clicks through the empty part of `#app`/`#page`, and give Stop its own icon and a visible place, at least in the light version. Escape would be a sensible addition.

### 2. Medium: on phones the glows now show as distinct spots (new)
- **Reproduce:** 390x844, top of the page, either version, compared with the old one.
- **What changed:** the old glows were almost invisible there. Now there is a pink spot on the bonnet left of centre and another at the right edge; in the dark theme, a blue one at the right edge.
- **Cause:** the old 40px blur spread these small circles very thin on a phone. The painted ones in `.hero-reel-haze` (`style.css`) are sized only in `vw`, with no blur, so they stay concentrated.
- **Not on the intended list.** At 768px and wider the match is close. Softer or larger glows below 768px would fix it. Diaz or k5-art may prefer the new look, so it is their call.

### 3. Medium: keyboard focus after starting the showreel
- **Light version (new):** focus stays on the now invisible Play showreel button. Pressing Enter again restarts the film from the beginning.
- **Full and old versions:** focus drops to nothing.
- **All versions:** Stop comes before the logo, so it takes 8 presses of Shift+Tab to reach it. Once there it is visible and outlined, and Enter and Space both stop the film. In the light version focus then drops to nothing.
- **Suggested fix:** move focus to Stop when the film starts, and back to Play showreel when it stops.

### 4. Low: gallery pictures slightly small on the sharpest screens (new)
Homepage cards need 1,074 px on a 390px phone at scale 3, and 1,082 px on a 1920 screen at scale 2. The largest copy is 960 px, where the old pictures were 1,280. That is about 11% short and hard to see. A 1,280 copy would close it.

### 5. Low: who could get the light version by mistake
- Ordinary NVIDIA, Intel, AMD, Apple, Adreno, Mali and PowerVR names all get the full version; SwiftShader, llvmpipe and Microsoft Basic Render get the light one. This was tested on the names, not on real devices.
- `lite.js` also picks light whenever WebGL is missing. A normal computer or phone with WebGL switched off (a privacy setting or extension, company policy, iPhone Lockdown Mode) would get it. The page still works, so this matters little once finding 1 is fixed.

### Note: the Showreel link
The footer's Showreel link moves to the showreel but does not start it, as before. In the full version it lands on the panel whose Play button cannot be clicked (finding 1). In the light version it goes to the top, where Play showreel works.

## What passed

| Check | Evidence |
|---|---|
| 1. Look and movement | Old, full and light compared on the same film frame at several scroll positions. Only the intended differences, apart from finding 2. Headline at rest identical at scale 1 |
| 2. Sizes | 1920, 1440, 1440 at scale 2, 1024 (flat and 3D), 768, 390, and sideways 844x390. No sideways scroll. Crossing 1024 px reloads into the right layout in both versions; a half-typed brief still prevents the reload, as before |
| 3. Showreel, the rest | Starts from Play showreel. Shows the whole picture (the old version cropped it at 1440). Stops on scroll and at the end, and the loop comes back |
| 4. Page loop at rest | 0 animation frames per second at rest. Wheel, menu links, Tab, theme, gallery film, and leaving and returning all wake it, with no backward jumps. 0 frames with two headlines; 1 frame without one in the full run, not noticeable. Leaving the tab was simulated |
| 5. Keyboard, otherwise | Header, Play, gallery in order with visible outlines. Gallery cards fade in within about a second of focus, as before. With reduced motion the loop does not play |
| 6. Pictures | 6 on the homepage, 17 on `/work/`, none missing. All 16 small copies match their original still |
| 8. Code review | No further real bugs in the listed files |
| 9. Errors and build | No page errors. Fresh bundle identical to the served one apart from path comments; `home.json` and `work.json` fresh; Hugo 49 pages; `check-public.mjs --final` passes |
| kw-001 | Still intact: 17 cards, player focus stays inside over 12 Tabs, focus returns to the card, no-JS list shown, root `src/` untouched |

First scroll after a rest, drawn on this box's processor, one version at a time: frames took 67-383 ms in the old version, 17-150 ms in full and 17-150 ms in light.

## Not tested
Real phones and computers with a graphics card, Safari, Firefox, a real screen reader, and judging smoothness by eye.

## State left behind
No edits, commits or restarts in the website repo; its status and built files are unchanged. Only browsers I started were used; Diaz's `chrome-agents` tab was not touched. One slip: a scratch copy of mine briefly filled `/tmp` on `kwf-web-dev`. I removed it at once; all four previews answered normally afterwards.

## Recheck (2027-01-02, after k1-orc's fixes)

**PASS.** Findings 1 to 4 are fixed and nothing else broke. Finding 5 stays as it is, as agreed. Scope: the brief's Recheck section only.

| Check | Result | Evidence |
|---|---|---|
| 1. Play and Stop | Pass | Full and light, 1440 and 390: mouse or touch, Enter, Space and Escape all stop the film and the loop returns. It replays after Escape. The video panel's own Play button now works. Scrolling away and the film ending still stop it |
| 1. Focus | Pass | Goes to Stop on start. On stop it returns to Play showreel in the light version, and stays on the panel's button in the full one |
| 1. Stop's look | Pass | White 44 px circle with a cross, top right, always visible |
| 2. Everything still takes clicks | Pass | 1440: all 57 links, buttons and fields in the page body reachable. 390: 42 of 57, the same as the old version; the other 15 are photos in the sideways strip, out of view. Menu (1440), logo, theme, form typing and choices, footer link, contact bar, gallery film and photo viewer also tried |
| 2. Nothing hidden takes clicks | Pass | No invisible link or button found under a grid of points down the whole page, both versions and sizes |
| 3. Phone glows | Pass | The spots are gone. Close to the old version in both themes, at the top and at four points further down |
| 4. Pictures | Pass | 16 new 1,280 px copies match their originals. None missing or too small on a phone at scale 3 or 1920 at scale 2, on the homepage and `/work/` |
| 4. Errors and build | Pass | No page errors. Fresh bundle matches the served one; Hugo 49 pages; `check-public.mjs --final` passes |

**Low, from the code, not blocking:** the phone glows use `color-mix()` inside the same `background` line as the haze (`style.css`, last block). A browser too old to know `color-mix()` (Safari before 16.2, Chrome before 111) would drop the whole line, so the headline would sit on the film without its haze. Writing the softened colours out directly would avoid it. Not tested in such a browser.

Still untested, as before: real phones, Safari, Firefox, a real screen reader, and speed on a computer with a graphics card. The website repo was not edited.
