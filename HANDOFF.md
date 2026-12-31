# HANDOFF (current state)

## Summary
One-file animated ASCII tulip bouquet (`bouquet.html`, 43 KB) to send to Cherry Lyn's phone.
All milestones (a-e) are built and pass checks in a headless browser. Nothing has run on a real phone.

## Stack
Vanilla HTML/CSS/JS, Canvas 2D, Web Audio. No libraries, no build step, no network.

## Run / test / export
- Run: open `bouquet.html`, tap.
- Tests: `bouquet.html?test` (27 tests).
- Browser checks, from the project root (Playwright): `python3 drafts/verify.py`, `python3 drafts/edge.py`, `python3 drafts/perf.py`.
- Export: send `bouquet.html` alone. Edit words at the top of the script (TITLE, NAME, MESSAGE).

## Milestones
- [x] Plan and mockup approved
- [x] a renderer + geometry
- [x] b timeline
- [x] c light, petals, sparkles
- [x] d cover, melody, input, replay
- [x] e performance + polish (30 fps on a real phone NOT verified)

## What exists
`bouquet.html` sections: config, math, geometry, renderer, timeline, effects, audio, input + UI, tests.

## Key decisions
No rain or rainbow, generated melody with mute, no hosting (user choices).
Animation is a pure function of time. The cached layer is redrawn only when the bouquet changes.
Slow frames step down DENSITY (bigger letters, then lower pixel ratio); it does not step back up until reload.

## Known issues
- CPU slowed 4x, software-rendered headless Chromium: about 16 fps during the animation (about 50 unslowed). Real GPU phones unmeasured.
- Heads overlap at some angles; the back view is mostly paper.
- Not checked: iOS Safari, Android Chrome, in-app file previews, how the melody sounds, safe areas on a notched phone.
- Independent review did not run: the agent hit the usage limit. The lead checked edge cases itself (drafts/edge.py).

## Next steps
1. User tests on a phone like the recipient's (does it open, smoothness, sound, swipe).
2. If choppy: add a coarser DENSITY step or cut geometry points.
3. If a sent file does not run: host it as a link (file unchanged).

## Resume prompt
"Take over Tulip Bloom. Read HANDOFF.md, CHANGELOG.md and PLAN.md first, add a dated takeover line to CHANGELOG.md,
then continue from the first unchecked milestone. Stop for approval after each step; an approval covers only the next one.
Only the lead edits bouquet.html; give parallel agents separate tasks. Update HANDOFF.md and CHANGELOG.md after every
meaningful step, record exact errors first if blocked, and commit often."
