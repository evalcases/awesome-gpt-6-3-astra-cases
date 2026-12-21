# Drivable Snowy Mountain Pass

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/drivable-snowy-mountain-pass

A drivable snowy mountain pass with a salmon SUV and teardrop trailer is built in Three.js.

| | |
|---|---|
| Model | [GPT-6.3 Astra](../README.md) |
| Category | [3D worlds](https://www.evalcases.com/categories/world-3d) |
| Author | [@prasenx](https://x.com/prasenx) |
| Original post | 33k views · 453 likes · 22 reposts · 343 bookmarks · 32 replies (as of 2026-12-21) |

## Prompt

```text
Build a photoreal, drivable browser scene in three.js: an old off-road jeep towing a small camping trailer up a winding snowy mountain pass road at golden hour.

End state (the goal is met only when ALL are true):
- Runs from `npm run dev`, 60 fps on an RTX 4060 at 1080p, no console errors.
- The jeep drives with WASD/arrows: real suspension bounce, wheels steer and spin, the trailer follows on a hitch and swings on turns. Chase camera, plus C to cycle to a hood cam.
- The road climbs about 2 km of switchbacks between snow-covered peaks, pines, rock walls, guard rails, packed snow and tyre tracks on the road. Low sun, long shadows, warm light on peaks, cold blue shade.
- Snow kicks up from the tyres, exhaust in the cold air, engine sound that follows the throttle.
- A 60-75 s cinematic recording at 1080p60 in `media/` (frame 0 already a strong shot, no black start).

Method:
1. Use the world-taste skill. Download real reference photos (mountain pass roads in snow, old jeeps, camping trailers, golden-hour alpine light) into `refs/` before building.
2. After each major pass, take screenshots from 6 fixed viewpoints into `checks/round-N/`.
3. Critic: a separate pass (a sub-agent if you can, otherwise a fresh review with no memory of the code) compares each screenshot against the reference photos and lists what reads fake, as MAJOR or minor. It does not edit code.
4. Fix every MAJOR, then repeat. Stop when the critic finds 0 MAJOR issues or after 6 rounds, whichever comes first.
5. Write README.md and PROMPT.md (this goal, verbatim). Commit with the repo's local git config. Do not push.

Write progress to PROGRESS.md after each round so the work can resume if the PC shuts down.
```

## Output

[![Drivable Snowy Mountain Pass — watch on EvalCases](https://files.evalcases.com/cases/drivable-snowy-mountain-pass/x-poster-231bb45014ad.jpg)](https://www.evalcases.com/cases/drivable-snowy-mountain-pass)

▶ [Watch the video on EvalCases](https://www.evalcases.com/cases/drivable-snowy-mountain-pass)

---
[Original post](https://x.com/prasenx/status/2131745326801498354) by @prasenx · added to EvalCases on 2026-12-13 · [View on evalcases.com](https://www.evalcases.com/cases/drivable-snowy-mountain-pass)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-gpt-6-3-astra-cases/issues/new)._
