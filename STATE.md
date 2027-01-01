# STATE

As of 2027-01-01 WIB, handover checkpoint by `k1-orc` before a model update (previous checkpoint 2026-12-30). The Producer owns this file. Check the live repo and services before acting.

## Now
- **Launch four = originals (D16, 2026-12-30).** Launch versions are the pre-taste-merge `docs/insights/drafts/*.codex-agent-article-writer.md`. The 3 Insights pages already in the Hugo build (`site/content/insights/`: DXOMARK, UAE GEEP, permit guide) differ from those originals by 20-34 body lines each (not yet read line by line); Hon Chuan / factory filming is not in the Hugo build yet.
- **Selected work (D17, 2026-12-30).** Diaz approved k5-art's proposal (`reports/2026-12-30-selected-work-shortlist.md`): a six-card homepage gallery (JAL, Gajah Tunggal, Honda City, UAE GEEP, Ruth Garcia, Natur-E), no pills, View all work leading to an expanded /work/. Diaz is pulling 5 clean stills; GEEP reuses its stage photo. Build is kw-001.
- **Hero loop:** Diaz has a new loop master (97 MB, 2027-01-01). Drop folder on kwf-web-dev: `~/incoming/loop/`; k1 encodes 1080/720/540 + WebP poster per D14 with ffmpeg (kw-002).
- **AI-on-set A/B test** (`briefs/2026-12-12-ai-on-set-voice-test/`, k2-cd, Diaz-approved 2026-12-12): not run; needs Diaz's go for two fresh agy writer sessions.
- Prototype :4000 up (vite preview, pid 1111 since 2026-12-22, build 2026-11-19); hero supers live = 1, 3, 5 (`src/copy.js`).
- `knowledge/EDITORIAL-ROADMAP.md` has an uncommitted edit (+84 lines), presumably k4-editorial's; not reviewed by k1.
- Repo and launcher built (`c-031`) and pushed. First start 2026-12-10 (`c-032`): k1-orc, k2-cd, k3-strat, k4-editorial. Commissioning tests not yet run.
- First session ended with `swarm down` on 2026-12-10. A second `swarm down` followed on 2026-12-10: k1-orc did start-up only; the repo showed no new reports, briefs, decisions or knowledge changes.
- Third `swarm down` on 2026-12-10: k1-orc did start-up only, no assignment given. No new reports, briefs, decisions or knowledge changes; website repo still clean at `9c73e16`.
- Fourth `swarm down` on 2026-12-10: k1-orc did start-up only, no assignment given. Still no new reports, briefs, decisions or knowledge changes; website repo still clean at `9c73e16`.
- Website repo `~/katawarna-web-dev`: `main` clean at `9c73e16` on 2026-12-10. Ports listening at k1-orc start-up: dev 5000, prototype 4000, review 4100, Hugo preview 4200.
- All old seats and terminals closed 2026-12-10. Old lead helper report saved to `~/recce/notes/k1-lead-lanes-report.md`.

- Launch-four rewrites (UAE GEEP, DXOMARK, Permits, Hon Chuan): Diaz had Neon (agy) and Codex rewrite them; 8 Neon/Codex A/B drafts moved (untracked) to website `docs/insights/drafts/archive/2026-12-10-taste-test/` by k2-cd on Diaz's instruction; approved originals remain the launch versions. Voice-B round (`briefs/2026-12-10-launch-four-voice-b-test.md`): k4-editorial delivered all four `*-voice-b.md` (untracked, website drafts; :4100 all 200). Claims log `reports/2026-12-10-voice-b-claims.md` (2 UAE timing questions). Diaz's picks so far: DXOMARK = `case-study-dxomark-taste-merged.md` (over B); UAE GEEP = `case-study-uae-geep-final.md`, assembled from his section picks (uncommitted, QA passed per k2-cd; two optional nits await his OK). Hon Chuan and Permits B still unread. New brand rules: BRAND.md 'understate; don't be clever' (`5ed5231`), 'never blame a person or organization, always show the solution' (`4c33379`); VOICE.md §0 tone summary (`f0d2a64`). Claims log `reports/2026-12-10-voice-b-claims.md`.
  - k4-editorial (codex) delivered 4 `*-taste-merged.md` review copies (untracked, website `docs/insights/drafts/`; on review app :4100, all 200; draft flags match originals). Unconfirmed Neon claims left out, listed for Diaz/Brian in `reports/2026-12-10-launch-four-claims-checklist.md`. k4 committed its report and knowledge edits (`a830fac`); k2-cd follow-up fixes applied to merged Permits and DXOMARK.
- Runtime trials 2026-12-10: k4-editorial tried on codex, back on agy (Diaz go, now `t20`); k2-cd on claude by runtime override (`roster` says codex for k2).

## Waiting on Diaz
- Launch four: answer the claims logs where they touch the originals (with Brian); tell k4 where the private East Java deck is. (Version choice settled by D16; the GEEP nits lapse with it.)
- Selected work: 5 clean 16:9 stills (JAL, Gajah Tunggal, Honda City, Ruth Garcia, Natur-E). Not blocking the kw-001 build.
- AI-on-set A/B test: go for the two writer sessions.
- Launch media (D14): homepage Play showreel source (R2 or YouTube) undecided; R2 bucket + `media.katawarnafilm.com` not yet requested from greybeard; point `REEL_MEDIA` (dom.js) and the no-JS link in `home.html` at R2 (website go needed); phone-on-4G test of the prototype passed 18 Nov (website HEAD-DEV); re-check once the loop is served from R2.
- Commissioning: the first real editorial assignment.
- Seat runtimes in `roster`: an edit is in the working tree, uncommitted (k2-cd and k5-art `codex`, k4-editorial and k7-builder `agy`, k9-qa `claude`). Diaz owns the file; committing it takes a go.

- `GOVERNANCE.md` has two sections numbered `## 6` (Continuity and activation; Starting up). Renumbering needs a go.

## CD holds
None.

- **Orion reels / YouTube task (Diaz 2027-01-01, STOPPED by Diaz mid-survey).** Ask: organize folders on Orion, cross-check against https://www.youtube.com/@KatawarnaFilm/videos, upload what's missing, pull from Drive what isn't on Orion. Done so far: read-only listing of Orion top level, `1. KWF Clients`, `4. Projects`, `6. KWF Reels` (~40 delivery masters + `KWF Reel 2026 - Graded Selects v01`), `10` (raw Kerry/OCBC). Nothing moved, created or deleted; no uploads; YouTube list not yet extracted. Open before resuming: which folder(s) to organize and to what scheme (dry-run manifest first); public vs unlisted per film (client films); how uploads happen (YouTube credentials must not go on kwf-web-dev without a go; Diaz may upload himself). **Update 2027-01-01:** Diaz clarified the goal: the website should have the current YouTube reels. Read-only comparison done (`reports/2027-01-01-youtube-vs-work-page.md`); D18: best work only, so the kw-001 selection stands (six on the homepage, 17 on /work/) and nothing is added in bulk. Awaiting Diaz: how the site stays aware of channel changes (k1 proposes a check at each site build that flags new or unavailable films and never publishes by itself); brief after kw-001. Orion moves and YouTube uploads remain stopped. Diaz 2027-01-01: the reels are his main concern, ahead of the kw-001 copy. Orion `6. KWF Reels` checked read-only against the public channel (names + running times): a batch of finished films there has no public YouTube match, so the channel is not the full pool for 'best work'. Awaiting Diaz's picks; check client permission before anything is published. Diaz wants to upload missing films with agent help, logging in himself. Proposed first four: UAE GEEP highlight, Gajah Tunggal short, Giti x VW ID. Buzz, Microsoft AI Skilling (not individually confirmed by Diaz).
  - **Upload route, decided by Diaz 2027-01-01 in c1-gb's pane:** the shared `chrome-agents` browser, risk accepted, don't re-raise. Setup is greybeard's c-069 (copies the four films to chrome-agents, adds the browser tool to k1-orc's project), awaiting Diaz's go in c1-gb's pane as last seen 11:06. After it: restart k1-orc, Diaz signs in himself at https://chrome-agents.katawarna.id, k1 uploads as **private only**; public/unlisted is Diaz's call per film. When done: Diaz signs out, tell control/c1-gb to delete the copies.
  - Texts: `reports/2027-01-01-youtube-upload-texts.md` (k6-copy), not approved yet. Seen by k1 in the frames, to clear before anything leaves private: GEEP 0:44 shows rows of ID-style portraits on a ministry screen; Microsoft 0:53 shows a dashboard with a farmer's name, location and IDs. k1 recommends dropping the Microsoft film (it is about eFishery, whose founder was convicted in the 2026 fraud case); asked Diaz, no answer yet. Gajah Tunggal subtitle at 3:24 reads oddly ("Join us to the world ahead").
  - **Next for k1-orc after restart:** check the browser tool is loaded and c-069 is done (ask control/c1-gb if not), ask Diaz whether Microsoft is out, wait for him to say he is signed in and to start, then upload as private.
- **Seats running:** k1-orc, k5-art (t22, kw-001 handoff done), k7-builder (t23, kw-001 build done), k9-qa (waiting for the copy check), k6-copy (drafts done).

## Access
- **Orion** (raptor NFS, live company share) mounted read/write at `/mnt/nfs/Orion` on kwf-web-dev (greybeard c-068, Diaz's go, 2027-01-01). Rules: work on copies in our own folders; never move, rename or delete existing files there unless Diaz asks; nightly snapshot 00:00, 4 weeks; problems go to control/c1-gb at once.

## Open gos
- **kw-001** Selected work build (`briefs/2026-12-30-kw-001-selected-work-build.md`): six on the homepage, /work/ hub with 17 entries (15 films + 2 case studies; brief's 16 was k1's miscount), launch site only (`site/`), root `src/` untouched. Builder k7-builder, verify k9-qa. Diaz gave the go in k7-builder's pane 2027-01-01; built on website `9c73e16`, uncommitted; self-verified on :4200 (`reports/2026-12-30-kw-001-build.md`, rollback commands inside). k9-qa 2027-01-01: FAIL, small fixes (`reports/2027-01-01-kw-001-qa.md`); all acceptance items pass. Open: the copy only (keyboard focus in the /work/ player fixed and PASSED k9-qa recheck 2027-01-01): /work/ intro + meta description and the privacy video paragraph no longer true (k6-copy drafts ready in `reports/2027-01-01-kw-001-copy-fixes.md`, Diaz 2027-01-01: not yet, the reels come first). After approval: k7-builder inserts it, k9-qa checks those lines, then the commit go. Commit needs its own go.

- **kw-003** (proposed, no brief, no go) Small player and phone fixes before launch, from `reports/2027-01-01-kw-001-qa.md`: homepage player, Shift+Tab out of a film gets stuck on the page body (older than kw-001); both players, Close button half off-screen on a sideways phone; `/work/` player, Shift+Tab in the first half second loses the highlight; homepage theme button cut off at 375px (older than kw-001).

## To reconcile at commissioning (Producer)
- Review Board contents and unanswered picks; the 25 Nov go-live that did not happen; service/About photos, redirects, showreel hosting; old audit rechecks.

## Rollback points
- `kwf-web-dev` packages (kw-002, done 2027-01-01, Diaz's go in k1 pane): ffmpeg 7.1.6 installed via apt. Before-list `reports/2027-01-01-kw-002-pkgs-before.txt`; added packages `reports/2027-01-01-kw-002-pkgs-added.txt` (rollback: `sudo apt-get purge` that list).
- Website: nothing changed.
