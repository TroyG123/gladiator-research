# Brief 26: turf banks, thatch and wet timber that run fast, and varied crowds

**The brief arrived truncated** partway through point 2 of "How to answer". The remaining structure follows the fallback set for this task: three changes, cases, answers to questions 1–6, 5.8/5.9 faults, gaps, RESEARCH BRIEF and sources.

Labels: VERIFIED = several solid sources; REPORTED = one source; SPECULATION = my inference. X was searched first. All suggested routes below can be built with Unreal's built-in tools or self-made assets; paid products appear only as evidence.

## 1. The three things that should change what we do

- **VERIFIED — Two grass and foliage tests found opaque geometry cheaper than masked cards:** masked Nanite foliage cost 6.4 ms against 4.8 ms opaque in one test [1](https://medium.com/%40shinsoj/notes-on-foliage-in-unreal-5-3522b6eb159f) (25 Oct 2024); Nanite Foliage is still experimental in 5.9 [2](https://dev.epicgames.com/documentation/unreal-engine/nanite-foliage?application_version=5.9) (accessed 29 Dec 2026).
- **VERIFIED — Share bone animation across different meshes rather than baking 14 complete people:** separate vertex bakes tied each mesh to its own textures [3](https://leiwu.co/posts/skeleton-vat-pipeline/) (7 Jan 2026), while Epic shared bone animation across all crowd components [4](https://www.youtube.com/watch?v=h_dJtk3BCyg) (14 Jun 2022).
- **REPORTED — Check 5.9 motion trails immediately after loading the map:** one Windows 5.9 user saw WPO meshes ghost under TSR until a workaround was applied; VAT crowds also use WPO [5](https://forums.unrealengine.com/t/2885669) (21 Dec 2026).

## 2. The cases

1. **Grass cards to geometry — Reddit author unavailable. Unreal version not stated. [6](https://www.reddit.com/r/UnrealEngine5/comments/1n090tc/optimizing_ue5_grass_with_nanite_from_alpha/) (26 Aug 2025).** REPORTED. Before: ~120k masked grass instances. Changed: ~40k opaque geometric clumps. Problems: baseline figures disagree (2.4 ms, later 2.1 ms). Evidence: shader-complexity view; less mid-distance shimmer. Cost: visibility buffer ~1.7 ms afterwards, RTX 3070 at 1440p. Hype: the author was promoting an accompanying grass asset.
2. **Nanite foliage and shadows — Iri Shinsoj. UE5; article later mentions 5.7. [1](https://medium.com/%40shinsoj/notes-on-foliage-in-unreal-5-3522b6eb159f) (25 Oct 2024).** REPORTED. Before: masked tree materials and constantly invalidating shadows. Changed: opaque master material; static shadow caching for still foliage. Problem: too few leaf meshes lose canopy depth; static caching glitches on moving foliage. Evidence: profiler screenshots. Cost: visibility buffer 6.4 → 4.8 ms (RTX 4070 Ti, ~1440p); shadow depth 11 → 1.4 ms (RTX 4070 Ti, 4K).
3. **4K tessellation flicker — Ciprian_Stanciu. UE 5.5 onwards; fixes tested in 5.9.0. RX 7900 XT. [7](https://forums.unrealengine.com/t/2163989/19) (20 Dec 2026).** REPORTED. Before: tessellated terrain flickered at 4K and some WPO meshes disappeared. Changed: displacement magnitude 4 → 2; gave a material a non-zero Max World Position Offset Displacement. Problems: earlier results varied by resolution. Evidence: author says both stopped. Cost: none given.
4. **Moving foliage shadows — Dangetsu-PK. UE 5.8.4. [8](https://forums.unrealengine.com/t/2886636) (23–24 Dec 2026).** REPORTED. Before: 1,500 swaying trees made sun patches pop under both DLSS and TSR. Changed: visible trees stopped casting shadows; a hidden still copy cast them. Problem: ground shadows no longer move. Evidence: disabling dynamic shadows cut measured flicker by about 70%. Cost: author claims no extra GPU cost; no timings, GPU or resolution.
5. **Thatch stable — Tom Martyn. UE4. [9](https://tommartyn.artstation.com/blog/mY38/thatch-roof-stable-asset-creation-for-ue4) (6 Jul 2020).** REPORTED. Before: a flat-looking roof when viewed side-on. Changed: straight downward strands, a few strays, dark bases and light tips, trimmed alpha cards, some perpendicular at the ends. Problem: perpendicular cards cast dark shadows. Evidence: normals transferred from a smooth roof softened the finished result. Cost: none given.
6. **Quixel thatched village — Jakob Keudel. UE4. [10](https://www.youtube.com/watch?v=SYOqqZE85M8) (11 Feb 2021).** REPORTED. Before: simple block-outs. Changed: thick sculpted base, displacement baked into that mesh, then dense, light or scraggly cards. Problems: hand placement was tedious and added draw calls; unseen undersides were deleted. Evidence: finished demo roofs. Cost: none given.
7. **Rainy wooden house — Franek Leszczynski. UE5. [11](https://gamesartist.co.uk/fisherman-house/) (1 Nov 2025).** REPORTED. Before: little prior experience with wood. Changed: modular plank walls, Nanite displacement, wetness from a paid rain tool, low-intensity sun with a stronger sky light and fill lights. Problems: repeated block-out revisions. Evidence: before/after graded images. Cost: none given; offline video output.
8. **Shared skeleton crowd — Lei Wu. Unreal version not stated; custom Houdini setup. [3](https://leiwu.co/posts/skeleton-vat-pipeline/) (7 Jan 2026).** REPORTED. Before: vertex VAT needed separate textures for every mesh. Changed: baked bone transforms independent of mesh topology. Problems: AnimToTexture bone mode was unstable in his pipeline; mismatched dual quaternions bulged meshes. Evidence: shader cut from 1,663 to roughly 300–450 instructions. Cost: no frame time or memory total.
9. **Matrix Awakens crowd — Epic Games. Early UE5. [4](https://www.youtube.com/watch?v=h_dJtk3BCyg) (14 Jun 2022).** REPORTED. Before: over 500 visible people, too many for full skeletal meshes. Changed: 12 heads, shared skeletons and bone textures, modular clothing, varied hair and heights. Problems: only basic locomotion was baked; layered accessory animation was dropped to save memory. Evidence: viewport view of near skeletal and far instanced characters. Cost: none given. Hype: a large Epic technology demo.
10. **Hybrid nearby crowd — Reddit author unavailable. Unreal version not stated. [12](https://www.reddit.com/r/unrealengine/comments/1xp0fr7/instanced_skinned_mesh_crowds_that_switch_to/) (6 Nov 2026).** REPORTED. Before: full NPCs ran poorly. Changed: instanced skinned meshes far away, pooled full NPCs nearby. Problems: stale poses and unsynchronised footsteps during swaps. Evidence: approach video; footstep issue remained. Cost: none given.

## 3. Answers to the questions

### 1. Turf banks at 3–10 m
- **VERIFIED:** Opaque modelled grass or foliage reduces masked overdraw and can reduce shimmer, but Nanite layered foliage still overdraws. Cards remain an option outside Nanite; Epic notes that simply enabling Nanite on traditional cards can be slower [13](https://dev.epicgames.com/documentation/unreal-engine/working-with-naniteenabled-content?lang=en-US) (accessed 29 Dec 2026) [1](https://medium.com/%40shinsoj/notes-on-foliage-in-unreal-5-3522b6eb159f) (25 Oct 2024).
- **REPORTED:** The only shell measurement found was for fur: +0.24 ms on an RTX 5070 Ti at 1080p. Hype: vendor figure, not a grass-bank test [14](https://forums.unrealengine.com/t/2877570) (5 Dec 2026).
- **REPORTED:** Displacement can be baked offline into a Nanite mesh, preserving uneven earth without runtime tessellation [13](https://dev.epicgames.com/documentation/unreal-engine/working-with-naniteenabled-content?lang=en-US) (accessed 29 Dec 2026). Runtime tessellation also affects virtual shadow maps [15](https://dev.epicgames.com/documentation/unreal-engine/virtual-shadow-maps-in-unreal-engine?lang=en-US) (accessed 29 Dec 2026).
- **VERIFIED:** TSR flickers on thin, sub-pixel geometry. Thin Geometry Detection stabilises it, but does not fix normal-map moiré or dense, uniform parallel lines [16](https://dev.epicgames.com/documentation/unreal-engine/thin-geometry-detection-with-temporal-super-resolution?lang=en-US) (accessed 29 Dec 2026) [17](https://x.com/alexctraining/status/2084285705438601301) (3 Aug 2026). Moving shadows are another source [8](https://forums.unrealengine.com/t/2886636) (23–24 Dec 2026).
- **REPORTED:** Height blending lets bare dirt break through grass [18](https://80.lv/articles/building-a-stylized-mountain-cabin-with-modular-assets-and-custom-shaders) (27 Oct 2026). **SPECULATION:** A modelled earth lip with roots and hanging blades could overlap the wood and hide the join.

### 2. Thatch
- **VERIFIED:** Artists put detailed straw over a solid base roof [10](https://www.youtube.com/watch?v=SYOqqZE85M8) (11 Feb 2021) [19](https://gamesartist.co.uk/decaying-thatched-house/) (19 Jul 2023).
- **SPECULATION:** Keep and texture the underside, because it is visible here; Quixel deleted theirs [10](https://www.youtube.com/watch?v=SYOqqZE85M8) (11 Feb 2021).
- **VERIFIED:** For shimmer, options are TSR Thin Geometry Detection, varying the angle and spacing of parallel strands, and reducing texture oversharpening with a mip bias [16](https://dev.epicgames.com/documentation/unreal-engine/thin-geometry-detection-with-temporal-super-resolution?lang=en-US) (accessed 29 Dec 2026) [20](https://dev.epicgames.com/community/learning/tutorials/mjo7/unreal-engine-temporal-quality-guide) (30 Sep 2025).
- **SPECULATION:** Uneven sagging courses, a few differently coloured repair patches, dark mossy areas and a defined ridge would separate old thatch from loose hay.

### 3. Wet dark timber
- **REPORTED:** No first-hand final roughness or brightness values for wet timber were found. One general wet shader interpolates roughness to 0.1 and blends base colour towards its square; its author says a flat multiplier made darker areas look black [21](https://www.shaderic.com/projects/realistic_material_wetness/) (undated, accessed 29 Dec 2026). That endpoint represents a fully wet surface.
- **REPORTED:** Saturated surfaces can darken without becoming glossy mirrors [22](https://github.com/brugr9/Wetness) (2023); uneven gloss read as worn wood elsewhere [23](https://gamesartist.co.uk/wooden-floor/) (5 Dec 2025).
- **REPORTED:** Epic's measured reference values include charcoal and fresh asphalt at 0.02 and bare soil at 0.13; it gives none for wood [24](https://dev.epicgames.com/documentation/unreal-engine/physically-based-materials-in-unreal-engine?lang=en-US) (accessed 29 Dec 2026).
- **SPECULATION:** A gradient from the ground and separate masks for cut ends could darken those areas. Base Colour and Roughness buffer views would show lost detail.

### 4. Running these together
- **REPORTED:** Nanite Foliage, promoted with the big-budget Witcher 4 technical demo, targets large open-world vistas [2](https://dev.epicgames.com/documentation/unreal-engine/nanite-foliage?application_version=5.9) (accessed 29 Dec 2026). Ordinary Nanite meshes also render opaque grass.
- **VERIFIED:** WPO, tessellation and skeletal animation invalidate virtual shadow caches [15](https://dev.epicgames.com/documentation/unreal-engine/virtual-shadow-maps-in-unreal-engine?lang=en-US) (accessed 29 Dec 2026) [1](https://medium.com/%40shinsoj/notes-on-foliage-in-unreal-5-3522b6eb159f) (25 Oct 2024).
- **REPORTED:** Tom Looman's 5.8 notes list switches controlling tessellation in shadows: `r.Shadow.Virtual.Nanite.AllowTessellationDirectional` and `r.Shadow.Virtual.Nanite.AllowTessellationLocal` [25](https://tomlooman.com/unreal-engine-5-8-performance-highlights/) (5 Aug 2026). 5.9 makes Nanite culling faster [26](https://www.unrealengine.com/news/unreal-engine-5-9-is-now-available) (10 Dec 2026).
- **REPORTED:** Substrate is default for new projects; upgraded projects keep older materials unless opted in. Epic claims its Blendable GBuffer matches older-material performance; Adaptive costs more. Substrate can layer water over another surface [27](https://dev.epicgames.com/documentation/en-us/unreal-engine/overview-of-substrate-materials-in-unreal-engine?lang=en-US) (accessed 29 Dec 2026).

### 5. Crowds
- **REPORTED:** Appearance clones are detected more easily than motion clones [28](https://www.scss.tcd.ie/rachel.mcdonnell/papers/Siggraph08.pdf) (May 2008). Epic used hair silhouettes, different clothing outlines and heights: 12 heads and head textures gave 72 combinations [4](https://www.youtube.com/watch?v=h_dJtk3BCyg) (14 Jun 2022). Another crowd forced neighbouring shirt colours to differ [29](https://80.lv/articles/6-000-agents-on-one-game-thread-novel-high-performance-framework-for-gpu-driven-crowd-systems) (10 Jun 2026). A search excerpt from another study says scattered clones were less noticeable than clustered ones [30](https://www.diva-portal.org/smash/get/diva2:1464530/FULLTEXT01.pdf) (7 Sep 2020).
- **VERIFIED:** Bone mode lets different meshes share animation; each mesh needs its own skinning weights. Vertex mode needs the same vertex layout [31](https://dev.epicgames.com/community/learning/tutorials/daE9/unreal-engine-baking-out-vertex-animation-in-editor-with-animtotexture) (25 Feb 2023) [4](https://www.youtube.com/watch?v=h_dJtk3BCyg) (14 Jun 2022). Epic removed hidden triangles from crowd meshes, and different body shapes required neck adjustments [4](https://www.youtube.com/watch?v=h_dJtk3BCyg) (14 Jun 2022).
- **REPORTED:** AnimToTexture can attach separate hats to the head bone if pivots and animations match [32](https://forums.unrealengine.com/t/1900978) (12 Jun 2024). Modular parts add instanced components; Epic's 2026 MetaHuman crowd merged body geometry into clothing to reduce them [33](https://www.youtube.com/watch?v=wQoa1j4Rgss) (18 Jul 2026).
- **REPORTED:** Per-instance data can hide parts through an opacity mask or WPO [34](https://forums.unrealengine.com/t/hiding-instances/2660348/6) (21 Aug 2025). One UE 5.5.4 user adding a second mesh found only the first instanced component animated; no fix was shown [35](https://forums.unrealengine.com/t/2495702) (7 May 2025).
- **REPORTED:** A paid plugin's vendor claimed 10.9 MB per-vertex versus 0.58 MB per-bone for one mannequin; clip length and format were not stated [36](https://forums.unrealengine.com/t/2886474) (23 Dec 2026). Epic lists a lower sample rate for saving memory, and fewer bone influences reduce vertex data [31](https://dev.epicgames.com/community/learning/tutorials/daE9/unreal-engine-baking-out-vertex-animation-in-editor-with-animtotexture) (25 Feb 2023) [3](https://leiwu.co/posts/skeleton-vat-pipeline/) (7 Jan 2026).
- **SPECULATION:** 14 × 10.9 MB would be about 153 MB for animation alone; 14 × 0.58 MB about 8.1 MB. Using standard compression sizes [37](https://dev.epicgames.com/community/learning/tutorials/Vxk9/unreal-engine-bcn-texture-compression-guide) (30 Jan 2026), unique 2K colour, normal and packed maps with mips are about 10.7 MiB per kind, or **149 MiB for 14**; at 1K, about **37 MiB**. So under 100 MB is plausible with shared animation and shared or 1K surface textures, but not with unique 2K sets and separate vertex bakes.
- **REPORTED:** Epic kept about 30 of the closest Matrix characters as full skeletal meshes [4](https://www.youtube.com/watch?v=h_dJtk3BCyg) (14 Jun 2022). In 2026 Epic baked facial animation into its instanced MetaHuman crowds [33](https://www.youtube.com/watch?v=wQoa1j4Rgss) (18 Jul 2026). Performance data for large distant crowds does not prove that 120 VAT people at 3–10 m will look convincing; Lei Wu's huge crowd drew only 32,091 triangles at its test view [38](https://leiwu.co/posts/unreal-engine-crowd-system/) (7 Nov 2025).
- **REPORTED:** One crowd used per-instance values to trigger staggered yelling [29](https://80.lv/articles/6-000-agents-on-one-game-thread-novel-high-performance-framework-for-gpu-driven-crowd-systems) (10 Jun 2026). **SPECULATION:** The same trigger could swap a face texture to an open mouth.
- **REPORTED:** No 7-versus-14 comparison exists in what I found. One system created a separate HISM for each mesh-and-animation combination, e.g. 3 × 6 = 18 [38](https://leiwu.co/posts/unreal-engine-crowd-system/) (7 Nov 2025).
- **SPECULATION:** With one mesh and material per kind, 7 → 14 kinds roughly doubles basic crowd draw calls; separate hats add more.

### 6. Making one person stand out
- **REPORTED:** Lighting Channels restrict a light to selected objects without changing the background; they affect only direct light on opaque materials, with at most three channels [39](https://dev.epicgames.com/documentation/unreal-engine/using-lighting-channels-in-unreal-engine?lang=en-US) (accessed 29 Dec 2026).
- **REPORTED:** A fixed rim light can become a key light when the camera moves to another angle [40](https://www.blog.radiator.debacle.us/2018/03/gdc-2018-how-to-light-level-slides-and.html) (31 Mar 2018).
- **REPORTED:** Under cloud, Sadik Haque used a few spotlights on edges and silhouettes and adjusted fog alongside lighting because dense volumetric fog was costly [41](https://gamesartist.co.uk/fishing-with-an-old-friend/) (28 Dec 2026). Adelyn Sultan used an invisible shadow-casting blocker to darken one local area for contrast [42](https://80.lv/articles/breakdown-setting-up-a-detailed-windmill-environment-in-3d) (27 Nov 2025).
- **SPECULATION:** Options are a soft light on the character's channel, a lighter patch or fog behind him, or calmer background detail. Orbiting the camera would reveal halos or a badly placed rim.

## 4. Known 5.8/5.9 faults and sourced fixes

- **REPORTED — 5.9:** WPO meshes left TSR trails after map load. Workaround: `r.Velocity.ForceOutput=1` in DefaultEngine.ini; cost not given [5](https://forums.unrealengine.com/t/2885669) (21 Dec 2026).
- **REPORTED — 5.9.0:** 4K tessellation flicker stopped when terrain displacement magnitude went from 4 to 2. Disappearing WPO meshes stopped with a non-zero Max World Position Offset Displacement (1100 in that user's case, not a general value) [7](https://forums.unrealengine.com/t/2163989/19) (20 Dec 2026).
- **REPORTED — 5.8/5.9:** AnimBank foliage wind doubled its buffer on render-state rebuilds and crashed; only an engine source patch was reported [43](https://forums.unrealengine.com/t/2885751) (21 Dec 2026).
- **REPORTED — 5.9:** Instanced skinned meshes using AnimSequenceTransformProviderData crashed with a Physics Asset; Bounds Quality = Conservative avoided it [44](https://forums.unrealengine.com/t/2856855) (16 Nov 2026).
- **REPORTED — 5.8:** Epic staff linked some Dynamic Wind CPU cost to a synchronous provider callback and described changes in 5.9; no setting was given [45](https://forums.unrealengine.com/t/2884848) (13–20 Nov 2026).

## 5. What I couldn't find or confirm

- Any combined benchmark of this mix on an RTX 3090 Ti, at 4K or otherwise.
- Measured costs for grass shells, and a first-hand turf-to-timber edge.
- A recent first-hand Unreal 5.8/5.9 thatch breakdown or measured wet-timber values.
- A number of crowd variants that eliminates noticed copies, memory per outfit, or 7-versus-14 timings.
- The full text of the 5.8 and 5.9 release notes: the retrieved pages omitted their rendering sections. The 5.8 page redirected to 5.9.
- Reddit text was readable through the web reader, but it showed no authors for two posts; a separate request returned 403. Only search excerpts were available for the two crowd-perception sources [28](https://www.scss.tcd.ie/rachel.mcdonnell/papers/Siggraph08.pdf) (May 2008) [30](https://www.diva-portal.org/smash/get/diva2:1464530/FULLTEXT01.pdf) (7 Sep 2020).
- Vendors' large crowd and shell figures are unverified [36](https://forums.unrealengine.com/t/2886474) (23 Dec 2026) [46](https://forums.unrealengine.com/t/2846211) (28 Oct 2026) [14](https://forums.unrealengine.com/t/2877570) (5 Dec 2026).

## RESEARCH BRIEF

**Question:** How can a realistic UE 5.9 outdoor scene render turf banks, thatch and wet timber efficiently at 3–10 m, vary 100–200 nearby baked-animation people, and separate one character from a dark background?

**Key findings:**
- VERIFIED — Opaque geometry avoids much of the cost of masked Nanite foliage; Nanite Foliage remains experimental in 5.9. [1](https://medium.com/%40shinsoj/notes-on-foliage-in-unreal-5-3522b6eb159f) (25 Oct 2024); [2](https://dev.epicgames.com/documentation/unreal-engine/nanite-foliage?application_version=5.9) (accessed 29 Dec 2026)
- VERIFIED — TSR thin-geometry detection helps grass and straw silhouettes but not normal-map moiré or uniform parallel detail. [16](https://dev.epicgames.com/documentation/unreal-engine/thin-geometry-detection-with-temporal-super-resolution?lang=en-US) (accessed 29 Dec 2026); [17](https://x.com/alexctraining/status/2084285705438601301) (3 Aug 2026)
- VERIFIED — Thatch artists use detailed straw over a solid base roof. [10](https://www.youtube.com/watch?v=SYOqqZE85M8) (11 Feb 2021); [9](https://tommartyn.artstation.com/blog/mY38/thatch-roof-stable-asset-creation-for-ue4) (6 Jul 2020)
- REPORTED — No measured wet-timber roughness values found; damp surfaces can darken without becoming fully glossy. [22](https://github.com/brugr9/Wetness) (2023)
- VERIFIED — Shared bone animation supports different outfits on one skeleton. [31](https://dev.epicgames.com/community/learning/tutorials/daE9/unreal-engine-baking-out-vertex-animation-in-editor-with-animtotexture) (25 Feb 2023); [4](https://www.youtube.com/watch?v=h_dJtk3BCyg) (14 Jun 2022)
- SPECULATION — 14 kinds under 100 MB depends on sharing animation and limiting surface textures: unique 2K sets alone calculate to about 149 MiB. [37](https://dev.epicgames.com/community/learning/tutorials/Vxk9/unreal-engine-bcn-texture-compression-guide) (30 Jan 2026)
- REPORTED — Epic kept its closest Matrix crowd characters as full skeletal meshes; no measured close-up test of 120 VAT people was found. [4](https://www.youtube.com/watch?v=h_dJtk3BCyg) (14 Jun 2022)
- REPORTED — 5.9 WPO TSR ghosting after map load; reported workaround `r.Velocity.ForceOutput=1`. [5](https://forums.unrealengine.com/t/2885669) (21 Dec 2026)
- REPORTED — Lighting Channels can light only one character, affecting direct lighting on opaque materials. [39](https://dev.epicgames.com/documentation/unreal-engine/using-lighting-channels-in-unreal-engine?lang=en-US) (accessed 29 Dec 2026)

**Open questions:** What does the combined scene cost at the target resolution on the RTX 3090 Ti? Does the 5.9 TSR ghosting affect this crowd? What wet-wood values hold up on an ordinary monitor? How many varied people are enough when tested with viewers?

**Confidence:** Medium for the general techniques; low for 5.9-specific faults, which mostly rest on single user reports, and for memory and performance at close range.

## Sources

1. Iri Shinsoj foliage notes — 25 Oct 2024 as shown on page — https://medium.com/%40shinsoj/notes-on-foliage-in-unreal-5-3522b6eb159f
2. Epic Nanite Foliage, 5.9 docs — accessed 29 Dec 2026 — https://dev.epicgames.com/documentation/unreal-engine/nanite-foliage?application_version=5.9
3. Lei Wu custom skeleton VAT — 7 Jan 2026, edited 24 Jan 2026 — https://leiwu.co/posts/skeleton-vat-pipeline/
4. Epic Matrix Awakens characters talk — 14 Jun 2022 — https://www.youtube.com/watch?v=h_dJtk3BCyg
5. AycaAvc 5.9 WPO velocity — 21 Dec 2026 — https://forums.unrealengine.com/t/2885669
6. Reddit grass comparison — 26 Aug 2025 — https://www.reddit.com/r/UnrealEngine5/comments/1n090tc/optimizing_ue5_grass_with_nanite_from_alpha/
7. Ciprian_Stanciu tessellation and WPO — 20 Dec 2026 — https://forums.unrealengine.com/t/2163989/19
8. Dangetsu-PK moving foliage shadows — 23–24 Dec 2026 — https://forums.unrealengine.com/t/2886636
9. Tom Martyn thatch stable — 6 Jul 2020 — https://tommartyn.artstation.com/blog/mY38/thatch-roof-stable-asset-creation-for-ue4
10. Jakob Keudel thatched roofs — 11 Feb 2021 — https://www.youtube.com/watch?v=SYOqqZE85M8
11. Franek Leszczynski fisherman house — 1 Nov 2025 — https://gamesartist.co.uk/fisherman-house/
12. Reddit hybrid crowd — 6 Nov 2026 — https://www.reddit.com/r/unrealengine/comments/1xp0fr7/instanced_skinned_mesh_crowds_that_switch_to/
13. Epic working with Nanite content, 5.9 docs — accessed 29 Dec 2026 — https://dev.epicgames.com/documentation/unreal-engine/working-with-naniteenabled-content?lang=en-US
14. kurigosh ShellFur — 5 Dec 2026 — https://forums.unrealengine.com/t/2877570
15. Epic Virtual Shadow Maps — accessed 29 Dec 2026 — https://dev.epicgames.com/documentation/unreal-engine/virtual-shadow-maps-in-unreal-engine?lang=en-US
16. Epic TSR thin geometry detection — accessed 29 Dec 2026 — https://dev.epicgames.com/documentation/unreal-engine/thin-geometry-detection-with-temporal-super-resolution?lang=en-US
17. Alex Coulombe on X — 3 Aug 2026 — https://x.com/alexctraining/status/2084285705438601301
18. Arjun Perayil mountain cabin — 27 Oct 2026 — https://80.lv/articles/building-a-stylized-mountain-cabin-with-modular-assets-and-custom-shaders
19. Ghost decaying thatched house — 19 Jul 2023 — https://gamesartist.co.uk/decaying-thatched-house/
20. Tim Stullich temporal quality guide — 30 Sep 2025, updated 13 Nov 2025 — https://dev.epicgames.com/community/learning/tutorials/mjo7/unreal-engine-temporal-quality-guide
21. Cédric Van Huffelen wet materials — undated, accessed 29 Dec 2026 — https://www.shaderic.com/projects/realistic_material_wetness/
22. Roland Bruggmann wetness notes summarising Andrew Brinck — 2023 — https://github.com/brugr9/Wetness
23. Daniil Kazantsev wooden floor — 5 Dec 2025 — https://gamesartist.co.uk/wooden-floor/
24. Epic physically based materials — accessed 29 Dec 2026 — https://dev.epicgames.com/documentation/unreal-engine/physically-based-materials-in-unreal-engine?lang=en-US
25. Tom Looman 5.8 performance highlights — 5 Aug 2026 — https://tomlooman.com/unreal-engine-5-8-performance-highlights/
26. Epic 5.9 announcement — 10 Dec 2026 — https://www.unrealengine.com/news/unreal-engine-5-9-is-now-available
27. Epic Substrate overview — accessed 29 Dec 2026 — https://dev.epicgames.com/documentation/en-us/unreal-engine/overview-of-substrate-materials-in-unreal-engine?lang=en-US
28. McDonnell et al. crowd variety study — May 2008 — https://www.scss.tcd.ie/rachel.mcdonnell/papers/Siggraph08.pdf
29. Kaley Cho crowd reactions — 10 Jun 2026 — https://80.lv/articles/6-000-agents-on-one-game-thread-novel-high-performance-framework-for-gpu-driven-crowd-systems
30. University thesis on crowd clone detection — 7 Sep 2020 — https://www.diva-portal.org/smash/get/diva2:1464530/FULLTEXT01.pdf
31. Stephen Phillips AnimToTexture — 25 Feb 2023, updated 3 Mar 2026 — https://dev.epicgames.com/community/learning/tutorials/daE9/unreal-engine-baking-out-vertex-animation-in-editor-with-animtotexture
32. Tec AnimToTexture attachments — 12 Jun 2024 — https://forums.unrealengine.com/t/1900978
33. Henry Faulkner MetaHuman crowds, Unreal Fest 2026 — 18 Jul 2026 — https://www.youtube.com/watch?v=wQoa1j4Rgss
34. VBarataBLab hiding instances — 21 Aug 2025 — https://forums.unrealengine.com/t/hiding-instances/2660348/6
35. Berker84 multiple static meshes — 7 May 2025 — https://forums.unrealengine.com/t/2495702
36. FilipeTessaro crowd toolkit — 23 Dec 2026 — https://forums.unrealengine.com/t/2886474
37. Slava_Go texture compression guide — 30 Jan 2026, updated 24 Feb 2026 — https://dev.epicgames.com/community/learning/tutorials/Vxk9/unreal-engine-bcn-texture-compression-guide
38. Lei Wu crowd system — 7 Nov 2025, edited 17 Jan 2026 — https://leiwu.co/posts/unreal-engine-crowd-system/
39. Epic lighting channels — accessed 29 Dec 2026 — https://dev.epicgames.com/documentation/unreal-engine/using-lighting-channels-in-unreal-engine?lang=en-US
40. Radiator Blog, How To Light A Level, GDC 2018 — 31 Mar 2018 — https://www.blog.radiator.debacle.us/2018/03/gdc-2018-how-to-light-level-slides-and.html
41. Sadik Haque fishing scene — 28 Dec 2026 — https://gamesartist.co.uk/fishing-with-an-old-friend/
42. Adelyn Sultan windmill — 27 Nov 2025 — https://80.lv/articles/breakdown-setting-up-a-detailed-windmill-environment-in-3d
43. ExcellentArm3163 AnimBank leak — 21 Dec 2026 — https://forums.unrealengine.com/t/2885751
44. Byykt instanced skinned mesh crash — 16 Nov 2026 — https://forums.unrealengine.com/t/2856855
45. Alex Peterson Nanite foliage wind — 13–20 Nov 2026 — https://forums.unrealengine.com/t/2884848
46. devPxsl Ultimate Crowd Renderer — 28 Oct 2026 — https://forums.unrealengine.com/t/2846211
