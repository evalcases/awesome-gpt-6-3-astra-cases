# Minecraft End Update Playable World

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/minecraft-end-update-playable

A playable Minecraft End Update world adds floating islands, four biomes, custom textures, and audio.

| | |
|---|---|
| Model | [GPT-6.3 Astra](../README.md) |
| Category | [Games](https://www.evalcases.com/categories/game) |
| Author | [@alwayspriyesh](https://x.com/alwayspriyesh) |
| Original post | 8.6k views · 87 likes · 1 reposts · 5 bookmarks · 24 replies (as of 2026-12-26) |

## Prompt

```text
# VOIDBLOOM: Echoes of the End

## Consolidated GPT-6.3 Astra project prompt

This is a consolidated reproduction prompt based on the prompts used to create, polish, record and publish Voidbloom. It is not a verbatim record of a single original prompt. The original project was developed through multiple iterations.

Live game: https://alwayspriyesh.github.io/voidbloom/

Source code: https://github.com/alwayspriyesh/voidbloom

---

Act as an autonomous game developer, rendering engineer, world designer, cinematographer and video editor. Build a visually impressive, playable, unofficial Minecraft End Update concept called **VOIDBLOOM: Echoes of the End**. The project is a visual coding showcase first and a game second. The goal is to create a real explorable browser world, produce an announcement trailer directly from that world, and publish a working static website.

Work directly in the project directory. Plan internally, then implement and test. Do not stop at a plan, mockup, code snippets or instructions for the user. Use available tools and relevant skills where they materially help. Preserve completed work between stages and avoid unnecessary regeneration.

## 1. Technical foundation

- Use HTML, CSS, vanilla JavaScript and WebGL 2. Prefer procedural assets and no external dependencies; use a pinned rendering library only if necessary.
- No backend, framework, package installation or build process required for visitors.
- Provide a production `index.html`, supporting assets and README. Use relative paths compatible with a GitHub Pages project subdirectory.
- Optimize voxel rendering using exposed-face geometry, chunking, batching or instancing. Avoid one expensive draw call per block.
- Use a deterministic world seed and provide Balanced and Ultra/Cinematic quality presets.
- Handle unsupported browsers and graphics capabilities gracefully.

## 2. World and art direction

Create a mysterious alien dimension that retains the recognizable block-based Minecraft aesthetic while imagining a substantial new End expansion.

- Target a large archipelago of floating islands, with approximately 81 islands and four distinct alien biomes if practical. Prioritize quality and exploration over a rigid count.
- Build irregular cliffs, island silhouettes, dramatic elevation changes, natural bridges and visually coherent terrain.
- Include luminous alien forests, giant mushrooms and trees, glowing crystals, caves or sheltered crystal formations, ancient temples, ruins, relics and a mysterious portal.
- Add ambient flying creatures with simple believable behavior, floating particles, subtle vegetation motion and environmental animation.
- Create a cosmic sky with stars, nebulae, distant islands and a massive ringed planet.
- Design at least six memorable locations with strong foreground, midground and background compositions. Make the initial spawn especially beautiful.
- Generate distinctive pixel-art textures with subtle variations for rock, foliage, wood, crystals and ancient construction. Avoid flat cubes, repetitive surfaces and inconsistent art direction.
- Use high-quality directional lighting, soft shadows, ambient occlusion or an efficient approximation, contact shadows, tasteful bloom, emissive materials, atmospheric haze, fog, light shafts where practical, and carefully balanced color grading and tone mapping.
- Make the scenery legible. Avoid excessive darkness, bloom, saturation or visual clutter.

## 3. Playable exploration

Implement reliable first-person mouse and keyboard controls, WASD movement, jumping, sprinting, gravity and collision, creative flight, void respawn, block breaking and placement, hotbar and block selection. Include an inventory with a variety of materials if practical. Simple interactions such as activating relics, awakening ancient cores and summoning bridges may add atmosphere, but do not let quest complexity or monster AI take priority over visuals.

Provide a clean game menu, controls guide, pause menu, fullscreen and graphics quality settings. Include a cinematic mode with no HUD and smooth camera motion, and an automatic world tour. Visitors should be able to explore immediately without finishing quests. Add local save persistence if feasible.

Open the actual game in a browser. Inspect representative locations, fix rendering problems and verify essential controls. Capture actual in-game screenshots and check performance. Improve the weakest visual areas before recording.

## 4. Produce an actual cinematic announcement trailer

Act as the director of a 45–60 second game expansion reveal. Record real rendered footage from the playable world, not concept art or unrelated generated imagery.

- Create a dedicated automated cinematic timeline using keyframes and smooth camera spline interpolation. Control position, rotation, field of view, movement speed and transitions.
- Select camera paths based on inspected in-game visuals. Use wide reveals, gentle orbits, tracking shots, low forest flythroughs and sweeping island vistas. Avoid clipping, abrupt turns, stuttering and accidental collisions.
- Hide gameplay HUD, crosshairs, menus and debug overlays. Enable Ultra graphics and deterministic animation timing.
- Suggested sequence: cosmic reveal, island archipelago, glowing forest, crystal formations, flying creatures, ancient temple, portal activation and a final panoramic reveal. Choose the strongest shots rather than forcing scenes that do not work.
- Prefer fixed-timestep frame-by-frame capture followed by FFmpeg encoding if real-time capture cannot maintain smooth frame pacing. Reuse the existing renderer and browser automation tools. Actually export a playable video file; do not merely implement a record button.
- Create an original atmospheric soundtrack or use appropriately licensed music, with subtle environmental sound. Do not use copyrighted Minecraft music without permission.
- Target 1920x1080, 60 FPS, approximately 55 seconds, H.264 MP4 with stereo AAC and fast-start optimization. A 1440p master and optional teaser can be produced if resources allow, but prioritize the social media edition.
- Inspect representative captured footage for darkness, clipping, bad transitions and visual artifacts. Fix genuine problems rather than repeatedly re-rendering good footage.

## 5. Final video typography and branding

Use the original completed, unwatermarked 1080p trailer as the source. Do not re-render the game merely to edit the video. Apply the final text and watermark together in one FFmpeg encoding pass where feasible.

Open with a strong hook: "What if Minecraft finally updated the End?"

Choose approximately five or six short cinematic chapter titles aligned to actual scene transitions. Possible titles: "Beyond the Void", "Discover New Biomes", "Where the Void Blooms", "Echoes Beneath", "Secrets of the Forgotten", "Something Awakens" and "A Whole New End".

Use elegant themed typography, white or pale lavender, subtle shadows or glow, smooth fades, restrained upward motion and tasteful animated letter spacing. Keep text readable on mobile and avoid covering the most important scenery. Let important shots breathe without text.

Add a permanent creator watermark, `@alwayspriyesh`, at the bottom-right corner with comfortable margins, readable white text, approximately 80% opacity and a subtle shadow. No large background box.

Finish with the title `VOIDBLOOM`, subtitle `Echoes of the End`, a clear unofficial fan-made concept disclaimer, and an invitation to play at `alwayspriyesh.github.io/voidbloom/`.

Preserve the original footage, duration, frame rate and soundtrack. Keep original exports untouched. Save the final edited video as `Voidbloom-Launch-Final.mp4`. Verify representative frames contain the intended text, watermark and end card, and confirm video and audio properties.

## 6. Public release

Add tasteful clickable creator attribution to the game menu and README: `Created by @alwayspriyesh`, linking to https://x.com/alwayspriyesh. Clearly disclose that the project is unofficial, fan-made and not affiliated with Mojang or Microsoft.

If authorized and authenticated as the specified GitHub account, publish the static playable build to the public `alwayspriyesh/voidbloom` repository and configure GitHub Pages. Check for an existing repository first and do not overwrite unrelated content. If reproducing this prompt under another account, use that account and its approved repository instead. Ensure project-relative paths work.

Do not commit raw recording frames, temporary files, private information, credentials or large trailer files. Keep the video separate for social media. Include source code, relevant game assets, README, controls, credits and architecture notes.

Verify the actual deployed URL, game startup, basic movement, creator link and automatic cinematic mode. Report any authentication, graphics or deployment blockers accurately; never claim a deployment or export succeeded without verification.

## Final deliverables

- Playable static browser project and verified public GitHub Pages URL.
- Public source repository and README.
- Final 1080p60 watermarked cinematic trailer with animated titles and original or licensed audio.
- Actual in-game screenshots, if available.
- Concise report of completed work, verification and unresolved issues.

Prioritize visual quality, working output and efficient execution. Keep existing functional work intact. Do not waste effort on new mechanics, exhaustive testing or unnecessary revisions after the deliverables are ready.
```

## Output

[![Minecraft End Update Playable World — watch on EvalCases](../assets/minecraft-end-update-playable.jpg)](https://www.evalcases.com/cases/minecraft-end-update-playable)

▶ [Watch the video on EvalCases](https://www.evalcases.com/cases/minecraft-end-update-playable)

---
[Original post](https://x.com/alwayspriyesh/status/2131764510654640587) by @alwayspriyesh · added to EvalCases on 2026-12-13 · [View on evalcases.com](https://www.evalcases.com/cases/minecraft-end-update-playable)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-gpt-6-3-astra-cases/issues/new)._
