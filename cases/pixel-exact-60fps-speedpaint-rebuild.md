# Pixel-Exact 60fps Speedpaint Rebuild

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/pixel-exact-60fps-speedpaint-rebuild

A static illustration is reverse-engineered into a 60fps speedpaint that lands pixel-exact on the original.

| | |
|---|---|
| Model | [GPT-6.3 Astra](../README.md) |
| Category | [Animation & video](https://www.evalcases.com/categories/animation-music) |
| Author | [@lkzxst](https://x.com/lkzxst) |
| Original post | 77k views · 593 likes · 32 reposts · 489 bookmarks · 28 replies (as of 2026-12-17) |

## Prompt

```text
Do NOT generate a new image. Use my uploaded anime illustration as the exact, pixel-perfect final artwork, and programmatically create a 40-second, 60fps MP4 digital painting timelapse (speedpaint) video showing a realistic human artist drawing this exact illustration from scratch.

Visual Workspace & Camera Behavior:
- Render the white canvas floating inside a light-gray digital painting workspace background with a subtle canvas border shadow so transformations are visible.
- Simulate organic artist viewport habits using smooth ease-in-out 2D transforms (hold each view 1.5-3s): zoom in (180%-230%) and rotate (+15° to -20°) on detailed areas (face, hair, hands, folds); zoom out (90%-120%) for broad posture sketching and flat fills.
- Include two brief (~0.5s) horizontal canvas flips right after finishing lineart and mid-coloring to mimic checking anatomy balance.

Layer Pipeline (No linear top-to-bottom wipes):
1. Blue Pencil Sketch (0s-6s): Rough light-blue construction guidelines, head crosshairs, joint circles, and posture skeleton.
2. Clean Lineart (6s-18s): Lower blue sketch opacity to 25%. Draw extracted dark lineart progressively by anatomical region, then toggle OFF the blue sketch layer.
3. Flat Base Colors (18s-30s): Lock clean lineart on top (Multiply blend) so colors never cover lines. Brush-fill segmented color regions sequentially.
4. Shading & Accents (30s-38s): Paint multiply shadows, blush, and background/text accents last.
5. Final Hold (38s-40s): Smoothly reset rotation to 0° and zoom to 100%, holding on the exact original uploaded image for 2s.
```

## Output

[![Pixel-Exact 60fps Speedpaint Rebuild — watch on EvalCases](https://files.evalcases.com/cases/pixel-exact-60fps-speedpaint-rebuild/x-poster-860572351e4b.jpg)](https://www.evalcases.com/cases/pixel-exact-60fps-speedpaint-rebuild)

▶ [Watch the video on EvalCases](https://www.evalcases.com/cases/pixel-exact-60fps-speedpaint-rebuild)

---
[Original post](https://x.com/lkzxst/status/2131732711031402751) by @lkzxst · added to EvalCases on 2026-12-13 · [View on evalcases.com](https://www.evalcases.com/cases/pixel-exact-60fps-speedpaint-rebuild)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-gpt-6-3-astra-cases/issues/new)._
