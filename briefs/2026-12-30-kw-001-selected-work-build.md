# Build brief kw-001: Selected work, six on the homepage, full portfolio on /work/

From: k1-orc · 2026-12-30 · Creative source: `reports/2026-12-30-selected-work-shortlist.md` (k5-art, approved by Diaz 2026-12-30; D17) · Builder: k7-builder · Verify: k9-qa
**Status: needs Diaz's go in the builder's pane before any edit. Commits in the website repo need a separate go. No deploy.**

## Where

Website repo `~/katawarna-web-dev`, the launch site only:
- Homepage: the Hugo fork `site/home/src/` (`work.js`, `dom.js`, `main.js`, `copy.js` if a label is needed). After editing, run `node tools/home/export-data.mjs` and rebuild the bundle as `site/BUILD.md` says.
- Portfolio: `site/content/work/` and `site/layouts/work/` (`list.html`, `single.html`).
- **Don't touch the root `src/`** (it feeds prototype.katawarna.id; `site/BUILD.md`). The prototype on :4000 stays as it is unless Diaz says otherwise.

## Do

1. **Homepage gallery: six, fixed order.** JAL × Sandra Dewi; Gajah Tunggal; Honda City Hatchback launch film; UAE GEEP in Jakarta; Ruth Garcia, *More Than Just A Friend*; Natur-E White.
2. **Rotatable subset.** Keep the full 15-project list as the source of truth and mark the homepage six with something like a `home` order field, so any project can rotate in by changing data, not markup.
3. **Remove the category filter pills** (`GALLERY_FILTERS`, `pillsHTML` and their handlers) from the homepage, along with any related dead CSS.
4. **"View all work" link** below the grid, pointing to `/work/`. Keep the YouTube channel link, either there or on `/work/` as a secondary route.
5. **GEEP card** links to `/work/uae-geep-jakarta/` and doesn't open a player. Use the existing stage photo (`site/content/work/uae-geep-jakarta/i33.webp`), cropped or positioned to 16:9 with the speaker and flags in view.
6. **/work/ hub:** list all 15 gallery projects plus the 2 existing case studies (DXOMARK, UAE GEEP), one entry per project. That's 17 entries (corrected 2027-01-01 by k1-orc; the brief first said 16, wrongly counting GEEP among the 15 gallery films). Projects without a case-study page keep their current playback (YouTube; Molycop and Kerry still play from Drive). Choose the cleanest data model (Hugo data file or content entries) and say which you chose and why.
7. **Stills.** Diaz is supplying five clean 16:9 stills (JAL, Gajah Tunggal, Honda City, Ruth Garcia, Natur-E). Until they arrive, keep the current thumbnails and put the swap in one obvious place (a filename per slug), so it's a file drop. Don't pull frames yourself.

## Acceptance (k9-qa checks)

- Hugo preview :4200: the homepage shows exactly the six, in order; no pills; "View all work" goes to `/work/`; the GEEP card goes to its Work page; the other five play as before.
- `/work/` lists 17 entries (15 films + 2 case studies), with no duplicate project, and both case-study pages still render.
- No JavaScript console errors; the layout works at 375px and on desktop; no-JS fallback still lists the work.
- Root `src/` and the :4000 prototype are unchanged (`git diff --stat src/` is empty).
- `site/data/home.json` was regenerated, and the bundle and Hugo build run clean.

## Rollback

Website `main` is at `9c73e16` with only untracked drafts. Write the rollback point (HEAD plus `git stash`/diff path) to the report before editing. Report to `reports/2026-12-30-kw-001-build.md`, then `hc send k1-orc '<summary>'`.
