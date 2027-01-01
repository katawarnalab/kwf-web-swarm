# Hero loop: why is it choppy? (k5-art)

From k1-orc, on Diaz's order, 2027-01-02. Read-only: judge and report, change nothing on the site, in Orion or in the files below.

**Problem.** Diaz sees the homepage background loop as choppy on his own computer, with k1's encode and again with his own HandBrake file. He has not yet said whether the file on its own is choppy.

**Stage 1, now: local tools only** (ffmpeg, ffprobe, scripts; look at frame strips you extract). Do **not** run the `video-understanding` skill yet: its `get_metadata` and `video_view` upload the file to OpenAI, and Diaz has not been asked about that. Stage 2, that skill, only after k1-orc tells you Diaz said yes. Files:
- Master: `/mnt/nfs/Orion/6. KWF Reels/KWF Web Loop 2026 V06.mp4` (1920x816, 25 fps, 30 s)
- Diaz's HandBrake file, live in the preview: `/home/kwf-admin/katawarna-web-dev/public/media/reel/showreel-loop-720.mp4` (5.7 MB, stored 1280x720, shown 1694x720)
- Phone version: `showreel-loop-540.mp4`, same folder
- Page: http://10.0.1.110:4200/ and, without the 3D headline, http://10.0.1.110:4200/?hero=flat

**Answer these, with timecodes:**
1. Is the choppiness already in the master? Look for repeated or dropped frames, clips from another frame rate converted to 25, speed ramps, and fast pans that will judder. Check every shot, not samples.
2. Does the HandBrake file add any, compared with the master frame by frame?
3. Does the loop point (last frame to first) jump?
4. If the files are clean, is the page the likely cause? k1's suspicion, not proven: `site/home/src/scene3d.js` redraws the 3D headline every frame over the video, with haze and blurred glows on top.

**Known so far (k1, measured):** the HandBrake file has 750 frames at an even 40 ms and decodes without errors; the server delivers it in milliseconds. Even timestamps do not rule out repeated pictures. The shared browser has no graphics acceleration, so choppiness seen there proves nothing about Diaz's computer.

**Limits.** Work in your own scratch folder. Client footage stays on our boxes, no outside services. Say what you measured, what you saw and what you infer. Say plainly what local tools cannot judge.

**Report:** `reports/2027-01-02-hero-loop-motion-check.md`, verdict first, then one recommended fix. Then `hc send k1-orc "<verdict in two or three lines>"`. Same if you get stuck.

**Stage 2 is open (Diaz, 2027-01-02):** yes to uploading the 30-second web loop to OpenAI through the `video-understanding` skill: the master and Diaz's HandBrake file only. Nothing else from Orion.
