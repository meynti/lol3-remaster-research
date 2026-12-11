# Lands of Lore III visual remaster research

**Unofficial fan research. There is no playable remaster release.** We want to see whether Lands of Lore III can be visually modernized while retaining its original controls, collision, combat, scripts, inventory and atmosphere. We are looking for people who have built replacement renderers or used AI-assisted workflows to remaster older games. No graphics API, renderer or engine is required. Ray tracing and DLSS are optional; the result matters more than the technology.

> **Can you help?** How would you make one connected section of Lands of Lore III look substantially better while keeping it playable and faithful to the original? Our most promising experiments so far used Glide hooks, but Glide is not a requirement. A different graphics backend, a replacement renderer, a compatibility layer such as Remix, an engine hybrid or a proven reimplementation approach are all welcome. Show us a comparable project or explain what your approach would reuse, what it would replace, and what would be the first convincing in-game result. [Open a GitHub issue](https://github.com/meynti/lol3-remaster-research/issues/new) to suggest a path. No private contact details or game files are needed.

[Visual evidence](#visual-evidence) · [Gameplay research](#reverse-engineering-the-original-gameplay) · [What we tried](#experiment-history-what-we-already-tried) · [Detailed questions](#what-we-would-like-help-with)

## Where we are

We can extract the layout of all 18 maps, run the original game through a custom Glide-to-OpenGL wrapper, and inspect some of the original engine's drawing calls. We have also driven a separate Unreal view from the running game. None of those paths has yet produced a complete section that is both substantially better looking and accepted as playable. Three things are independent: understanding the original game, making a reliable graphics replacement, and creating art that actually fits the original.

| Approach | What we demonstrated | Why we did not scale it up |
| --- | --- | --- |
| Native Unreal reconstruction | Map imports, data readers and early playable experiments; later reports describe importing original lighting into this rebuild. | Geometry exports and function descriptions do not implement gameplay. Inventory, collision, transitions and scene fidelity were not validated end to end. |
| Original game with an Unreal view | The original remains responsible for gameplay. Camera data, selected web states, creature state and some pickups reached Unreal; one early route followed the original during play. | Showing a creature or pickup correctly, including animation, draw order, occlusion and UI, still required separate presentation logic. Some captures also used the wrong visual baseline. A good frame rate did not fix that. |
| Glide-to-OpenGL wrapper | Higher render resolution, filtering and replacement textures; instrumentation for world and sprite drawing while the original still runs. | Larger textures did not repair the lighting or add spatial detail. Broad brightness changes washed out the atmosphere. Stability across the full game has not been verified. |
| Isolated renderer experiments | One wall could receive a replacement material while its original lighting pass remained. In a separate experiment, genuine bevelled stone geometry rendered around one courtyard opening while the original route remained traversable. | The wall's gain was subtle at original brightness, and it lost part of the painted design. The portal changed the silhouette and partly obscured a wooden post. Neither demonstrated a reusable workflow for a whole area. |

## Visual evidence

These are screenshots of separate experiments, **not** release screenshots or proof of a playable remaster. No desktop or terminal output is included.

### 1. Forest, Unreal hybrid: visual prototype with incomplete presentation

![Cropped in-game view of the Unreal hybrid forest prototype, with lit foliage, a spider and placeholder HUD elements](evidence-unreal-hybrid-forest.jpg)

The forest has more depth and different foliage and shadows in this view. The original process still ran the gameplay. The Unreal view had incomplete presentation, including placeholder item icons and weapon graphics; a screenshot does not establish a correct inventory, animation sequence or playable route. This is a crop of the Unreal game view only, not a GOG comparison.

### 2. Cave material test: original lighting, modest visual gain

![Three columns: untouched GOG reference, lab baseline A, lab material replacement B](evidence-cave-material-comparison.jpg)

**Left:** unmodified GOG reference. **Middle:** laboratory mode A. **Right:** laboratory mode B, with one wall's material changed and the lighting pass retained. The change is subtle at the original brightness; the original painted details were not fully preserved. The middle panel is a wrapper baseline, not the unmodified GOG game.

### 3. Courtyard doorway: real depth, imperfect occlusion

![Two oblique views: laboratory baseline A and prototype B with protruding stones around the doorway](evidence-courtyard-geometry-comparison.jpg)

**Left:** original doorway as drawn in laboratory mode A. **Right:** added 3D stonework in mode B. The stone depth is visible, but the left edge intrudes on the wooden post and the frame silhouette no longer matches. Movement through this opening worked in a limited test; occlusion against nearby characters was not verified.

## Reverse engineering the original gameplay

This was a separate, substantial research effort, not just level extraction or a graphics proof of concept. The internal audit records **5,092 of 5,092 routines catalogued and described** in the analysed executable, with **15 runtime questions still open** at that checkpoint. The resulting reference covers how the original stores and processes objects, creatures, spells and level events.

- **Game data:** Geometry and level-event data for 18 maps, 343 item definitions, 222 creature types and 85 spell definitions were catalogued. The inventory also lists 12,739 text entries, 6,778 named sounds and 11,535 creature images. These are counts from the research inventory, not downloadable assets.
- **State and scripts:** We traced routines and data used for item placement and pickup, inventory slots, scripted triggers, doors and webs, movement and collision, creature behavior and animation state. Some of these are source-analysis findings only; we did not verify every path in a running game.
- **Runtime checks:** Selected tests connected the original's web state and creature state to a second view, and later matched a living creature's record to its actual sprite submissions. The original, not Unreal, was deciding the gameplay outcomes. These experiments taught us where a gameplay-state feed is insufficient to reconstruct what the original draws.

**What “catalogued” means here:** We have a map of the executable and extensive behavior notes. We do not have the original source code, a fully verified specification, or a replacement engine that implements all of that behavior. The value of the work is that future contributors can start from specific subsystems and verified observations rather than rediscovering the game from scratch.

## What is reusable

- **Level and data readers.** We have geometry exports for all 18 maps, plus readers or notes for object placement, creature data, triggers and scripts, textures, lightmaps, text and audio. These are engineering inputs, not evidence that all 18 maps run outside the original engine. We used the public [Lands of Lore III research repository](https://github.com/KForestland/Lands-of-lore-3-re) as a reference. This project is independent.
- **Pre-projection hooks.** We have working instrumentation at selected wall, floor/ceiling, slope and sprite drawing paths. For some draw classes we can identify world-space vertices or a sprite anchor, source texture information, camera state and draw order. Unclipped surfaces were easier to match than surfaces cut by portals. These hooks are not a complete frame capture.
- **Static surface matching.** A limited check matched 42 of 44 wall calls in the starting area (QWOD0) and 48 of 50 in a separate courtyard capture (BUPP1), using corner coordinates together with texture information. Floors and ceilings also matched in sampled records, but some surfaces at water height were ambiguous. This is not a total for either map. Texture pointers required resolving their base in each session; they are not permanent asset IDs. We have not demonstrated a persistent, end-to-end mapping from an authored edit back to every visible original surface.
- **A living creature matched to a draw call.** In two sampled frames the spider's entity record matched its sprite submission, and the submitted texture key changed. The spider was not discernible in the final screenshots: the camera angle may have contributed, and the exact cause is unverified. A recorded draw call with triangles therefore cannot be treated as proof the sprite contributed visible pixels. The method is not yet demonstrated across creature types.
- **Material and lighting can be inspected separately on sampled world surfaces.** Captures show separate lighting and texture passes on those surfaces, with very low-resolution lightmaps. We verified that the wrapper could actually use a 2048-pixel replacement at close range. Symptoms remained: detail flattened in dark areas, seams and bands remained, and a material that looked appropriate in isolation could look wrong in the scene. We do not assume one blending formula covers every draw path.

### Where we are stuck

1. **A stable path from map data to the live frame.** We need to distinguish original surfaces, both of their passes, and geometry submitted by a dynamic object. The obvious corner-and-texture match has exceptions around portals, water and duplicated or transformed surfaces. We want an editable identity tied to source data, not a rule collected by hand for every wall.
2. **Scene lighting that stays faithful.** The original lightmaps carry much of the scene's character. Simply brightening shadows weakens that character, while swapping materials alone can leave a muddy image. Global mood, seams between adjacent surfaces and legibility in motion need to be treated together. The original lighting import reported in the standalone Unreal rebuild is a reference, not a demonstrated solution in the hybrid or the wrapper.
3. **Correct ordering with the original effects.** Static replacements must coexist with original sprites, transparency, webs, water, particles and the HUD. Adding geometry at the end of the frame let some new stone edges cover original elements. We have not established the safe insertion point or a general equivalent for the original visibility rules.
4. **Art that works across a complete scene.** Flat scenery sometimes represents real silhouettes, architectural features or distant layers. A generic PBR texture or detail pass will not give these depth. Asset preparation has to preserve the original shapes, pattern placement and atmosphere while improving the surfaces and silhouettes where it matters. We tried isolated upgrades; that did not produce a coherent region.
5. **Whole-route verification.** The unmodified original is the reference, not an already modified wrapper with a new gamma curve or wider field of view. We have technical captures and partial gameplay checks, but no accepted continuous A/B run through a visibly improved section. A minimal-wrapper run completed the relevant interaction without reproducing an input crash seen in one hybrid configuration; the cause and general stability were not established.

## Experiment history: what we already tried

- **Native reconstruction:** Imported extracted maps into Unreal and tried rebuilding the starter route and a Gladstone arrival. Early runs exposed leaks, disconnected surfaces, collision and water problems. Some originally dark maps reportedly became visible after importing original lighting, but the older screenshots cannot tell us whether geometry defects were fixed. A report titled as though Gladstone was playable still listed its build and playtest as pending.
- **Hybrid foundation:** Sent original camera transforms and gameplay state to Unreal. We tested the knife/web interaction, the first spider, and selected pickups; even where state transferred, replacement models, animation timing, representation in the inventory and normal transitions were incomplete. A transition driven with test tooling did not validate a normal playthrough. We also spent time on startup synchronization between two processes.
- **Successive hybrid art passes:** We tried modular terrain, splitting the large meshes into smaller sections, changing wall shells and Lumen settings, correcting exposure and light leaks, editing walls and ceilings, changing rock and ground materials, vegetation and procedural roots, revising nets and trying different bark. One bark asset genuinely failed because it was a model-specific atlas, not a tiling bark material. Correcting it did not solve the forest: several backdrops were still painted onto flat walls, and lighting still did not match the reference. Repeating the same route with different assets did not add up to a coherent scene.
- **Higher-resolution original rendering:** We tried resolution increases, anisotropic filtering, antialiasing, detail contrast, replacement textures, and multiple light curves. Changing the texture compression did not explain the muddy result. Disabling the light pass was not a usable fix; replacing light values with white changed the image drastically and destroyed the reference mood. Aggressive sharpening or mip bias could introduce noise or shimmer. Widescreen, mouse mapping and higher update-rate experiments were not accepted as a stable baseline.
- **Geometry in the original renderer:** We tried rounding trunks built from flat wall segments, exchanging a tree model, and adding a real stone surround to a courtyard opening. The round-trunk test retained distracting lighting bands; the tree test exposed lighting and collision concerns. The courtyard experiment preserved movement in the tested route but was hand-authored, changed the stone pattern and had ordering defects.
- **Lighting/material split and surface matching:** We tried keeping original lighting while injecting a different wall material, then checked another area. The mechanism transferred, the chosen art did not: a masonry wall became mossy rock once we pointed the rule at its material. Later surface-matching samples recovered many source surfaces; ambiguous water-height surfaces and pass identity remain important exceptions.
- **Sprite diagnostics, not a character remake:** We matched the original entity to draw submissions first for a dead spider and then a live one. The second test captured changing texture keys. We did not ship new sprite art and did not verify final pixel visibility or coverage across creature types.
- **Third-party paths considered, not called failed:** We investigated DxWrapper, D7VK, RTX Remix and raster replacement precedents such as Gothic's GD3D11. We found no verified end-to-end LoL III capture or replacement result with this stack. The completed experiments above were on our own paths; a research comparison is not a compatibility test.

## What we would like help with

The target is a **connected, playable section**, from the forest through the rock passage toward the water, not another wall, doorway or creature demo. The original executable is our most reliable source of gameplay behavior. Keeping it in charge is one option, not a requirement: an alternative must preserve that behavior in the tested route. Ideally the new environment uses a reusable method rather than special-case code for every location.

- **Renderer authors:** Have you replaced static environment draws in a game that clips geometry through portals and submits pre-lit or multipass surfaces? Where in the engine or graphics wrapper did you insert replacement geometry so original sprites, alpha and effects still ordered correctly? Was there an approach short of reimplementing the whole renderer?
- **Reverse engineers and modders:** How did you give runtime surfaces and material passes a repeatable identity across views and restarts? What did you use when texture pointers or atlas contents were not stable? Links to public code, documentation or write-ups from comparable games would be especially useful.
- **Lighting and environment artists:** How did you carry the original baked mood into a more detailed scene without flattening shadows, repainting every wall or applying one look globally? Both raster and ray-traced workflows are useful examples if they explain how to preserve the original look and produce a coherent result.
- **People using AI for remasters:** Which parts are actually reliable to batch (material variants, texture cleanup, matching, QA), and which do you still author by hand? How do you keep a consistent art direction, preserve transparency and check the result in-game? Finished projects and honest failure reports are equally useful.

If you have tried something comparable, an issue with **the game, the technique, where it worked and where it broke** is more useful than a generic tool recommendation. We are not asking anyone to upload commercial game data. Please share links, your own reproducible notes, and material you have permission to publish.

## Scope of this repository

This repository contains research notes and a small set of captioned test screenshots. It does not contain or distribute the game, executables, original game files, extracted level or art data, marketplace assets, raw memory dumps, private logs, or internal project archives. No affiliation with the original developers or publishers is implied.
