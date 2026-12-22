# Chibi concept sheet turned into a 3D model with a 360-degree turntable

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/chibi-concept-to-3d-turntable

A 2D chibi concept sheet turned into a 3D mesh, shown as a build timelapse and a 360-degree turntable.

| | |
|---|---|
| Model | [GPT-6.3 Astra](../README.md) |
| Category | [3D objects](https://www.evalcases.com/categories/object-3d) |
| Author | [@lkzxst](https://x.com/lkzxst) |
| Original post | 12k views · 210 likes · 21 reposts · 202 bookmarks · 8 replies (as of 2026-12-22) |

## Prompt

```text
Use my uploaded character image in your Python sandbox and directly render a finished 1080x1350 MP4 video ready for X. Do NOT output HTML or local scripts. Build a genuine 3D polygonal mesh engine with Z-buffer depth, sculpted lathe/extrude sub-meshes (layered hair locks, clothes, asymmetric props, curved 2D-to-3D face projection), and a dark Blender 4.3-style viewport top bar with live Verts/Tris counter and top-right Reference PiP:
- 0.0s–5.5s: Symmetric gray clay blockout with translucent X-mirror plane (`Modifier: Mirror [X] ON`) while orbiting 40°
- 5.5s–8.0s: Flash `Mirror Applied -> Asymmetric Pass`, drop symmetry, and snap one-sided props into place
- 8.0s–13.0s: Switch to Toon cel-shading + dark ink outlines for a full 360° turntable
- 13.0s–16.0s: Switch to Wireframe overlay and zoom in for topology inspection
Stream raw RGB frames straight to ffmpeg (-c:v libx264 -crf 18 -pix_fmt yuv420p -movflags +faststart) and inspect 4 sample frames yourself before delivering the MP4.
```

## Output

[![Chibi concept sheet turned into a 3D model with a 360-degree turntable — watch on EvalCases](https://files.evalcases.com/cases/chibi-concept-to-3d-turntable/x-poster-a2817bc3481f.jpg)](https://www.evalcases.com/cases/chibi-concept-to-3d-turntable)

▶ [Watch the video on EvalCases](https://www.evalcases.com/cases/chibi-concept-to-3d-turntable)

**Note:** Via @lkzxst on X.

---
[Original post](https://x.com/lkzxst/status/2132091969241243897) by @lkzxst · added to EvalCases on 2026-12-14 · [View on evalcases.com](https://www.evalcases.com/cases/chibi-concept-to-3d-turntable)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-gpt-6-3-astra-cases/issues/new)._
