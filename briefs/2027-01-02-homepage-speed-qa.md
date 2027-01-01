# QA: homepage after the speed work (k9-qa)

From k1-orc, on Diaz's go, 2027-01-02. **Check and report only: no edits, no commits, no publish** in the website repo.

**What changed** (k1-orc built it, so please do not take my word for any of it): website `/home/kwf-admin/katawarna-web-dev`, uncommitted, preview http://10.0.1.110:4200/. Background: `knowledge/homepage-video-recipe.md`. Compare with the version before: `ref/backups/hero-speed-20270102/` (sources and built files). The tree also holds kw-001, which you already checked; judge only the speed work, but say so if it broke something in kw-001.

**Check, in both versions** (`?lite=0` full, `?lite=1` light):
1. **Look and movement:** headline, glows, haze, video panel, light and dark theme, against the old version. Intended differences: no glow patches over the film, the small "In Indonesian" note fades earlier, the headline no longer jumps as it starts to leave, and the light version has no shrinking panel.
2. **Sizes:** 1920, 1440, 1024, 768, 390 and a sideways phone. Resize across 1024 px. Sharp screens (scale 2).
3. **Showreel:** starts from the button and from the Showreel link, shows the whole picture, can be stopped by mouse, keyboard and touch, stops on scroll, and the loop comes back. In the light version, is there a clear way to stop it?
4. **Page loop at rest:** wait 3 s, then scroll, click a menu link, use Tab, switch theme, open and close a gallery film, leave the tab and come back. Nothing may freeze, jump or show two headlines.
5. **Keyboard and screen reader:** focus order, visible focus, nothing focusable while invisible, reduced motion respected.
6. **Gallery pictures:** homepage and http://10.0.1.110:4200/work/, right picture on each card, sharp enough, none missing.
7. **Light-version detection** (`site/home/src/lite.js`): could a normal computer or phone get it by mistake?
8. **Code review** of `site/home/src/{main,dom,scene3d,lite,work}.js`, `style.css`, `tools/home/make-thumbs.mjs`, `site/layouts/work/list.html`: real bugs only.
9. **No page errors** and the Hugo build passes. Build to a temporary folder outside the repo.

**Limits:** this box has no graphics card, so speed on a normal computer cannot be proven here; say so. Run speed tests one at a time. Stop only browsers you started. Keep the shared `chrome-agents` tab that Diaz has open as it is.

**Report:** `reports/2027-01-02-homepage-speed-qa.md`: PASS or FAIL first, then findings by severity, each with how to reproduce it. Commit only that report, by name. Then `hc send k1-orc "<verdict in two or three lines>"`. Same if you get stuck.

## Recheck (added after the first verdict)
k1-orc fixed findings 1 to 4; finding 5 stays as it is. Backup from before the fixes: website `ref/backups/hero-speed-20270102/round4/`. Recheck **only** this, same limits as above:
1. Showreel: Play and Stop by mouse, touch, keyboard and Escape, both versions, desktop and 390. Focus goes to Stop on start; in the light version it returns to Play showreel on stop. Stop is a cross, top right.
2. The fix lets clicks through the empty `#app`/`#page`. Does everything else still take clicks: menu, gallery, contact form, footer, contact bar? Does anything hidden now take clicks?
3. Phone glows against the old version, both themes, top of page and further down.
4. The 1280 pictures on the homepage and `/work/`; no page errors; fresh Hugo build passes.
Add a "Recheck" section to the same report with PASS or FAIL first, commit only that file, and reply to k1-orc.
