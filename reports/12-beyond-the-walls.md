# Brief 12: A world beyond the walls
*Research for Troy Greenaway, 28 December 2026. Labels: VERIFIED (several solid sources), REPORTED (one source), SPECULATION (inference). Link marks: *verified* = opened and it says so; *reported* = secondary only; *guessed* = unchecked. [Numbers] point to section 7.*

## Push-backs first
- **A painted or photographed sky suits dynamic light poorly.** Its clouds are fixed and its sun baked in, so shadows disagree if the light changes. Sky Light real-time capture reads Sky Atmosphere, Volumetric Clouds, height fog and sky domes tagged *Is Sky* [9]. A custom sky material with *Is Sky* "disables contribution from aerial perspective" of the Sky Atmosphere [8] (VERIFIED, UE 5.9 docs). Usable for a fixed time of day with the sun matched by hand, but no moving clouds.
- **A northern fort pit is plausible, but not every fort had one.** Newstead (Trimontium) has "the most northerly amphitheatre discovered in the Roman Empire": central area 37 m by 30 m, around 1,500 spectators [15] (REPORTED). Chester's first arena dates from the AD 70s [17]; Caerleon's was "built around AD 90", wooden benches, up to 6,000 [18] (VERIFIED). Tomen y Mur's small enclosure is read as a training arena; "no conclusive archaeological evidence" shows professional gladiators there [19] (REPORTED). Treat it as an earth-and-timber banked oval, not stone; professional games there in AD 96 are unconfirmed.
- **Capua's "first arena" is the older republican amphitheatre.** It lies "immediately south-west" of the imperial one; both sit "immediately before the north-west corner of the city wall". Outer long axis "estimated at max. 100 m"; arena and lower seats dug into the ground, top seats on radial vaulted walls [20] (REPORTED). The big amphitheatre (169.9 × 139.9 m) was restored by Hadrian and dedicated by Antoninus Pius [21]. Wikipedia says "c.100 AD", but many date it around AD 100 on earlier ruins [22]. In AD 96 the big one may not have stood; the city wall was probably close in view (SPECULATION).
- **Pre-79 Vesuvius was not today's double peak.** Strabo: the summit was "a great part of which is level, but wholly sterile", ash-coloured [24] (VERIFIED). The House of the Centenary fresco shows "a single vineyard-covered peak", but some scholars reject this and it "should not be taken as a record" [25] (REPORTED). About 1,300 m high before AD 79, per a secondary answer citing Cioni et al. 1999 [26] (REPORTED). A travel site gives 46 km from Santa Maria Capua Vetere to Vesuvius [27] (REPORTED, weak). Expect a low, pale, hazy silhouette (SPECULATION).

## 1. What to do, in ten lines
1. Three depth bands beyond the rim: real geometry near, simplified geometry middle, painted or impostor shapes furthest; hide changes with haze (SPECULATION; haze tools VERIFIED [3][7]).
2. Put solid shapes over the rim: seating top, roofs, towers, walls, trees (SPECULATION that this makes it feel part of a town).
3. Use the engine sky: Sky Atmosphere, Volumetric Cloud, Directional Light with *Atmosphere Sun Light*, Sky Light in real-time capture [6][8][9].
4. Enable *Cast Cloud Shadows* on the sun so cloud shadows move over the ground [6] (VERIFIED).
5. Use Exponential Height Fog for distance haze; add Volumetric Fog only for light shafts, as it costs more [4] (VERIFIED).
6. Keep a Poly Haven CC0 HDRI [31] as reference or fallback, not the main sky, unless time of day is fixed.
7. Make far mountains and towns as Blender blockouts rendered from the player's eye line, on far cards or a cylinder (SPECULATION; tools VERIFIED [28][29]).
8. Add a few moving signs of life beyond the rim (smoke, birds, flags), with varied timing (SPECULATION; no sourced count).
9. Match history: turf/earth rampart, timber towers, *vicus* outside the gates [14][16]; republican arena by the wall [20]; flattish Vesuvius [24].
10. Measure before and after with \`stat gpu\` [13].

## 2. Exact steps for Unreal Engine 5.9 and Blender 5.3.1
**Budget:** "7 thousandths of a second" is 7 ms. I read "a few tenths of one" as a few tenths of 1 ms (SPECULATION on wording).

**Sky and clouds (UE 5.9 docs)**
1. Place Sky Atmosphere, Directional Light, Sky Light. Enable *Atmosphere Sun Light* on the Directional Light [8].
2. Rotate the sun with **Ctrl + L** + mouse [8].
3. Place a Volumetric Cloud. Default material \`m_SimpleVolumetricCloud_Inst\` is in \`Engine/EngineSky/VolumetricClouds\`; make your own instance [5].
4. Move clouds with *Layout_WindControls* (wind per world axis) [5].
5. Enable *Cast Cloud Shadows* on the Directional Light [6]. For cheaper shadows, untick *Ray March Volume Shadow* on the material's *Volumetric Advanced Material Output* node to use Beer shadow maps, "faster to render" [6].
6. Cost controls: lower *View Sample Count Scale*; raise *Stop Tracing Transmittance Threshold*; limit multi-scattering octaves (default single scattering, max two) [1][6].
7. Sky Light: Stationary or Movable, enable *Real Time Capture* ("9-frames time slicing"). It does not support Volumetric Fog [9].

**Photographed sky**
- Sky Light *Source Type* = *SLS Specified Cubemap*; *Source Cubemap Angle* rotates it. Source Type can't change while Real Time Capture is on [9].
- Show it on a sky-dome mesh with an unlit material; *Is Sky* removes aerial perspective on it [8].
- Rotate the Directional Light so shadows agree with the brightest spot in the panorama [10] (REPORTED, third-party guide).
- HDRI Backdrop is a product-visualisation plugin [11], not designed as a game sky (SPECULATION).

**Haze (UE 5.9 docs)**
- Place Actors > Visual Effects > Exponential Height Fog. *Fog Density*, *Fog Height Falloff* (smaller = taller, softer). *Start Distance* keeps fog off the foreground and can cut cost [3].
- *Fog Cutoff Distance* excludes distant elements, "useful for excluding skyboxes that already have fog baked into them" [3].
- *Volumetric Fog* ignores Start Distance, Fog Max Opacity and Fog Cutoff Distance, and can't exactly match height fog far away [3][4].
- Project Settings > Engine > Rendering > Optimizations > *Support Sky Atmosphere Affecting Height Fog* (restart needed) [7].
- *Aerial Perspective Start Depth* is "by default ... 100 meters" [7].
- Local Fog Volumes add local fog patches, cheaper than volumetric fog [12].
- **Starting values for a wet northern morning and hot southern day: not found.** None invented.

**Middle and far distance**
- Impostor Baker: Edit > Plugins > *ImpostorBaker* (BUILT-IN > Mesh); right-click Static Mesh > Scripted Asset Actions > Impostor Baker. Types: Full Sphere, Upper Hemisphere, Traditional Billboards. Fortnite uses 12 × 12 = 144 frames for distant foliage [2].
- World Partition HLODs merge distant actors into proxies [13b]; only for World Partition levels.
- Source's "3D skybox": distant geometry at 1/16 scale that "properly parallax[es]" [34] (REPORTED).

**Blender 5.3 manual**
1. Block out mountain or town from simple shapes.
2. Camera > Panoramic > *Equirectangular* renders 360° × 180°, usable as an environment texture [29]. A perspective camera suits a single view (SPECULATION).
3. Bake lighting: Cycles *Bake Type: Combined* [28].
4. Paint over in Texture Paint; brush *Stencil* mapping "is the ideal option for ... projection painting" [30]. *Clone* copies from a chosen image [30b].
5. Export and place on a card or cylinder in UE (material choice not checked).

## 3. The best free tools and functions
| Tool | Use | Licence | Sell a game? |
|---|---|---|---|
| Sky Atmosphere, Volumetric Cloud, Height Fog, Local Fog Volumes, Impostor Baker, HLOD | Sky, haze, far geometry | Unreal Engine EULA, 5% royalty above $1M lifetime gross [32][33] | Yes |
| Blender 5.3.1 | Blockouts, panoramas, baking, paint | GPL; art output "not covered by the GPL" [35] | Yes |
| Poly Haven HDRIs | Photographed skies | CC0, commercial use allowed [31] | Yes |
| Fab / Quixel Megascans | Scans, cliffs | Fab Standard License: commercial use allowed, no standalone resale [36] | Yes |

## 4. Specialist words for AI prompts
- **Depth layering (foreground/midground/background):** three detail bands; plain requests omit the middle.
- **Parallax:** near things slide past far ones as the camera moves; often omitted.
- **Aerial perspective:** distance turns paler and bluer.
- **3D skybox:** scaled distant geometry around a level [34].
- **Impostor / billboard:** card showing pre-rendered views [2].
- **HLOD proxy:** merged distant meshes [13b].
- **Matte painting / set extension:** painted distance [38][39].
- **Equirectangular HDRI / sky dome:** 360° sky image [29].
- **Volumetric cloud, Beer shadow map, cloud shadow** [6].
- **Exponential height fog, volumetric fog, aerial perspective start depth** [3][7].
- **Is Sky flag** [8]. **World Position Offset / SimpleGrassWind:** vertex wind for flags and cloth [37].

Example requests:
1. "In Unreal Engine 5.9, set up Sky Atmosphere, a Volumetric Cloud with slow wind, a Directional Light with Atmosphere Sun Light and Cast Cloud Shadows, and a real-time-capture Sky Light. Keep added GPU cost small and tell me how to measure it."
2. "For a third-person arena, build three depth bands beyond the rim: full geometry near, simplified meshes in the middle, painted cards far away. Blend bands with exponential height fog and say where each band starts."
3. "In Blender 5.3, block out a distant Roman town and a flat-topped mountain, render from the player's eye line with lighting baked, paint haze into the distance, and export a card texture for Unreal."

## 5. Mistakes AI makes
- **Painted sky with moving sun.** Shadows point away from the sky's bright spot. Ask for Sky Atmosphere + Volumetric Clouds, or fixed time of day with matched sun.
- **Is Sky material loses haze.** Sky stays saturated while land pales. Check height fog reach and *Fog Cutoff Distance* [3][8].
- **Volumetric fog everywhere.** GPU time jumps: Epic cites 1 ms on PS4 High, 3 ms on GTX 970 Epic (older hardware) [4]. Ask for height fog first.
- **Flat middle band.** When strafing, rim and town behind move together. Ask for real or simplified geometry there [34].
- **Modern Vesuvius.** Two peaks. Ask for a broad, largely flat, bare summit [24].
- **Big Capua amphitheatre in AD 96.** Tall arcaded façade. Ask for the republican arena, partly dug in, near the wall [20].
- **Stone arena in the north.** Masonry tiers. Ask for an earth-and-timber banked oval [15][18].
- **Unsourced numbers.** Ask for source and version.

## 6. How to check it worked (ten minutes)
1. Turn a full circle at the centre. **Pass:** solid shapes above the rim in most directions; sky not one flat colour.
2. Strafe about 5 m. **Pass:** rim, middle roofs and far hills slide at different rates.
3. Watch the sky 60 seconds. **Pass:** clouds drift slowly and their ground shadows move the same way.
4. Compare shadow direction with the sky's bright side. **Pass:** they agree.
5. Look at far hills. **Pass:** paler and bluer than the rim, no hard line between bands.
6. \`stat gpu\` before and after [13]. **Pass:** added GPU time within a few tenths of 1 ms. (\`profilegpu\` is named in Epic's fog docs [4].)
7. Watch smoke and flags two minutes. **Pass:** no obvious repeated rhythm (SPECULATION as criterion).

## Findings for brief questions 1, 2, 6 and 7
- **Q1:** No sourced band-switch distances or "enough" parallax. Distant 3D geometry parallaxes; flat skyboxes do not [34].
- **Q2:** *Gladiator* (2000) extended the Colosseum set into "a city that stretches to the horizon", with CG pigeons [40]. *Gladiator II* dressed a "kit of parts" of hills and buildings into backgrounds [38]. *Pompeii* (2014) built part of the stands and extended nearly every shot with CG [39]. *Spartacus* used 360° backgrounds, "mostly sky with some mountains in one direction" [41]. Big-budget film/TV references: looks, not costs (hype flag). I could not verify five games with sourced rim height, density or movement; rim content is SPECULATION.
- **Q6:** SimpleGrassWind moves vertices by wind strength and speed [37]. No sourced count of birds, flags or smoke, or loop test.
- **Q7 fort:** early British forts had earth or turf ramparts, sometimes timber-framed, with timber breastwork; outer ditches; towers at gates, corners and sometimes intervals; four gates [14] (REPORTED). Antonine Wall turf rampart estimated at minimum about 3 m, walkway and palisade assumed [23] (REPORTED; a wall, not a fort). *Vici* held traders, craftsmen, inns, families, plus baths, temples, workshops, cemeteries [14]. Vindolanda Period II is c. AD 90–100; a late first-century roundhouse was wattle and daub with birch uprights; walls elsewhere "boarded or wattle and daub" [16] (REPORTED, 2014 report). Newstead is named for the three-peaked Eildon Hills [15b] (REPORTED), a natural far backdrop (SPECULATION).

## Could not confirm
- Band-switch distances and needed parallax.
- Epic default or recommended fog values; values for wet northern morning or hot southern day.
- Volumetric cloud cost on an RTX 3090 Ti; Epic gives only an illustrative 0.6 ms for "Sky and Cloud" [6].
- Five games with sourced rim details; counts of life signs; loop visibility.
- Whether the big Capua amphitheatre existed in AD 96; professional games in northern arenas then.
- Exact pre-79 Vesuvius profile; straight-line Capua–Vesuvius distance; Capua's roofline and wall height from the republican arena.
- Blender 5.3.1 specifics beyond the 5.3 manual; UE steps not run in the editor.
- X search gave no useful technical posts.

## 7. Links, with dates
1. Volumetric Cloud Component Properties, UE 5.9 docs, accessed 28 Dec 2026. https://dev.epicgames.com/documentation/unreal-engine/volumetric-cloud-component-properties-in-unreal-engine?lang=en-US — *verified*
2. Impostor Baker Plugin, UE 5.9 docs, accessed 28 Dec 2026. https://dev.epicgames.com/documentation/unreal-engine/impostor-baker-plugin-in-unreal-engine?lang=en-US — *verified*
3. Exponential Height Fog, UE 5.9 docs, accessed 28 Dec 2026. https://dev.epicgames.com/documentation/unreal-engine/exponential-height-fog-in-unreal-engine?lang=en-US — *verified*
4. Volumetric Fog, UE 5.9 docs, accessed 28 Dec 2026. https://dev.epicgames.com/documentation/unreal-engine/volumetric-fog-in-unreal-engine?lang=en-US — *verified*
5. Volumetric Cloud Material, UE 5.9 docs, accessed 28 Dec 2026. https://dev.epicgames.com/documentation/unreal-engine/volumetric-cloud-material-in-unreal-engine?lang=en-US — *verified*
6. Volumetric Cloud Component, UE 5.9 docs, accessed 28 Dec 2026. https://dev.epicgames.com/documentation/unreal-engine/volumetric-cloud-component-in-unreal-engine?lang=en-US — *verified*
7. Sky Atmosphere Component Properties, UE 5.9 docs, accessed 28 Dec 2026. https://dev.epicgames.com/documentation/unreal-engine/sky-atmosphere-component-properties-in-unreal-engine?lang=en-US — *verified*
8. Sky Atmosphere Component, UE 5.9 docs, accessed 28 Dec 2026. https://dev.epicgames.com/documentation/unreal-engine/sky-atmosphere-component-in-unreal-engine?lang=en-US — *verified*
9. Sky Lights, UE 5.9 docs, accessed 28 Dec 2026. https://dev.epicgames.com/documentation/unreal-engine/sky-lights-in-unreal-engine?lang=en-US — *verified*
10. HDRI in Unreal Engine, HDRI Skybox guide, accessed 28 Dec 2026. https://www.hdriskybox.com/guides/hdri-in-unreal-engine/ — *verified*
11. HDRI Backdrop, UE 5.9 docs, accessed 28 Dec 2026. https://dev.epicgames.com/documentation/unreal-engine/hdri-backdrop-visualization-tool-in-unreal-engine?lang=en-US — *verified*
12. Local Fog Volumes, UE 5.9 docs, accessed 28 Dec 2026. https://dev.epicgames.com/documentation/unreal-engine/local-fog-volumes-in-unreal-engine — *verified*
13. Stat Commands, UE 5.9 docs, accessed 28 Dec 2026. https://dev.epicgames.com/documentation/unreal-engine/stat-commands-in-unreal-engine — *verified*
13b. World Partition HLOD, UE 5.9 docs, accessed 28 Dec 2026. https://dev.epicgames.com/documentation/unreal-engine/world-partition-hierarchical-level-of-detail-in-unreal-engine — *verified*
14. Roman Fort Architecture, Roman-Britain.org, accessed 28 Dec 2026. https://www.roman-britain.co.uk/military/roman-fortresses-forts-and-camps/the-structure-of-a-roman-fort/ — *verified*
15. Trimontium Amphitheatre, Trimontium Museum, accessed 28 Dec 2026. https://www.trimontium.co.uk/archive-item/trimontium-amphitheatre-newstead-scottish-borders/ — *verified*
15b. Trimontium Roman Fort, Trimontium Museum, accessed 28 Dec 2026. https://www.trimontium.co.uk/archive-item/trimontium-roman-fort/ — *verified*
16. Blake, Vindolanda vicus excavations 2007–2012, 2014. https://www.vindolanda.com/Handlers/Download.ashx?IDMF=c02a5558-39c2-48b5-a24b-81c73c865bcc — *verified*
17. Chester Roman Amphitheatre, Roman-Britain.org, accessed 28 Dec 2026. https://www.roman-britain.co.uk/places/chester-roman-amphitheatre/ — *verified*
18. Caerleon Roman Amphitheatre, Cadw, accessed 28 Dec 2026. https://cadw.gov.wales/visit/places-to-visit/caerleon-amphitheatre — *verified*
19. Tomen y Mur arena, Roman-Britain.org, accessed 28 Dec 2026. https://www.roman-britain.co.uk/places/tomen-y-mur-arena-or-amphitheatre/ — *verified*
20. Capua, republican amphitheatre, amphi-theatrum.de, accessed 28 Dec 2026. https://amphi-theatrum.de/2081.html — *verified*
21. Capua, imperial amphitheatre, amphi-theatrum.de, accessed 28 Dec 2026. https://amphi-theatrum.de/2082.html — *verified*
22. Amphitheatre of ancient Capua, Wikipedia, accessed 28 Dec 2026. https://en.wikipedia.org/wiki/Amphitheatre_of_ancient_Capua — *verified*
23. Antonine Wall rampart, ScARF, accessed 28 Dec 2026. https://scarf.scot/thematic/theantoninewall/3-understanding-the-wall/3-4-the-linear-barrier/ — *verified*
24. Strabo, Geography 5.4.8, Perseus, accessed 28 Dec 2026. https://www.perseus.tufts.edu/hopper/text?doc=Perseus%3Atext%3A1999.01.0239%3Abook%3D5%3Achapter%3D4%3Asection%3D8 — *verified*
25. House of the Centenary, Wikipedia, edited 19 Jun 2026. https://en.wikipedia.org/wiki/House_of_the_Centenary — *verified*
26. Earth Science Stack Exchange, pre-79 Vesuvius height, answered 27 Sep 2017. https://earthscience.stackexchange.com/questions/12333/how-high-was-mount-vesuvius-mount-somma-before-it-erupted-in-ad-79 — *verified*
27. Santa Maria Capua Vetere to Vesuvius, fromto.travel, accessed 28 Dec 2026. https://fromto.travel/en/italy/ka-santa-maria-capua-vetere/ka-vesuvius — *verified*
28. Render Baking, Blender 5.3 Manual, accessed 28 Dec 2026. https://docs.blender.org/manual/en/latest/render/cycles/baking.html — *verified*
29. Cameras, Blender 5.3 Manual, accessed 28 Dec 2026. https://docs.blender.org/manual/en/latest/render/cycles/object_settings/cameras.html — *verified*
30. Brush Texture, Blender 5.3 Manual, accessed 28 Dec 2026. https://docs.blender.org/manual/en/latest/sculpt_paint/brush/texture.html — *verified*
30b. Texture Paint Brushes, Blender 5.3 Manual, accessed 28 Dec 2026. https://docs.blender.org/manual/en/latest/sculpt_paint/texture_paint/brushes.html — *verified*
31. Poly Haven licence, accessed 28 Dec 2026. https://polyhaven.com/license — *verified*
32. Unreal Engine licensing, accessed 28 Dec 2026. https://www.unrealengine.com/en-US/license — *verified*
33. EULA changes with 5.9, Epic, 10 Dec 2026. https://www.unrealengine.com/news/whats-changing-in-the-unreal-engine-eula-with-5-9 — *verified*
34. 3D Skybox, Valve Developer Community, archived copy, accessed 28 Dec 2026. https://web.archive.org/web/2024/https://developer.valvesoftware.com/wiki/3D_Skybox — *verified*
35. GPL for artists, Blender archive, accessed 28 Dec 2026. https://archive.blender.org/www/education-help/faq/gpl-for-artists/ — *verified*
36. Fab Standard License, accessed 28 Dec 2026. https://www.fab.com/eula?lang=en — *verified*
37. World Position Offset Material Functions, UE 5.9 docs, accessed 28 Dec 2026. https://dev.epicgames.com/documentation/unreal-engine/world-position-offset-material-functions-in-unreal-engine — *verified*
38. Banding Together Once Again for Gladiator II, VFX Voice, accessed 28 Dec 2026. https://vfxvoice.com/banding-together-once-again-for-gladiator-ii/ — *verified*
39. Pompeii, Chris MacLean, Art of VFX, 27 Feb 2014. https://www.artofvfx.com/pompeii-chris-maclean-cg-supervisor-mr-x/ — *verified*
40. Gladiator production design, Live Design, 1 Jul 2000. https://www.livedesignonline.com/circus-maximus-production-designer-arthur-max-takes-filmgoers-to-arena-gladiator — *verified*
41. Behind the environments of Spartacus, fxphd, 11 Dec 2013. https://www.fxphd.com/fxblog/behind-the-environments-of-spartacus/ — *verified*

---

## RESEARCH BRIEF
**Question:** How can two closed arenas (northern fort pit; Capua with distant Vesuvius) show a believable world beyond the rim, cheaply, in UE 5.9?

**Key findings**
- Sky Atmosphere + Volumetric Cloud + sun with Atmosphere Sun Light and Cast Cloud Shadows + real-time Sky Light; painted or photographed sky suits only fixed time of day. VERIFIED. [6][8][9]
- Height fog first; volumetric fog costlier (1 ms PS4 High, 3 ms GTX 970 Epic, old hardware). VERIFIED. [3][4]
- Distant 3D geometry gives parallax; flat skyboxes do not. REPORTED. [34] Impostor Baker and HLODs built in. VERIFIED. [2][13b]
- Northern amphitheatres: Newstead 37 × 30 m, ~1,500 seats; Chester AD 70s; Caerleon c. AD 90. VERIFIED/REPORTED. [15][17][18]
- Capua's first arena is the republican one, SW of the imperial one, by the NW city wall, outer axis max ~100 m. REPORTED. [20]
- Pre-79 Vesuvius: largely flat, barren summit (Strabo); single peak disputed. VERIFIED/REPORTED. [24][25]
- Licences allow sale: UE EULA, Blender GPL output, Poly Haven CC0, Fab Standard. VERIFIED. [31][32][35][36]

**Open questions:** band-switch distances; fog starting values; cloud cost on RTX 3090 Ti; game references for rim content; life-sign counts; big Capua amphitheatre date.

**Confidence:** Medium for engine steps and history; low for distances, costs and counts.
