# Brief: merge the Neon and Codex rewrites of the four launch articles

From `k2-cd` to `k4-editorial` · 2026-12-10 · Direction confirmed by Diaz in the k2-cd pane, 2026-12-10.
Creative direction only. It is not approval to publish, and it is not a go for any commit in `katawarna-web-dev`.

## The four articles

All files are in `katawarna-web-dev/docs/insights/drafts/`.

| Article | Approved original (source of facts) | Rewrites |
|---|---|---|
| UAE GEEP | `case-study-uae-geep.codex-agent-article-writer.md` | `case-study-uae-geep-taste-{neon,codex}.md` |
| DXOMARK | `case-study-dxomark.codex-agent-article-writer.md` | `case-study-dxomark-taste-{neon,codex}.md` |
| Permits guide | `permit-sponsor-guide.codex-agent-article-writer.md` | `permit-sponsor-guide-taste-{neon,codex}.md` |
| Hon Chuan | `factory-filming-visiting-crew-indonesia.codex-agent-article-writer.md` | `factory-filming-visiting-crew-indonesia-taste-{neon,codex}.md` |

## Direction (Diaz, 2026-12-10)

1. **Use Neon's structure and pace as the base.** The articles should read as published articles, not blog posts: an opening scene, a paragraph that sets up the problem, sections that each do one job, a list a reader can scan, and an ending that pays off. Diaz's view is that Neon reads like an article and Codex reads like a blog.
2. **Use the original section headings,** not Neon's or Codex's. They are often questions, which makes them easy to read and easy for search engines and language models to pull answers from.
3. **Confident framing is fine; invented facts are not.** A line may frame a confirmed fact with energy. Example: "a 9 am government plenary that would not wait for anyone". A line may not add a number, a reason, an outcome, a piece of kit or a practice that the approved original or a named source does not support.
4. **Cut agency language that a foreign producer would read as a sales pitch.** Examples from Neon: "pops cleanly", "zero margin", "a pretty single-angle venue is a trap", "worth ten paragraphs", "locks a schedule in concrete", "Here is where honest scoping saves headaches", "Enforcement is real".
5. **Titles in sentence case,** using noun phrases where possible.

## Keep from Codex

- DXOMARK: the beach-to-canal moment, used inside Neon's structure. Lead with the skin-tone premise. Neon's opening line, "A lab chart will only tell you so much about how a phone renders a face", is worth keeping.
- UAE: the title "Eight cameras before nine at Raffles Jakarta" is a candidate. Keep the full delivery list from the original: it is the proof of the claim.
- Hon Chuan: open on the 3:21 frame. A candidate title that is a noun phrase: "Cameras from Taiwan, lighting from Indonesia." Keep the briefing section and the production-service link.
- Permits: Codex's practical opening ("Before you put flights on hold…"). Restore the warning that a commissioned brand film can still need the full production permit.

## Claims in Neon that need confirming (ask Diaz or Brian; keep only what they confirm)

- DXOMARK: backgrounds "within walking distance"; "light ratios"; La Riviera gave "stronger depth and cleaner framing"; extra stops absorbed "without dropping any" of the sixteen planned locations; sun-led ordering of the stops.
- UAE: deliveries "closed out on schedule at 9 pm"; "cards went straight from the floor"; "self-contained units"; graphics done "before the panels were even powered on".
- Hon Chuan: why lighting wasn't shipped; "wireless monitoring" and "power" listed in our scope; "different operators mean different gate rules"; the 5:46 shot described as an "interior corridor"; "small enough to thread cleanly between active factory lines".
- Permits (highest risk; any regulatory claim needs a source): "almost every delayed foreign shoot we see gets tripped up…"; "matching serials"; "renting in Jakarta or Bali usually beats shipping"; "tracking gear"; missions asking for extra items on "sensitive subjects"; "three separate locks… never opens the other two" (the idea is useful; "never" needs checking).

## Housekeeping before any version replaces an approved original

- Restore the DXOMARK image crop notes (i42: keep the café voucher sign out of frame or minor; i44: crop out the phone-number billboard). Both rewrites dropped them.
- Restore the Hon Chuan builder layout comment for Ray's Instagram stories (Neon dropped it) and the UAE source-record comment.
- UAE: the original's source note says the paragraph selected in c14 is kept word for word. Confirm which paragraph that is (probably the motion-graphics one); Neon kept it, Codex rewrote it.
- Reset slugs (Codex added `-taste-codex`) and the `draft` flags to match the approved originals.

## Make it stick (craft memory)

Diaz needs this judgment to survive restarts and runtime changes. Record it in `knowledge/EDITORIAL.md` (your file):
- **Voice anchors**, read when drafting (not at startup): the four approved originals; `knowledge/VOICE.md` (moved from `katawarna-web-dev/.agents/voice-diaz.md`, 2026-12-10); the East Java location deck ("the location deck holds a lot of my voice", Diaz, 2026-11-14). The deck is not on `kwf-web-dev`; only `docs/insights/raw/images/272-east-java-recce/_SHOT-LIST.txt` is. Ask Diaz for its location and record it in `knowledge/EVIDENCE-INDEX.md`. Never publish or quote it.
- **The rule and the example:** the Neon/Codex comparison as a before/after: Neon's structure approved, its invented claims rejected, Codex's restraint kept without its blog shape.

## Deliver

Merged drafts in `katawarna-web-dev/docs/insights/drafts/`, as uncommitted files, plus the claims checklist for Diaz. Report to `k2-cd` and `k1-orc` with `hc send`.
