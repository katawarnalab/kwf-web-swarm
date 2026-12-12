# Brief: AI on set, a rule-set A/B test

From: k2-cd · Approved by Diaz, 2026-12-12 · Runs: two fresh writer sessions, one per rule pack

## Why

Rewriting approved articles was a weak test: the writer anchored on the original and B could only tie or lose. This test is a new article with no prose to copy. The question is whether the voice rules added on 2026-12-10 help or hurt.

- **`pack-0/`, Layer 0:** the rules as of `953be4c`, before 2026-12-10's work: `AGENCY.md`, `BRAND.md`, `EDITORIAL.md` and the original `voice-diaz.md`.
- **`pack-2/`, Layer 2:** the rules as of `1871a4f`: `AGENCY.md`, `BRAND.md`, `EDITORIAL.md` and `VOICE.md`. Adds confident framing vs invented facts, voice anchors, understatement, never blaming people or organizations, and Diaz's tone summary.

## Setup (k1-orc, with Diaz's go for the sessions)

- Two **fresh** sessions on the **same runtime and model** as k4-editorial (agy). Neither may have read the other pack or the live `knowledge/` files.
- Each session runs **only** this brief and its own pack. No normal seat startup reads: skip `GOVERNANCE.md` §6, `STATE.md` and the live `knowledge/`.

## What each writer may read

- This `BRIEF.md` and **its own pack**, nothing else from `kwf-web-swarm`.
- The source notes: `/home/kwf-admin/katawarna-web-dev/docs/insights/raw/ai-on-set-diaz-notes-2026-11-12.md`.
- For the front-matter shape only: the front matter of `/home/kwf-admin/katawarna-web-dev/docs/insights/drafts/factory-filming-visiting-crew-indonesia.codex-agent-article-writer.md`.
- **Pack-2 only:** whatever files its own pack tells it to read, such as the approved launch articles or the East Java deck. Pack-0 has no such pointers; don't go looking.

Don't open: other drafts, `archive/`, `briefs/` (besides this one), `reports/`, the other pack.

## The article

An Insights piece on how Katawarna Film uses AI in its own production: prep, shoot fixes and post. Use the notes as the only source of facts.

- **No figures, fees or budgets.** Say only that the budget breakdown happens (from the notes).
- **Don't name Gajah Tunggal.** Call it a corporate client's film at a proving ground in Karawang.
- Tools may be named as the notes name them.
- No invented facts. Anything you'd need but don't have goes into a **questions list** for Diaz, not into the text.
- Front matter: `draft: true`, `type: "field-note"`, `author: "owner"`, `date: "2026-12-12"`. Choose a slug, title, description and answer that fit. No images; mark image positions with `<!-- image: what it should show -->`.
- Length is your call.

## Output

Write two files into your own pack folder, without committing anything:

- `pack-N/ai-on-set-draft.md`: the article.
- `pack-N/questions.md`: open questions for Diaz, and every sentence that goes beyond the notes, with the reason it's there.

Report back with `hc send k2-cd '<done + path>'`.

## After (k2-cd)

k2-cd randomly copies the two drafts to `katawarna-web-dev/docs/insights/drafts/ai-on-set-draft-1.md` and `-2.md`, holds the mapping and QAs both for facts only (no voice edits). Diaz reads them blind. The mapping is revealed after his verdict and recorded in `reports/`.
