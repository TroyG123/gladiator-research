# Brief 40: making MetaHuman hair and beard cheaper to draw in UE 5.9

**Written:** 1 January 2027 (UK time). **Labels:** VERIFIED (several solid sources), REPORTED (one source), SPECULATION. Links at the end are marked *verified* (I opened the page) or *reported* (seen only in a search excerpt).

**Pushback:** the only per-head measurement I found puts top-LOD strands at **about 10 ms** (RTX 4070, 1080p) and cards at **0.15 ms**. A 1 ms budget with close-up strands looks unlikely even on a 3090 Ti. It is one vendor's figure, so measure your own head.

## 1. Three things that matter most

1. **Measure strands against cards on your own groom:** the vendor figures are 10.13 ms for strand LOD0 and 0.15 ms for card LOD2 [fab]. Use `stat gpu` / `profilegpu` with the groom on and off [stray]. REPORTED.
2. **Cut strand stages you don't need:** on card and far LODs, set **Binding Type = Rigid** with no simulation and no RBF [scal][cards]. Set `r.HairStrands.Shadow.CastShadowWhenNonVisible 0` and `r.HairStrands.SkyAO 0` (Epic: "significant cost", "barely noticeable"). Set `r.HairStrands.SkyLighting.IntegrationType 2` [scal]. VERIFIED.
3. **Voxel shadow settings trade cost against noise:** VoxelWorldSize 0.6 with `Raymarching.SteppingScale` 2 produced noisy shadows. The MetaHuman values (0.1 / 0.5) fixed it [noise]. Epic's quality preset uses 0.1 / 1 [req]. REPORTED.

## 2. Measured costs

- **Per head, UE 5.8.3, RTX 4070, 1080p, 1/5/10 heads:** strand LOD0 10.13 / 40.46 / 79.01 ms; card LOD2 0.15 / 0.30 / 0.49 ms; card LOD4 0.15 / 0.24 / 0.35 ms [fab]. REPORTED. **Hype flag:** this is a paid-product listing with an unpublished method, and the grooms are haircuts, not beards.
- **CPU render thread, 50 MetaHumans with cards, UE 5.7:** skinned binding 10.42 ms, Rigid 8.50 ms, no binding 5.44 ms [rt]. REPORTED. This matters mostly for crowds.
- **Card interpolation, 50+ grooms:** over 2 ms; Epic's fix is Rigid binding, no sim/RBF [cards]. REPORTED.
- **Not in Unreal (hype check):** a custom renderer with 100k strands took 16.8 ms in sun on an RTX 5060 Ti [jetha]; a Mac study timed whole frames [dev3].
- **Not found:** 60k short hair plus a beard on a 3090 Ti, or any hair cost in ms from Epic.

## 3. What brings the most (Epic docs; savings mostly unmeasured)

- **Change geometry by distance:** each hair group has up to 8 LODs, each with its own geometry (Strands, Cards or Meshes), screen size and binding [lod]. MetaHuman grooms follow LODSync [mhlod]. This is the biggest measured saving (case 1). Look cost: single strands are lost.
- **Auto LOD:** LOD Mode = Auto thins curves as the groom gets smaller on screen. Raise **Auto LOD Bias** if the thinning shows [lod].
- **Fewer, thicker strands:** use Curve/Vertex Decimation [lod]. Epic's tutorial raises strand width from 0.01 to 0.015–0.02 against a "too transparent" look [tut]. Not measured.
- **Cards from the groom:** the Hair Card Generator builds layers for coverage, mid, top and flyaways [hcg].
- **Shadows:** turn off voxelization per asset and let key lights opt in to Deep Opacity Shadow. Raise `r.HairStrands.Voxelization.Raymarching.SteppingScale` for cheaper but coarser shadows. `r.Shadow.Virtual.SMRT.SamplesPerRayHair` (default 1) gives less VSM noise for more cost [scal]. The world-size setting is `r.HairStrands.Voxelization.Virtual.VoxelWorldSize`, default 0.3 [tut]; Epic's page misnames it.
- **Rasterisation:** `r.HairStrands.Visibility.MSAA.SamplePerPixel` ranges 1–8 (default 4). PPLL is "very expensive" and meant for cinematics [scal].
- **Ray tracing and simulation:** hair ray tracing is off by default (`r.HairStrands.Raytracing 0`). Turning simulation off, with a Rigid binding, skips interpolation [scal]. No figures found.

## 4. Short beards and stubble

- Beard, moustache and vellus are separate MetaHuman grooms, each with its own LODs [mhlod]. VERIFIED.
- A general guide suggests strands, then cards, then a texture or mask only at a few pixels [mob]. REPORTED.
- One user swapped the groom for a card mesh skinned to the head: "literally zero FPS drop" [perf]. REPORTED anecdote.
- **Not found:** credible Unreal before/after pictures of painted stubble with a few strands on top, or the cost of a beard on its own.

## 5. New in 5.8 and 5.9

- The MetaHuman 5.9 notes say nothing about hair; they cover agents and markerless motion capture [mh59]. VERIFIED.
- The UE 5.9 notes I fetched were cut off at about 100k characters. The only groom line I saw was a Mutable fix [rn59]. **Not fully checked.**
- 5.8 added MetaHuman Collections for crowds, with nothing groom-specific in the launch post of 23 June 2026 [ue58]. The 5.8 notes list hair-strand fixes [rn58ko]. A user reports depth of field blurring foreground hair in 5.8 [dof]. REPORTED.

## 6. What went wrong and the fixes

- **Glowing hair indoors (5.7.2):** sky light reaches hair through leaky Lumen probes. Epic says there is "no proper solution" yet and to use hair sky lighting only in open spaces. `IntegrationType 1` with `SampleCount 8` reduces the noise [sky]. `IntegrationType 0` fixed it in 5.3 [white].
- **Distant hair bright under a low sun:** VSM culls the head and cards below `r.Shadow.RadiusThreshold`. Epic calls it a known issue; the workaround is a lower threshold (more cost) or a shader edit [far].
- **Blotchy moving shadows from hair on the face:** UE-215339, fixed for 5.5 [bug].
- **Voxelization over 120 ms:** groom imported at the wrong scale [vox] (UE 4.26).
- **LOD popping:** the only advice is Auto LOD Bias [lod]. **No real fixed case found.**

## 7. Cases

| # | Source, date | Engine | Before → after |
|---|---|---|---|
| 1 | Ironframe Studios (Fab), 19 Nov 2026 [fab] | 5.8.3 | strands 10.13 → cards 0.15 ms per head |
| 2 | user + Epic's Charles, 27 Nov–8 Dec 2025 [cards] | n/s | interpolation >2 ms → Rigid, no sim: "did the trick" |
| 3 | anonymous studio, 8 Apr 2026 [rt] | 5.7 | render thread 10.42 → 8.50 → 5.44 ms |
| 4 | user + Epic's Alex Peterson, 28–30 Jul 2025 [noise] | 5.6 | voxels 0.6/2 → 0.1/0.5: noise "way way better" |
| 5 | Epic's Tim Stullich, 30 Jan–4 Feb 2026 [sky] | 5.7.2 | indoor glow: no fix; outdoors only |
| 6 | Epic's Charles, 15 Jul 2026 [far] | n/s | distant glow: threshold or shader workaround |

## Implications (no decisions)

1. Cases 1–3 point to strands near and cards far. Untested on your head. SPECULATION.
2. One `profilegpu` capture of your groom would settle more than further searching. SPECULATION.

## RESEARCH BRIEF
**Question:** How can MetaHuman hair and beard be drawn more cheaply in UE 5.9 without losing the look?
**Findings:** strands ≈10 ms/head vs cards 0.15 ms (RTX 4070, 1080p; vendor) REPORTED [fab] · Rigid binding and no sim/RBF on card LODs VERIFIED [scal][cards] · `SkyAO 0`, `SkyLighting.IntegrationType 2`, `CastShadowWhenNonVisible 0` VERIFIED [scal] · too-coarse voxel settings cause shadow noise REPORTED [noise] · indoor sky glow unfixed in 5.7.2 REPORTED [sky] · nothing on hair in the MetaHuman 5.9 notes VERIFIED [mh59]
**Open:** cost of a beard alone; 60k strands on a 3090 Ti; full UE 5.9 notes; stubble before/after; LOD popping fixes.
**Confidence:** medium on the settings; low on the ms figures.

## Links
- [scal] https://dev.epicgames.com/documentation/unreal-engine/groom-scalability-and-performance-with-unreal-engine?lang=en-US — *verified*
- [lod] https://dev.epicgames.com/documentation/unreal-engine/setting-up-level-of-detail-for-grooms-in-unreal-engine?lang=en-US — *verified*
- [mhlod] https://dev.epicgames.com/documentation/metahuman/controlling-metahuman-levels-of-detail-lods-in-unreal-engine?lang=en-US — *verified*
- [hcg] https://dev.epicgames.com/documentation/unreal-engine/creating-hair-cards-and-lods-using-hair-card-generator?lang=en-US — *verified*
- [req] https://dev.epicgames.com/documentation/metahuman/requirements-and-configuration-settings-for-metahumans-in-unreal-engine?lang=en-US — *verified*
- [tut] https://dev.epicgames.com/community/learning/tutorials/Ya6o/unreal-engine-rendering-hair-fur — *verified*
- [fab] https://www.fab.com/listings/4ab8d1c6-d328-4257-b096-613e47b836a7?lang=en — *verified*
- [cards] https://forums.unrealengine.com/t/expensive-hair-cards/2691281 — *verified*
- [rt] https://forums.unrealengine.com/t/high-render-thread-cost-of-groom-bindings-even-on-rigid-mode/2725272 — *verified*
- [noise] https://forums.unrealengine.com/t/hair-strands-shadows-have-significant-noise/2653835 — *verified*
- [sky] https://forums.unrealengine.com/t/hair-indirect-skylighting-appears-too-bright/2709070 — *verified*
- [far] https://forums.unrealengine.com/t/hair-on-characters-at-far-distance-is-overly-bright-when-using-a-low-angle-directional-light/2743695/3 — *verified*
- [white] https://forums.unrealengine.com/t/any-new-ways-to-solve-the-groom-and-skylight-strangely-white-look-problem/1852498 — *verified*
- [bug] https://issues.unrealengine.com/issue/UE-215339 — *verified*
- [vox] https://forums.unrealengine.com/t/my-hair-is-very-laggy-hairstrandsvoxelization-takes-120ms/266819 — *verified*
- [mh59] https://dev.epicgames.com/documentation/metahuman/metahuman-5-9-release-notes-in-unreal-engine?lang=en-US — *verified*
- [rn59] https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes/ — *verified*
- [ue58] https://www.unrealengine.com/news/unreal-engine-5-8-is-now-available — *verified*
- [rn58ko] https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-8-release-notes?lang=ko — *reported*
- [dof] https://forums.unrealengine.com/t/hair-groom-dof-regression-in-5-8/2848012 — *reported*
- [mh57] https://www.metahuman.com/releases/metahuman-5-7-is-now-available — *verified*
- [mob] https://mobilestalk.net/how-to-design-realistic-facial-hair-in-a-video-game-character-creator/ — *verified*
- [perf] https://forums.unrealengine.com/t/ue-how-to-improve-groom-hair-performance/511120/6 — *verified*
- [jetha] https://x.com/jetha/status/2138590828377645513 — *verified*
- [dev3] https://dev3lop.com/blog/cyber-hum4n-vs-metahuman-rendering-digital-humans-in-cpp/ — *verified*
- [stray] https://www.strayspark.studio/blog/blender-hair-grooming-to-unreal-engine-pipeline-2026 — *verified*
