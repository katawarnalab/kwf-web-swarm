# Recipe: a smooth full-screen video on the homepage

Worked out with Diaz on 2027-01-02. Website repo `/home/kwf-admin/katawarna-web-dev` on `kwf-web-dev`, launch site in `site/`.

## 1. The loop file
- **Edit:** 25 fps timeline. Footage shot at 24 or 30 fps: set Clip Attributes > frame rate to 25, or it hitches (30 in 25 drops every sixth frame, 24 in 25 repeats one a second). No titles in the loop; the page puts its own headline on top.
- **HandBrake:** MP4, **Web Optimized on**, H.264 (x264), preset Slow, 8-bit, constant frame rate same as source, RF 26, 1694x720, cropping None, no audio. V07 came out at 6.9 MB.
- H.264 only. H.265 and AV1 do not play everywhere.
- **Install:** `public/media/reel/showreel-loop-720.mp4` (desktop) and `-540.mp4` (phones, x264 CRF 25). The folder is not in git. Web Optimized forgotten: `ffmpeg -i in.mp4 -map 0:v:0 -c copy -movflags +faststart out.mp4`.
- Browsers keep an old loop under the same file name: check in a private window.

## 2. Rules for the page
A browser without graphics acceleration blends every layer again for every video frame. What made it stutter, and what fixed it:
1. **No blur filters or separate glow layers over the video.** The glows are painted into the haze layer. This was the largest cost. On phones the painted glows need wider, fainter edges (`--soft` in `style.css`); a blur filter there cut scrolling from about 57 to 45 frames per second.
2. **Do not redraw the 3D headline while it stands still.** After its intro it becomes a picture that slides and grows by transform.
3. **Do not animate clip-path on video layers.** One frame with `overflow: hidden` crops; the sheet inside keeps its size.
4. **Let the page loop rest** when nothing moves; any input wakes it.
5. **Glows sit behind the video panel,** never over the film.
6. **Light version** (`site/home/src/lite.js`) for browsers that draw on the processor: normal scrolling, no glows, video scrolls away with the page. Force it with `?lite=1`, switch it off with `?lite=0`.
7. **Small gallery pictures:** after changing a still run `node tools/home/make-thumbs.mjs` from the website repo root. New stills need this on the `/work/` page too. The files are not in git.
8. **Clicks:** the empty `#app`/`#page` layer lies over the video panel, so it must let clicks through (`pointer-events`), or the showreel's Play and Stop are dead.
9. **Showreel:** always a visible Stop (cross, top right); Escape stops it; keyboard focus goes to Stop on start.

## 3. Build and check
- After any change in `site/home/src/`: `node_modules/.bin/vite build --config site/home/vite.config.js` from the website repo root. **Hugo does not run this step;** without it the preview on :4200 shows the old page.
- Measure with `knowledge/homepage-speed-test.cjs` (needs Playwright, in the website's `tools/capture`). Turn effects off one at a time and compare. Check with acceleration off, with no 3D, at phone size, and by eye.
- The browser must really have the new build: compare the served file with `site/assets/homepage/`.

## 4. Numbers, 2027-01-02 (drawn on the processor of `kwf-web-dev`, 1920 wide)
| | Start | Full version | Light version |
|---|---|---|---|
| Video at rest, pictures per second (loop is 25) | 6.5 | 19-22 | not measured apart |
| Scrolling the top 300 px, frames per second | about 4 | 14-17 | 15-16 |
| Scrolling the rest, second pass | not comparable | 14-21 | 28-49 |

In `chrome-agents` (no acceleration, light version, 1921x866): video at rest 24.4 with no dropped frames, scrolling 35-50.

With no 3D at all (the flat headline) scrolling runs at 60. With normal graphics acceleration nothing was measured here.

## 5. Publishing
The public site gets none of this by itself. It needs the website changes committed, the media files (not in git) put where the live site can load them, and a publish, each with Diaz's go. The headline picture uses a `blob:` image: allow it if a content security policy is added.
