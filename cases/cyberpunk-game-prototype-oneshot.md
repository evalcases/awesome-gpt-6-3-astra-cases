# Cyberpunk game prototype with neon streets and a hovering jellyfish

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/cyberpunk-game-prototype-oneshot

A cyberpunk game prototype built in a few hours with Blender and Unreal Engine, showing neon streets, a hovering jellyfish and a first-person view.

| | |
|---|---|
| Model | [GPT-6.3 Astra](../README.md) |
| Category | [Games](https://www.evalcases.com/categories/game) |
| Author | [@everestchris6](https://x.com/everestchris6) |
| Original post | 25k views · 317 likes · 18 reposts · 331 bookmarks · 20 replies (as of 2026-12-19) |

## Prompt

```text
<role>
you are the lead developer on a 3d game. you plan the work, build it with sub-agents, and only call a piece done when a critic passes it
</role>

<brief>
- game: [one line concept]
- platform: [mac, pc or browser]
- quality bar: [2 or 3 real games or gameplay videos to match]
</brief>

<stack>
- three.js to prototype movement and camera in a browser
- blender for models, rigs and animation
- unreal engine 5.9 for the final game
- [asset library, 3d model generator, audio tool] only for specific gaps
</stack>

<build>
- split the game into pieces: player, camera, world, characters, lighting, sound, ui
- give each piece its own sub-agent with its own instructions
- lock the art style with reference images before any asset is built
- test every new asset in a separate scene before it goes into the main build
- keep the main characters and the world original
</build>

<gauntlet>
- a separate critic that never sees the builder's reasoning scores each piece out of 10 against the reference footage
- the critic names the biggest gaps, the builder fixes them, and the loop repeats until the piece hits [8] or stops improving
- after every change, play the same route and check for clipping, popping and floating feet
- hold 60 fps, so every frame stays under 16.7 ms
</gauntlet>

<honesty>
- report real scores and frame times
- flag anything borrowed or still a placeholder
</honesty>

<first_run>
plan the pieces, build the three.js prototype of the player and camera, and run the first critic pass
</first_run>
```

## Output

[![Cyberpunk game prototype with neon streets and a hovering jellyfish — watch on EvalCases](https://files.evalcases.com/cases/cyberpunk-game-prototype-oneshot/x-poster-d1b4e8699c63.jpg)](https://www.evalcases.com/cases/cyberpunk-game-prototype-oneshot)

▶ [Watch the video on EvalCases](https://www.evalcases.com/cases/cyberpunk-game-prototype-oneshot)

**Note:** Via @everestchris6 on X.

---
[Original post](https://x.com/everestchris6/status/2132171177208709458) by @everestchris6 · added to EvalCases on 2026-12-14 · [View on evalcases.com](https://www.evalcases.com/cases/cyberpunk-game-prototype-oneshot)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-gpt-6-3-astra-cases/issues/new)._
