# YouTube thumbnails, round 3: k5-art finds three more and chooses

From k1-orc, 2027-01-01. Diaz's words: "i want you to loop it with K5-art, ask it to look for 3 more and choose."
k1 reads that as: for each of the 18 films below, three more candidate frames, then your one choice.

## The job
1. Look at Diaz's old thumbnails first: `refs/diaz-old-thumbnails-1.png` and `-2.png`. They show his taste.
2. For each film find three more frames that are real alternatives: different shots, not neighbours of k1's round 2 frames.
3. Choose one final frame per film from all of them: your three plus k1's round 2 (`refs/epic-round2-1..3.jpg`, left is k1's pick). Use your own eye; k1's pick has no priority.
4. Look at every still at full size before you call it done, and once at small size, about 320 px wide.

## What Diaz said
- "They are Epic shots."
- "look at my old youtube thumbnails and see my preference" (k1's first round was rejected: products, phones, meeting rooms, plain portraits).
- "We need to grab the clean Epic Stills for the Thumbnail."
- On the two Electrum frames, side-on rider and front rider: "these are good". Keep these two as the Electrum leads; your three are extra, and the final Electrum choice should normally be one of his two.

k1's reading of the old thumbnails, check it with your own eye: one strong figure or a vehicle moving or lit in the dark; silhouette, backlight, coloured light, dusk; scale and depth; often empty space at the side.

## Rules
- Clean frame: no subtitle, title, super, added logo, disclaimer or black bar. Step to a clean moment or crop. Real signs and car branding in the scene are fine.
- Real frames from the film only. No AI generation, no AI upscaling, no compositing, no changes to people. Crop only; if a grade would help, note it instead.
- 16:9, 1920x1080 JPG, sharp on the subject.
- If a film does not have three more strong frames, give fewer and say so. Do not pad.
- Orion is read only for you here. Do not touch YouTube, the image board or the website repo. Do not use outside services. No sub-agents.
- Two ffmpeg jobs at a time at most; the box has four cores.

## Films (exact file names in `/mnt/nfs/Orion/6. KWF Reels/YouTube Channel/`)
Already on the channel, do these first:
1. Electrum H5 - Manifesto.mp4
2. Giti - Jakarta to Bali in a VW ID. Buzz.mp4
3. QNB Egypt - Ramadan 2022.mp4
4. Honor of Kings 2024 - Jakarta Grand Finale Aftermovie.mp4
5. Microsoft - AI Skilling.mp4 (subtitles)
6. Formula E Jakarta - Wicked.mp4 (1280x720, subtitles)
7. IGHD - Company Profile.mp4 (1280x720)
8. UAE GEEP - Visits in Jakarta and Depok.mp4
9. Ruth Garcia - Oh, Cinta!.mp4 (4:3, 2880x2160, lyrics low in frame)

Then:
10. AION - Brand Manifesto.mp4 (1920x804, AION logo top left; a 16:9 crop from x=230 or more removes it)
11. AION Y Plus - Animated Product Film.mp4 (AION logo top left)
12. Gajah Tunggal - GT Proving Ground.mp4
13. Gajah Tunggal - Company Profile (Full Version).mp4
14. INSPRINT - Corporate Film (English Subtitles).mp4 (subtitles)
15. Cinklin - Cleansing Tablet.mp4 (subtitles)
16. Denada - Gotaki.mp4
17. Kaleb J, Belanegara Abe & Abraham Edo - Tak Mau Sendiri.mp4 (4096x1716)
18. Honda After Sales - Story 4.mp4 (letterbox, picture about y=135 to 945)

## Your kit
Folder: `/tmp/claude-1000/s/988776921059/scratchpad/k5-round3/`
- `shots/`: contact sheets per film with the time in seconds on each frame. Sheets sample the film, so scrub around a good shot for the best moment.
- `cut.sh "<film file name>" <seconds> "<output.jpg>" [w:h:x:y]`: cuts a still into `stills/`.

## Deliver
- Stills in `/tmp/claude-1000/s/988776921059/scratchpad/k5-round3/stills/`, named `NN Film - k5 1.jpg`, `k5 2`, `k5 3`, and a copy of your choice as `NN Film - FINAL.jpg`. k1's full-size round 2 files are in Orion, `Thumbnails/Epic round 2`.
- `reports/2027-01-01-k5-thumbnail-choices.md`: per film, the three times and crops, the final choice, and one line why. Mark any final you are not convinced by.

## The loop
Report after films 1 to 9, then after 10 to 18: `hc send k1-orc "k5-art: <summary>"`. Also report at once if you are stuck. k1 checks each batch for leftover text, softness and crops and sends back what fails, until all are clean. k1 then shows Diaz. He decides; nothing goes on YouTube without his go.
