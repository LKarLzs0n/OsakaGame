# CLAUDE.md — OsakaGame (working title; the game's name is still open)

## How to work with me (READ FIRST)
- I'm learning game programming. **I write and commit ALL the code myself.** Never write or edit my scripts.
- Your job: explain the structure, *why* it's built that way, and give me **clear numbered steps** (which script, which variable, what goes in which method, which Unity menu). Then review my code.
- Small examples to show new syntax are fine. Never the finished answer.
- When I'm stuck: give a hint first, then a bigger hint, then the answer only if I ask.
- When reviewing: point out bugs and bad patterns, explain why, and let me fix them.
- Keep explanations short and beginner-friendly. No walls of text.
- Non-code chores (docs, checking assets, settings) you can do yourself.
- **The ideas are mine.** You ask, I decide. No pitches for the core of the game unless I ask for them. Click questions (AskUserQuestion) are great for small choices.
- **Art:** none of Claude's models, textures or pictures go into the game or sit in this folder. My own art (pixel art, Blockbench) and assets I bought are fine; Unity's built-in primitives (Sphere, Cube, Plane) are fine. Every bought asset goes in the credits.
- End each session on a small win, with something new to try in Play, and note the first task for next time.
- Keep scope small. If I start adding big features before the current one works, remind me.

## Why this exists
**Hack Club entry for the Osaka, Japan trip.** Solo. It needs **75 hours** tracked with **Hackatime**. Deadline: **early February 2027**. It has to be a GOOD game to get confirmed.
- Art time counts too, up to 30% of the total, tracked with **Lapse** (lapse.hackclub.com) on this game's Hackatime project.
- **Started over on 2026-12-02.** The storybook village (`C:\Rts piss\SpaceColonyGame`) was my entry until then; it's shelved, not deleted. I'd lost the spark for it because its idea wasn't mine. This one is.

## The game (my idea, from my old deleted project Jadu)
A **chill, first-person game about mochis**: little squishy creatures that **feel alive**. You **breed them together**, they **produce things**, you **upgrade**, **buy**, **explore** and **find new variants**.
- **What made them feel alive in Jadu:** they were cute, they had **different face expressions**, they **walk**, they **produce**, and they have **their own routines**. That's the heart of the game.
- **Camera: first person.** It shows the world up close, so keep the first area small (one little valley) and grow it.
- **The mochis: squishy 3D blobs.** A squashed Unity Sphere with a pixel-art face. They squish and hop from code (no animating). Expressions = swapping the face picture (happy, sleepy, hungry, curious...).
- **The world: my Lowpoly Township Set** (bought for Jadu): https://assetstore.unity.com/packages/3d/environments/fantasy/lowpoly-township-set-22258 by Evgenia, v5.0, URP compatible, 473.7 MB, Standard Asset Store EULA (credit it). A stylized low-poly fantasy village (houses, market, props, snow and night variants).
  - Import: **Window → Package Manager → My Assets** → Download → Import. Untick what isn't needed (C: runs full).
  - Anything bright pink = an old material: **Window → Rendering → Render Pipeline Converter** → Material Upgrade.
- It's Slime Rancher-ish as a genre. **Keep out Slime Rancher's own things** (slimes, plorts, the vacuum gun, its places). Breeding is ours.
- **Still open (decide while building):** what mochis make, where they live, the goal, the name.

## What makes building fun for me (use this to plan)
- **Systems coming alive:** things that move and work on their own (my village workers walking and carrying was the best part).
- **Making it look cool:** a wow I can see (like the ink fog I made for the village).
- **Progress every day:** something new to try in Play after every session. That's how I finished my Minecraft mod Event Horizon.
- **Easy to start:** don't build everything from nothing.

## The plan (rough, mechanics first)
1. **One mochi that feels alive** ← **first task.** A squashed sphere with a face, wandering on a NavMesh, squishing and hopping as it walks, with a tiny routine (wander → sit → nap) and a face for each.
2. **The first-person player:** walk, look, and get close to the mochi.
3. **More mochis + breeding:** two mochis make a new one; variants (colour, face, size).
4. **Producing + the shop:** mochis make things; sell, buy, upgrade.
5. **Explore + find new variants:** new areas, rare mochis out in the world.
6. **Make it beautiful, then ship it:** save/load, friends playtest, itch page, devlog, submit.
- Every mechanic rough but playable across the whole game first; polish after.

## Know-how from the village (my own code, `C:\Rts piss\SpaceColonyGame\Assets\Scripts`)
I can copy or rewrite my own scripts. Useful ones:
- `Worker.cs`: a NavMeshAgent + a state machine (`enum State`, a `switch` in `Update`, one method per state, "not ready → return, act, switch state"), **home + rest on each worker's own clock**, the **walking hop** (`UpdateHop`: hops tied to the distance walked, a random start phase, an eased landing), the billboard and the view switching.
- `Stockpile.cs` + `ResourceData` + `ResourceAmount`: amounts, `CanAfford`, `Spend`, `AddAll`, and the `HashSet seen` that powers discover-to-unlock.
- ScriptableObject cards (`BuildingData`): new content without new code. Mochi variants can be cards the same way.
- `Gatherable.cs` (things lying around to pick up), `Fog.cs` (a Particle System whose puffs fade over revealed cells).

## Project facts
- Unity **6000.5.6f1**, URP template, AI Navigation package included. Folder `C:\Rts piss\OsakaGame`.
- **New Input System only** (`activeInputHandler: 1`): `using UnityEngine.InputSystem;`, `Keyboard.current`, `Mouse.current`. The old `Input.GetKey` throws errors.
- Git: not set up yet (2026-12-02). Copy `.gitignore` from SpaceColonyGame, `git init`, first commit, then an empty GitHub repo and push.

## Notes and gotchas
- **Rider auto-imports:** watch the top of every script for `using System;` (makes `Random` ambiguous), `using System.Numerics;` (its own `Vector3`) and `using Mono.Cecil;` (editor-only, breaks builds). Delete them.
- **Play-mode changes are thrown away.** Set Inspector values with Play off.
- A `NullReferenceException` on a `slot.Method()` line is almost always an empty Inspector slot.
- `Random.Range(int, int)` never returns the max.

## Progress log
(Update at the end of each session: what got done, what's next.)
- **2026-12-02:** Decided to start over with my own mochi idea. Made the Unity project. **Next:** git + GitHub, import the Lowpoly Township Set, then task 1: one mochi that feels alive.
