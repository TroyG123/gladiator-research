# Brief 13: why one Unreal scene looks like a studio made it and another like a test level
*Troy Greenaway, 28 December 2026. VERIFIED = opened or several solid sources; REPORTED = one source; SPECULATION = my inference. Brackets = section 7.*

## 1. What to do, in ten lines, most important first
1. **Light first.** Scenes with good assets but weak lighting "fall apart" [7]. VERIFIED.
2. **Lock exposure first.** Min = Max switches auto exposure off [19]. VERIFIED.
3. **One light direction, dark rest areas.** Nield's scene stayed washed out until surroundings fell "away into darkness" [1]. VERIFIED.
4. **Stop fighters sinking in:** pool of light, rim, background of different lightness [2][42][43]. VERIFIED technique.
5. **Fill black holes behind the crowd** with lit geometry, fog or Lumen Skylight Leaking [22]. Settings VERIFIED; your cause SPECULATION.
6. **Wear with a reason** via decals, vertex colour and masks [6][8][9]. VERIFIED.
7. **Break up sand** with large-scale variation, footprints and drag marks [9][25]. REPORTED.
8. **Vary repeats:** rotation, scale, per-copy tint, variants [10][36][37]. REPORTED; few numbers.
9. **Grade last and lightly**, using Color Grading rather than a LUT [20]. VERIFIED.
10. **Pushback:** photographed materials plus Lumen don't finish a scene; Hellblade 2 hand-placed bounce cards and lights over Lumen [41]. VERIFIED.

### Findings: items 1–8

**Item 1: differences, most important first.** Ranking is my synthesis (SPECULATION); the "tell" column is SPECULATION; cited rows are REPORTED.

| # | Test level | Studio | Tell from one screenshot |
|---|---|---|---|
| 1 Light | Even light | One key, pools of light, dark rest [1][6] | Squint: light/dark shapes or flat tone? |
| 2 Exposure/camera | Brightness drifts as camera turns | Exposure locked [5][10] | Does one wall change brightness across angles? |
| 3 Near and far | Back as sharp as front; black gaps | Fog, depth, background falls away [1][8] | Far side hazier? Black holes? |
| 4 Wear | Clean, even surfaces | Dirt, damage where use happens [6][9] | Bases, edges, contacts darker or broken? |
| 5 Density | Evenly spaced props | Props, decals in clusters [7][44] | Clusters and rest areas, or even scatter? |
| 6 Repetition | Same jar twice | Variants, rotation, tint [10][37] | Visible copy in one screen? |
| 7 Colour | Many competing hues | Few hues, large surfaces neutral [40][44] | Count strong hues |
| 8 Finishing | Heavy vignette or filter | Subtle post [5] | Does it look filtered? |

**Item 2: before and after.** Ten found (solo artists/students); order from each artist's text. All REPORTED.

| # | Artist, date | What changed, in order | Time |
|---|---|---|---|
| 1 | Adam Nield, UE4 [1], 3 Jul 2017 | Blockout → lights with props → less fog, surroundings darkened → tonemapping → volumetric fog → post | Not stated |
| 2 | John Griffiths, CGMA course [2], 19 Dec 2019 | Lock exposure → block lights → check materials → debris, foliage → rim spots behind statues → fog, LUT | Not stated |
| 3 | Violaine Colin, student [3], 28 Mar 2022 | Blockout → largest objects first → wear, decals → plants where light, water reach → sun through breach → fills → fog, skylight → bloom, vignette | ~15 hours |
| 4 | Ashley McKenzie, relight [4], 12 Jul 2017 | Material tint, roughness → warm/cold split → softer shadows → reflection captures → grading | Not stated |
| 5 | Kazuki Takayama [6], 15 Dec 2026 | Composition → sun only → sky, fog → manual exposure → wear with cause → leak/grime decals → night Min = Max EV100 −0.5 | Not stated |
| 6 | Emile Van Den Berghe, UE4 [8], 2 May 2019 | Moss/leak decals → vertex-painted moss → sun + skylight only → larger sun source angle → fog, vignette | Not stated |
| 7 | Almog Rotem, UE5 [9], 14 May 2025 | Blockout incl. lights → four rock versions → textures → RGB masks → sand decals → vertex paint → fog → sun + spots | ~4 months |
| 8 | Francesco Furneri, UE5 [10], 6 Aug 2025 | Sun, skylight, fog → window vs practical light → three supporting spots → tonemapping, colour temperature → dust | 6–8 months, part-time |
| 9 | Tom Turner, UE4 [5], 20 Aug 2020 | Vertex blend clean/damaged wood → damage decals → sun, skylight → clamp exposure → LUT (before/after shown) | Not stated |
| 10 | Nicolas Mendoza [11], 28 Oct 2019 | Vertex paint → decals incl. blood → preview lighting → more bounce vs pure black → LUT, AO | Not stated |


**Item 3: one night, five fixes** (order, gains SPECULATION):
1. Lock exposure [19]: makes later judgements fair.
2. Sun angle and lower fill [1][6]: buys shape and focus.
3. Rim or back light, background of different lightness [2][43]: buys fighter readability.
4. Lit geometry or crowd rows behind the front row, plus fog [8][22]: buys depth instead of black.
5. Wear decals at bases, hand height and water runs [6][9]: buys "used", not "new".

**Item 4: light for a fight.**
- Rim light "highlights edges to pop the foreground from the background" [42]. VERIFIED.
- With a player camera a rim is only a rim from one side; from another angle it becomes a key [42]. VERIFIED.
- An indie team faked three-point light in a character shader [45]. REPORTED (Unity side-scroller).
- Lighting Channels: a light affects only chosen actors; 3 channels; opaque direct light only [28]. VERIFIED (5.6 docs).
- **Starting values:** no sourced key/fill/rim intensities found. Only sourced exposure figures: night Min = Max EV100 −0.5; morning Manual, compensation 0 [6]. REPORTED.

**Item 5: sand up close.**
- A small studio drew footprints into a render target from foot traces, driving opacity and Nanite displacement; one 2k mask for the landscape [25]. REPORTED (snow, 2025).
- RVTs suit "decal-like materials"; movable meshes are listed as not rendered into them [23]. VERIFIED (5.9 docs). So moving fighters can't stamp an RVT directly (SPECULATION).
- Deferred decals can add a wet layer [24]; mesh decals wrap shapes [26]; Nanite Tessellation gives material-driven displacement [31]. VERIFIED (5.9 docs).
- Rotem used four ground types plus sand decals [9]. REPORTED. Sand gathers on flat areas and in hollows, not on slopes [32]. REPORTED (UE4, 2015). Even tone causing the carpet look is SPECULATION.

**Item 6: wear with a reason.**
- Blender 5.3 baking can target the Active Color Attribute, so AO can be baked to vertex colours [34]. VERIFIED.
- Geometry Nodes: Edge Angle's signed angle separates concave from convex; Blur Attribute spreads it [35]. REPORTED (2025; version not stated).
- UE Mesh Paint, Vertex Color tab; VertexColor node multiplied into Base Color [27]. VERIFIED (5.9 docs).
- Vertex colour blends clean/damaged wood [5]; RGB and noise masks add variation [9]; world-space dirt breaks repetition [37]. REPORTED.
- Blender export kept vertex colours only as Face Corner + Byte Color [46]. REPORTED (3.x); unchecked in 5.3.1.

**Item 7: repetition, numbers.**
- Hitman: Absolution: unique scale per crowd agent of "~5%", plus texture swaps for shirt colours [36]. VERIFIED (GDC 2012).
- Rotem made four rock versions [9]. REPORTED.
- **Not found:** sourced variant counts for fences or walls, or rotation/colour-shift amounts.

**Item 8: colour.**
- Ghost of Tsushima: "limiting the variety of foliage, pushing color values… reducing noise" [40]. VERIFIED.
- AC Odyssey added colour to structures because ancient pigment was found on almost everything [47]. VERIFIED.
- Epic: Film controls project-wide; grade mainly with Global Color Grading; LUTs act after tonemapping [20]. VERIFIED (5.9 docs).
- UE 5.9 adds a Tone Curve project setting; existing content keeps Filmic [17]. VERIFIED.
- Measured Base Color: desert sand 0.36, bare soil 0.13, fresh concrete 0.51 [29]. VERIFIED (5.6 docs).
- Sucker Punch's exposure/albedo loop made albedo too dark [39]. VERIFIED.
- **Not found:** how Ryse, Kingdom Come or AC Origins grade in engine.

## 2. Exact steps for UE 5.9 and Blender 5.3.1
UE 5.9 out 10 Dec 2026 [51]; Blender 5.3 out 10 Nov 2026 [52]. Not run in an editor.
1. **Lock exposure:** Post Process Volume → Exposure; Min Brightness = Max Brightness (Min/Max EV100 if "Extend default luminance range" is on) [19]. 5.6 docs.
2. **Check values:** view modes Unlit, Detail Lighting, Base Color [30]; Pixel Inspector [49]. 4.27/5.6 docs.
3. **Depth:** Exponential Height Fog → tick Volumetric Fog [21]. 5.9 docs.
4. **Black areas:** Post Process → Lumen → Skylight Leaking [22]. 5.9 docs.
5. **Fighter-only light:** Lighting Channels in the light's Advanced Light settings and the actor's Lighting category [28]. 5.6 docs.
6. **Vertex paint:** Mesh Paint mode → Vertex Color tab → Paint [27]. 5.9 docs.
7. **Decals:** select decal material, right-click viewport → Place Actor [24]. 5.9 docs.
8. **Sand relief:** r.Nanite.AllowTessellation=1 and r.Nanite.Tessellation=1; tick Enable Tessellation in the material; connect to Displacement (0–1) [31]. 5.9 docs.
9. **Blender AO to vertex colour:** add a Color Attribute, make it active; Render → Bake; target Active Color Attribute [34]. 5.3 manual.
10. **Blender curvature:** Edge Angle (signed) → Blur Attribute → store attribute [35]. Version not stated.

## 3. Best free tools and functions, engine built-ins first
| Tool | Use | Licence | Sell a game with it? |
|---|---|---|---|
| UE 5.9 built-ins | Steps above | Unreal EULA; 5% royalty after $1m lifetime gross [16] | Yes. VERIFIED |
| Blender 5.3.1 | Baking, Geometry Nodes masks | GPL, but not "the artwork you create with it" [33] | Yes. VERIFIED |
| Quixel Megascans (Fab) | Surfaces, decals | Free again since 5 Nov 2026 [14]; Fab Standard License [15] | Yes. VERIFIED |
| Poly Haven | HDRIs, textures | CC0 [48] | Yes. VERIFIED |
| Material Maker | Procedural textures/masks | MIT [38] | Yes. VERIFIED |
| ArmorPaint | Painting; bakes AO, cavity, curvature | Source zlib, free; binaries $19 [12][13] | Yes from source. VERIFIED |
| ArmorLab | Material tools | zlib [50]; repo marked deprecated | Yes; status unclear. REPORTED |

## 4. Specialist words that get this result out of an AI model
| Part | Term | Meaning | Plain request leaves out |
|---|---|---|---|
| Light | motivated light | Each light has a visible source [18] | Source |
| Light | locked exposure | Fixed exposure [19] | Pumping |
| Fight | rim / kicker | Edge light separating subject [42] | Separation |
| Fight | lighting channels | Light on chosen actors only [28] | Per-character light |
| Sand | render target mask | Persistent painted trail texture [25] | Persistence |
| Wear | curvature / cavity mask | Edge and hollow masks [35] | Where wear goes |
| Wear | vertex colour blend | Painted blend weights [5] | Per-piece control |
| Repetition | per-instance variation | Random tint/scale per copy [36] | Copies |

Example requests:
1. "Lock exposure: set Post Process Volume Min and Max EV100 equal, then screenshot four camera angles around the fighters."
2. "Build a sand material with large-scale macro variation, a render-target mask for footprints and drag marks that stay, and darker wet patches. Show the mask debug view."
3. "Make a master material that darkens wood and stone at the base by world-position Z, in cavities by baked AO vertex colour, on edges by a curvature mask, with noise breakup. No hand-painting."

## 5. Mistakes AI makes at this, how to see each, what to ask for instead
| Mistake | How to see it | Ask instead |
|---|---|---|
| Fill lights everywhere | No dark areas; even Lighting Only view [30] | One key; fill from sky and bounce [1] |
| Auto exposure left on | Brightness shifts between angles [19] | Lock Min = Max |
| Heavy LUT | Tinted, filtered look [20] | Subtle Global Color Grading |
| Albedo too dark | Base Color view vs measured values [29][39] | Check Epic's table |
| Props spread evenly | No clusters [44] | Cluster related props |
| Wear everywhere | Dirt with no cause | Wear where hands, feet, water go [6] |
| Copies unchanged | Visible repeats | Variants, rotation, per-instance tint [9][36] |
| Strong rim to fix sinking fighters | Glowing outline; fails at other angles [42] | Test all angles; change background lightness |

## 6. How to check it worked: a ten-minute test
1. (2 min) Screenshots from four angles round the fighters. **Pass:** the same wall keeps its brightness [19].
2. (2 min) Greyscale view. **Pass:** big light/dark shapes; fighters differ in lightness from behind them [7][42]. Threshold SPECULATION.
3. (2 min) Look behind the crowd. **Pass:** no pure black gaps [1][22].
4. (2 min) Base Color and Detail Lighting views. **Pass:** values near measured ranges [29][30]; no obvious copies.
5. (2 min) Walk both fighters over the sand, look back. **Pass:** footprints and drag marks remain [25].

## 7. Links, with dates
1. 80.lv, Building Moody Lighting for Environments, Adam Nield, 3 Jul 2017 — https://80.lv/articles/building-moody-lighting-for-environments — verified
2. 80.lv, UE4 Lighting Production Breakdown, John Griffiths, 19 Dec 2019 — https://80.lv/articles/005cg-ue4-lighting-production-breakdown — verified
3. 80.lv, Creating an Abandoned Environment Entirely in UE5, Violaine Colin, 28 Mar 2022 — https://80.lv/articles/creating-an-abandoned-environment-entirely-in-unreal-engine-5 — verified
4. 80.lv, Relighting Sci-Fi Environment, Ashley McKenzie, 12 Jul 2017 — https://80.lv/articles/relighting-sci-fi-environment-tips-and-tricks — verified
5. 80.lv, The Suburbs: UE4 Environment Breakdown, Tom Turner, 20 Aug 2020 — https://80.lv/articles/the-suburbs-ue4-environment-breakdown — verified
6. 80.lv, Breakdown: Tokyo Izakaya Alley, Kazuki Takayama, 15 Dec 2026 — https://80.lv/articles/breakdown-turning-real-life-tokyo-izakaya-alley-into-3d-environment — verified
7. 80.lv, The Stages of Environment Art in Gamedev, Daniel McGowan, 14 Dec 2017 — https://80.lv/articles/the-stages-of-environment-art-in-gamedev — verified
8. 80.lv, Breakdown: Realistic Environment in UE4, Emile Van Den Berghe, 2 May 2019 — https://80.lv/articles/004adk-breakdown-realistic-environment-in-ue4 — verified
9. 80.lv, Building Game-Ready Desert Temple Environment, Almog Rotem, 14 May 2025 — https://80.lv/articles/breakdown-building-game-ready-desert-temple-environment — verified
10. 80.lv, Game-Ready Mansion Environment in UE5, Francesco Furneri, 6 Aug 2025 — https://80.lv/articles/a-deep-dive-into-creating-game-ready-mansion-environment — verified
11. 80.lv, Cathedral of The Dead: Environment Production, Nicolas Mendoza, 28 Oct 2019 — https://80.lv/articles/cathedral-of-the-dead-environment-production — verified
12. CG Channel, ArmorPaint 1.0 is out, 4 Sep 2026 — https://www.cgchannel.com/2026/09/armorpaint-1-0-is-out-after-eight-years-in-early-access/ — verified
13. ArmorPaint licence (zlib), accessed 28 Dec 2026 — https://github.com/armory3d/armorpaint/blob/main/license.md — verified
14. Quixel, Update: Megascans are going free again, 5 Nov 2026 — https://quixel.com/news/update-megascans-are-going-free-again — verified
15. Fab Standard License, accessed 28 Dec 2026 — https://www.fab.com/eula — verified
16. Unreal Engine, What's changing in the EULA with 5.9, 10 Dec 2026 — https://www.unrealengine.com/news/whats-changing-in-the-unreal-engine-eula-with-5-9 — verified
17. UE 5.9 release notes, 10 Dec 2026 — https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes — verified
18. 80.lv, How To Set Up Lighting for Games in UE: Part 2, Yuri Vorobev, 22 Sep 2022 — https://80.lv/articles/how-to-set-up-lighting-for-games-in-unreal-engine-part-2/ — verified
19. Auto Exposure in UE, 5.6 docs, accessed 28 Dec 2026 — https://docs.unrealengine.com/auto-exposure-in-unreal-engine/ — verified
20. Color Grading and the Filmic Tonemapper, 5.9 docs, accessed 28 Dec 2026 — https://dev.epicgames.com/documentation/unreal-engine/color-grading-and-the-filmic-tonemapper-in-unreal-engine — verified
21. Volumetric Fog in UE, 5.9 docs, accessed 28 Dec 2026 — https://dev.epicgames.com/documentation/unreal-engine/volumetric-fog-in-unreal-engine?lang=en-US — verified
22. Lumen GI and Reflections, 5.9 docs, accessed 28 Dec 2026 — https://dev.epicgames.com/documentation/en-us/unreal-engine/lumen-global-illumination-and-reflections-in-unreal-engine — verified
23. Runtime Virtual Texturing, 5.9 docs, accessed 28 Dec 2026 — https://dev.epicgames.com/documentation/en-us/unreal-engine/runtime-virtual-texturing-in-unreal-engine — verified
24. Decal Actors, 5.9 docs, accessed 28 Dec 2026 — https://dev.epicgames.com/documentation/en-us/unreal-engine/decal-actors-in-unreal-engine — verified
25. Epic Dev Community, Footsteps in the snow using Render Targets, 22 Aug 2025 — https://dev.epicgames.com/community/learning/tutorials/pBDx/unreal-engine-how-to-create-footsteps-in-the-snow-using-render-targets — verified
26. Mesh Decals, 5.9 docs, accessed 28 Dec 2026 — https://dev.epicgames.com/documentation/unreal-engine/using-mesh-decals-in-unreal-engine?lang=en-US — verified
27. Vertex Color Material for Mesh Painting, 5.9 docs, accessed 28 Dec 2026 — https://dev.epicgames.com/documentation/unreal-engine/setting-up-a-vertex-color-material-for-mesh-painting-in-unreal-engine — verified
28. Lighting Channels, 5.6 docs, accessed 28 Dec 2026 — https://docs.unrealengine.com/using-lighting-channels-in-unreal-engine/ — verified
29. Physically Based Materials, 5.6 docs, accessed 28 Dec 2026 — https://docs.unrealengine.com/physically-based-materials-in-unreal-engine/ — verified
30. Viewport View Modes, 4.27 docs, accessed 28 Dec 2026 — https://dev.epicgames.com/documentation/unreal-engine/viewport-modes-in-unreal-engine?lang=en-US — verified
31. Working with Nanite-Enabled Content, 5.9 docs, accessed 28 Dec 2026 — https://dev.epicgames.com/documentation/unreal-engine/working-with-naniteenabled-content?lang=en-US — verified
32. Michał Orzełek, Pseudo realistic sand accumulation material (UE4), 23 Jul 2015 — https://www.michalorzelek.com/blog/pseudo-realistic-sand-accumulation-material/ — verified
33. Blender 5.3 Manual, About Free Software and the GPL, updated 27 Dec 2026 — https://docs.blender.org/manual/en/latest/getting_started/about/license.html — verified
34. Blender 5.3 Manual, Render Baking, accessed 28 Dec 2026 — https://docs.blender.org/manual/en/latest/render/cycles/baking.html — verified
35. Blender Stack Exchange, Generating Curvature Masks with geometry nodes, 20 Jul 2025 — https://blender.stackexchange.com/questions/337436/generating-curvature-masks-with-gemetry-nodes — reported
36. GDC 2012 slides, Crowds in Hitman: Absolution, Kasper Fauerby, Mar 2012 — https://media.gdcvault.com/gdc2012/slides/Programming%20Track/Fauerby_Kasper_CrowdsInHitman.pdf — verified
37. Beyond Extent, Balancing modularity and uniqueness, Lea Kronenberger, 14 Sep 2020 — https://www.beyondextent.com/articles/balancing-modularity-and-uniqueness-in-environment-art — verified
38. Material Maker LICENSE (MIT), accessed 28 Dec 2026 — https://github.com/RodZill4/material-maker/blob/master/LICENSE.md — verified
39. SIGGRAPH 2021 Advances, Real-Time Samurai Cinema (Ghost of Tsushima), 2021 — https://advances.realtimerendering.com/s2021/jpatry_advances2021/index.html — verified
40. PlayStation Blog, Crafting the world of Tsushima, 9 Jul 2020 — https://blog.playstation.com/2020/07/09/crafting-the-world-of-tsushima/ — verified
41. Digital Foundry, The making of Senua's Saga: Hellblade 2, 8 Aug 2024 — https://www.digitalfoundry.net/articles/digitalfoundry-2024-the-big-senuas-saga-hellblade-2-tech-interview — verified
42. Radiator Blog, GDC 2018: How To Light A Level, 31 Mar 2018 — https://www.blog.radiator.debacle.us/2018/03/gdc-2018-how-to-light-level-slides-and.html — verified
43. 80.lv, Lighting Artist Breaks Down Luca's Indoors Scene, 29 Aug 2024 — https://80.lv/articles/breakdown-luca-s-indoors-scene-lighting-techniques — verified
44. The Level Design Book, Environment Art, accessed 28 Dec 2026 — https://book.leveldesignbook.com/process/env-art — verified
45. 80.lv, Behind The Last Case of Benedict Fox, 11 Sep 2023 — https://80.lv/articles/behind-the-last-case-of-benedict-fox-developing-art-environments-gameplay — verified
46. Blender Stack Exchange, How to export vertex colors, 15 Aug 2022 — https://blender.stackexchange.com/questions/272054/how-to-export-vertex-colors — reported
47. Ubisoft News, AC Odyssey: The Game That Greece Built (archived 6 Mar 2023) — https://web.archive.org/web/20230306041429/https://news.ubisoft.com/en-us/article/22vdPhUVHV68b2FEjcotkW/assassins-creed-odyssey-the-game-that-greece-built — verified
48. Poly Haven licence (CC0), accessed 28 Dec 2026 — https://polyhaven.com/license — verified
49. Pixel Inspector, 5.6 docs, accessed 28 Dec 2026 — https://docs.unrealengine.com/documentation/en-us/unreal-engine/pixel-inspector-in-unreal-engine — verified
50. ArmorLab LICENSE (zlib), accessed 28 Dec 2026 — https://github.com/deprecated-armory3d/armorlab/blob/main/LICENSE.md — reported
51. Unreal Engine, UE 5.9 is now available, 10 Dec 2026 — https://www.unrealengine.com/news/unreal-engine-5-9-is-now-available — verified
52. Blender 5.3 Release Notes (released 10 Nov 2026), accessed 28 Dec 2026 — https://developer.blender.org/docs/release_notes/5.3/ — verified

## RESEARCH BRIEF
**Question:** Why do the arenas look like a test level despite correct shapes, photographed materials and dynamic light, and what fixes it?

**Key findings:**
- Weak lighting makes good assets look unfinished [7] — VERIFIED.
- Locking exposure (Min = Max) stops pumping [19][5][6] — VERIFIED.
- A rim light changes role as the camera moves, so one fixed rim cannot cover every angle [42] — VERIFIED.
- Ten solo or small-team breakdowns follow: exposure and key → contrast and depth → wear and decals → supporting lights → grade [1–6][8–11] — REPORTED.
- Persistent footprints via render target, shown for snow [25] — REPORTED.
- Crowd scale variation of ~5% plus texture swaps [36] — VERIFIED.
- Hellblade 2 hand-placed bounce cards and lights on top of Lumen [41] — VERIFIED.

**Open questions:** key/fill/rim starting values for a third-person fight; variant counts for fences and walls; how Ryse, KCD and AC Origins grade; cause of the black holes in Troy's arenas; Blender 5.3.1 vertex-colour export.

**Confidence:** Medium. Strong on lighting order and tools; weak on numeric starting values and repetition counts.
