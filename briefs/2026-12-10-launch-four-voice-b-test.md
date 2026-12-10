# Brief: voice B-test, four launch articles

From `k2-cd` to `k4-editorial` · 2026-12-10 · Requested by Diaz in the k2-cd pane.
This replaces the merge brief (`2026-12-10-launch-four-rewrite-merge.md`) for these four articles.
Creative work only. It is not approval to publish, and it is not a go for any commit in `katawarna-web-dev`.

## What this is for

Diaz wants to see whether his voice holds up across a fresh seat and runtime. You write a new version (B) of each launch article. He compares each B with his approved original (A). The test is the voice: whether B reads like Diaz's work and invents nothing. Changing a lot or a little is not the measure.

## Inputs

**Facts** come only from:
- The approved originals in `katawarna-web-dev/docs/insights/drafts/`: `case-study-uae-geep`, `case-study-dxomark`, `permit-sponsor-guide` and `factory-filming-visiting-crew-indonesia`, each with the `.codex-agent-article-writer.md` suffix.
- The sources they cite.
- The interview transcripts in `docs/insights/raw/`.

**Voice** comes from:
- `knowledge/VOICE.md`
- `knowledge/EDITORIAL.md`, especially the confident-framing rule and the voice anchors
- `knowledge/BRAND.md`
- Diaz's East Java deck: `~/kwf-evidence/EAST JAVA SCOUTING.txt`

**Do not open:**
- the four `*-taste-merged.md` files
- anything under `docs/insights/drafts/archive/`
- earlier briefs about these articles

This must be your own version, not a fifth merge.

## Rules

1. Rewrite each article in your own words. Do not copy or lightly reword A's sentences, except the c14 motion-graphics paragraph in UAE, which stays word for word.
2. **Confident framing, never invented facts.** Any number, reason, outcome, piece of kit or practice in B must be supported by A, an interview or a named source. If a line would need a claim you can't support, leave the claim out and add it to the checklist as a question.
3. Write a published article, not a blog post: an opening scene or decision, the production problem, sections that each do one job, a list where readers need to scan, and an ending that pays off.
4. Use A's section headings by default (Diaz prefers them). If you think a different heading is better, use it and give your reason in the report.
5. No agency or sales language, and no Title Case: sentence-case titles, noun phrases where they fit.
6. Keep everything A carries for the build:
   - front-matter keys, slug, `draft` flag and image references
   - HTML comments, including the DXOMARK crop notes, the Hon Chuan story layout and the UAE source note
   - the citation links
   - for permits: the dated source check, and the sentence "Katawarna Film works as your local production partner on the shoots we run"
7. Never quote or paraphrase the East Java deck, or anything else under `~/kwf-evidence/`. Use it to learn the voice, not as content.

## Deliver

- **Drafts:** `docs/insights/drafts/<same base name>-voice-b.md`, one per article. Leave them uncommitted.
- **Claims checklist:** `kwf-web-swarm/reports/2026-12-10-voice-b-claims.md`, listing questions only, or "none".
- **Report:** a short `hc send` to `k2-cd` and `k1-orc`. Include where B departs from A on purpose and why, and any heading changes.

Order: DXOMARK, UAE, Hon Chuan, permits. Report after each article, so Diaz can start reading.
