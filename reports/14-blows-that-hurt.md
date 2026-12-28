# Brief 14: Blows That Look as if They Hurt

**Project:** Grounded ~AD 96 Roman gladiator game (UE 5.9, C++, Blender 5.3.1, RTX 3090 Ti, solo dev + AI agents, Steam UK). **Date:** 28 Dec 2026. Options for Troy; every finding has a label, link (Section 7), and date.

---

## 1. What to do (ten lines, most important first)

1. **Connect finishers with Motion Warping + paired Montages** — UE 5.9 adds socket warp offsets and notify-start caching (`VERIFIED`, [UE 5.9 RN][2], 10 Dec 2026).
2. **Never use deferred decals on moving bodies; they slide** — bake `Pre-Skinned Local Position` once and stamp hits into one per-character Render Target (`VERIFIED`, [Looman][8], 10 Apr 2026; [Vlachos][9], 9 Mar 2010).
3. **Split armour hits from flesh cuts via mask channels + mesh swaps** — scratch/dent armour on high HP, cut skin on low HP (`REPORTED`, [Looman][8], 10 Apr 2026).
4. **Pre-sweep a combined capsule before finishers** — if blocked, rotate into open space or run a short in-place kill (`SPECULATION`).
5. **Fix floating swords and standing shields with Chaos `Inertia Conditioning`, thickened convex hulls, damping, and sleep thresholds** (`VERIFIED`, [Chaos Playbook][17], 8 Nov 2025).
6. **Blend death into ragdoll via `UPhysicsControlComponent`** — ramp down over 0.15–0.3 s to prevent pops, then sleep (`VERIFIED`, [PhysicsControl API][14], Dec 2026).
7. **Shade blood as dark liquid, not red paint** — deep crimson-maroon albedo, wet low roughness shifting to matte brown, darker porous absorption on sand/linen (`REPORTED`, [Lucht][10], 29 Jun 2020; `SPECULATION` on drying curves).
8. **Layer hurt posture via `Layered Blend Per Bone` + `Full Body IK` (`PBIK`)** — guard the cut side above `spine_01` (`REPORTED`, [FBIK Guide][16], 1 Mar 2026).
9. **Keep violence serious through restraint, not fountain sprays** — *TLOU Part II* relied on tight squibs and smears; **hype flag:** AAA systemic gore took multiple dedicated FX artists (`REPORTED`, [Lucht][10], 29 Jun 2020).
10. **Push back on the gore-toggle rating assumption** — a toggle helps comfort, **not** ratings: Steam requires disclosing all adult content in uploaded builds even if disabled, and dismemberment or killing a surrendered man triggers PEGI 18 (`VERIFIED`, [Steam Survey][24], 2026; [PEGI][20], 2026; [UK GRA][21], 2014).

---

## 2. Exact steps for Unreal Engine 5.9 and Blender 5.3.1

*Versions:* UE 5.9 shipped 10 Dec 2026 ([UE 5.9 News][1]); Blender 5.3.1 shipped 8 Dec 2026 ([Blender 5.3.1][5]). Older verified versions are flagged.

### A. Armour damage, persistent wounds, and blood (Topics 1–3)
- **Blender 5.3.1 prep:** Give armour and body non-overlapping UV0/UV1 so stamps never mirror; author optional dented-helmet/pauldron swaps on the same armature. In UE 5.9, enable **Retain Polygons** on Skeletal Mesh import to keep quads (`VERIFIED`, [UE 5.9 RN][2], 10 Dec 2026). *Blender 5.3.1 UV/FBX UI unverified; standard 4.x/5.3 workflow applies.*
- **Skin-locked wounds (UE 4/5, updated Apr 2026):** Bake **Pre-Skinned Local Position** offline via Material + `Draw Material to Render Target`. On hit, inverse-transform `HitResult.ImpactPoint` from `HitResult.BoneName`'s current transform into its **reference-pose transform**, then stamp a `SphereMask`/slash into one per-character `TextureRenderTarget2D` (R = cut, G = wetness/age, B = armour dent) (`VERIFIED`, [Looman][8], 10 Apr 2026). Cost: 1 RT/fighter, zero extra draw calls. For deep chunks/dismemberment, Valve's pose-space ellipsoid shader (`vPreSkinnedPosition` -> `clip`) shipped capped at **2 active wounds** (`VERIFIED`, [Vlachos][9], 9 Mar 2010).
- **Armour vs flesh & blood PBR:** High-HP hits stamp channel B (brighter scratched metal, lower gouge roughness, dent normal); swap broken meshes only at major durability tiers (`SPECULATION`). Blood: deep crimson-maroon albedo (never `#FF0000`), wet low roughness shifting to matte brown over ~30–90 s via timestamp, darkened porous sand/linen base colour, feathered splatter alpha (`REPORTED`, [Lucht][10], 29 Jun 2020; `SPECULATION` on exact timings).

### B. Finisher that connects (Topic 4)
- **Plugins (`Edit > Plugins`):** Enable `Motion Warping` (production) and optionally `Contextual Animation` (**Experimental** in UE 5.9) (`VERIFIED`, [ContextualAnim API][12], Dec 2026; [Vorixo][13], UE 5.3+).
- **Paired sync:** Author both Montages in Blender 5.3.1 from a shared origin. Add `MotionWarpingComponent` to the attacker, place a `Motion Warping` AnimNotifyState before contact, and call `AddOrUpdateWarpTargetFromLocationAndRotation` or use UE 5.9's **socket warp offset** (`EWarpPointAnimProvider::Bone` / `WarpPointAnimBoneName`) and **notify-start caching** (`VERIFIED`, [UE 5.9 RN][2], 10 Dec 2026; [Motion Warping Docs][11], UE 5.6). With `ContextualAnimSceneAsset`, add `ContextualAnimSceneActorComponent` to both actors, define `Interactor`/`Target` in a `Roles Asset`, and disable inter-actor capsule collision during sync (`REPORTED`, [Vorixo][13], UE 5.3+). Use Control Rig `Full Body IK` (`PBIK`, Experimental in UE 5.9) for minor height/slope polish (`VERIFIED`, [FullBodyIK API][15], Dec 2026).
- **Walls, camera, weight, duration:** Sweep a combined capsule first; if blocked, rotate sync space into open sand or trigger a short stationary kill. Keep camera on a damped spring-arm with sphere probe (`SPECULATION`). Sell weight via anticipation, torso drop over the blade, hit-stop, and delayed slump. Duration options: ~1.5–2.5 s (combat) vs ~3–4 s (duel climax) (`SPECULATION`; *God of War 2018* devs stress tight positioning and flow, [PS Blog][19], 4 Oct 2022).

### C. Ragdolls, dropped gear, and hurt movement (Topics 5–6)
- **Dropped sword & shield (Chaos, UE 5.5–5.9):** Give thin blades a thickened convex hull instead of ubiquitous `CCD` (keep `CCD`/`MACD` for projectiles). Enable **Inertia Conditioning** on the sword Static Mesh, tune `Mass Scale`/`Inertia Tensor Scale`, add light `Linear`/`Angular Damping`, lower `Restitution`, and set **Sleep Thresholds** + sleep counter (`VERIFIED`, [Chaos Playbook][17], 8 Nov 2025).
- **Anim-to-ragdoll:** Author angular swing/twist limits in `PHAT` (knees, elbows, spine, neck) and tune Chaos **Position/Velocity/Projection Solver Iterations** (`VERIFIED`, [Chaos Playbook][17], 8 Nov 2025). Blend death collapse with `UPhysicsControlComponent` by ramping strength down over ~0.15–0.3 s (`VERIFIED`, [PhysicsControl API][14], Dec 2026).
- **Hurt movement:** Track cut side. Below a wound threshold, layer an additive upper-body guard via `Layered Blend Per Bone` (`spine_01`), slow stride speed, and pull the off-hand toward the cut with `PBIK` (`REPORTED`, [FBIK Guide][16], 1 Mar 2026).

### D. Tone & age ratings (Topics 7–8)
- **PEGI:** Realistic human violence = **PEGI 16**; **graphic dismemberment/decapitation**, gross violence, or **violence towards defenceless characters** (executing a surrendered fighter) = **PEGI 18** (`VERIFIED`, [PEGI][20], 2026; [UK GRA][21], 2014).
- **ESRB:** `Blood and Gore` and `Intense Violence` = **Mature 17+**; prolonged extreme graphic violence risks **AO 18+** (`VERIFIED`, [ESRB][22], 2026).
- **USK & Steam:** Germany requires an age rating on Steam (generated via Steam's Content Survey). **USK 16** expects clear fictional distancing; **USK 18** covers authentic intense violence; "autotelic" violence risks refusal (`VERIFIED`, [USK][23], 2026; [Steam Germany][25], 2024). Steam requires disclosing **all adult content uploaded in builds even if inaccessible/disabled**, plus player-facing Generative AI assets (`VERIFIED`, [Steam Survey][24], 2026).

---

## 3. Best free tools and functions (engine-built-in first)

- **UE 5.9 Motion Warping** (built-in): root-motion alignment to bone/socket targets (`VERIFIED`, [UE 5.9 RN][2]). *Licence:* UE 5.9 EULA ([EULA News][3], [EULA][4]) — **commercial allowed** (5% royalty >$1M gross; 3.5% Launch Everywhere; no seat fee <$10M rev).
- **UE 5.9 Contextual Animation** (*Experimental*): paired Montages, roles, collision rules (`VERIFIED`, [ContextualAnim API][12]). *Licence:* UE 5.9 EULA — **commercial allowed**.
- **UE 5.9 Physics Control & Chaos** (built-in): soft ragdoll blend, Inertia Conditioning, sleep (`VERIFIED`, [PhysicsControl API][14]). *Licence:* UE 5.9 EULA — **commercial allowed**.
- **UE 5.9 Full-Body IK (`PBIK`)** (*Experimental*): runtime contact & hurt-guard tweaks (`VERIFIED`, [FullBodyIK API][15]). *Licence:* UE 5.9 EULA — **commercial allowed**.
- **UE Render Target + Pre-Skinned Local Position** (built-in): skin-locked wounds/dents, 1 RT/fighter (`VERIFIED`, [Looman][8]). *Licence:* UE 5.9 EULA — **commercial allowed**.
- **Game Animation Sample** (free on Fab, UE 5.8+): 500+ locomotion anims (`VERIFIED`, [UE Blog][18]). *Licence:* Fab / UE-only sample — **commercial allowed in UE** (verify Fab tier at download).
- **Blender 5.3.1** (external): armour variants, UVs, paired finishers (`VERIFIED`, [Blender 5.3.1][5]). *Licence:* GNU GPL v3.0 ([OSI GPL-3.0][7]) — **commercial allowed** (GPL covers Blender, not exported assets).
- *Paid options excluded:* Marketplace GPU blood packs (e.g. Crimson) are unnecessary hype.

---

## 4. Specialist words that get this result out of an AI model

- **Pre-Skinned Local Position hit-mask:** reference-pose bake locking UV stamps to deforming skin (*plain "blood decals" slides off limbs*).
- **Pose-space ellipsoid culling:** bone-local 3D ellipsoid shader mask for deep cuts (*plain "cut mesh" breaks LODs*).
- **Motion Warping + socket offset:** warps root motion to a victim bone/socket (*plain "move closer" snaps or misses*).
- **Paired / Contextual Animation:** syncs two Montages, transforms, and capsule collision (*plain "play on both" pushes capsules apart*).
- **Inertia Conditioning:** Chaos option stabilising long, thin bodies (*plain "enable physics" makes swords jitter*).
- **Angular swing/twist limits:** `PHAT` joint cones stopping backwards knees/elbows (*plain "ragdoll" folds inside-out*).
- **Physics Control blending:** spring-driven handoff from animation to ragdoll (*`SetSimulatePhysics(true)` causes 1-frame pops*).
- **Layered Blend Per Bone (hurt):** overlays wounded upper-body guard onto normal walk (*plain "hurt walk" duplicates state machines*).

**Three example requests (plain words, no code):**
1. *"In UE 5.9 C++, build a per-character Render Target hit-mask using Pre-Skinned Local Position that inverse-transforms sword hits from the struck bone into reference pose; stamp armour scratches on channel B while armour HP is positive and crimson-to-brown drying cuts on R/G on flesh hits, with zero deferred decals on skeletal meshes."*
2. *"Set up a paired finisher using UE 5.9 Motion Warping with socket warp-point offset and notify-start caching: pre-sweep a combined capsule to rotate away from walls or trigger a short fallback, disable inter-actor capsule collision during sync, blend the victim into ragdoll via Physics Control Component over 0.2 s, and keep a damped camera probe."*
3. *"Configure Chaos physics for our dropped gladius and scutum: use a thickened convex hull, enable Inertia Conditioning, add light linear/angular damping, set low restitution, and tune sleep thresholds so both settle flat on sand within two seconds without jittering or floating."*

---

## 5. Mistakes AI makes, how to spot them, and what to ask instead

- **Attaching `UDecalComponent` to SkeletalMesh** — *Spot:* wound slides off shoulder/ribs. *Ask instead:* Pre-Skinned Local Position + per-character RT hit-mask.
- **Enabling `CCD` on all props/ragdolls** — *Spot:* physics spike (>3–4 ms in Chaos stats). *Ask instead:* thickened convex hull + `Inertia Conditioning`; `CCD` for projectiles only.
- **Snapping `SetSimulatePhysics(true)` on death** — *Spot:* 1-frame pop or corpse launching upward. *Ask instead:* `UPhysicsControlComponent` strength ramp-down (0.15–0.3 s).
- **Wafer-thin blade box collider** — *Spot:* sword stands on edge, sinks, or twitches. *Ask instead:* thickened convex hull + `Inertia Conditioning` + sleep thresholds.
- **Hardcoded finisher offset without wall sweep** — *Spot:* attacker or camera clips into arena wall. *Ask instead:* pre-finisher capsule sweep + rotate-to-open-space or compact fallback.
- **Bright red albedo + flat roughness on blood** — *Spot:* glossy red paint look on sand/cloth. *Ask instead:* dark crimson-maroon albedo, wet-to-matte shift, darkened porous sand.
- **Assuming gore toggle lowers rating** — *Spot:* store rejection or unexpected PEGI 18 gate. *Ask instead:* disclose full build; decide PEGI 16 vs 18 before dismemberment/surrender kills.

---

## 6. Ten-minute verification test (pass criteria)

Run in PIE vs one armoured fighter in a walled corner:
1. **Armour vs flesh (2 min):** Strike pauldron/shield 5x at full HP, exposed torso 5x at low HP. *Pass:* zero blade-through-shield clipping; armour dents on high HP, skin cuts on low HP, zero mark sliding.
2. **Blood readability (1 min):** Inspect sand, blade, and tunic at 1 m and 4 m. *Pass:* dark wet sheen at hit, visibly darker/more matte after 30–60 s, no paint look.
3. **Finisher & walls (3 min):** Trigger finisher 3x in open sand (front/side/angle) and 3x against a wall. *Pass:* blade connects every time; zero wall/camera clip; clean 0.15–0.3 s blend into ragdoll.
4. **Dropped gear & bodies (2 min):** Kill 5x; watch gear and body for 5 s. *Pass:* sword/shield settle flat within 2 s, zero floating/edge-standing/jitter after 3 s; `stat Chaos` confirms sleep.
5. **Hurt walk & gore toggle (2 min):** Drop opponent below hurt threshold; test Off/Less/Full gore. *Pass:* visible guard/limp on cut side; toggle hides/scales marks cleanly.

---

## 7. Links (verified / reported / guessed)

1. [UE 5.9 News][1] — https://www.unrealengine.com/news/unreal-engine-5-9-is-now-available (10 Dec 2026) — `verified`
2. [UE 5.9 RN][2] — https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes/ (10 Dec 2026) — `verified`
3. [EULA News][3] — https://www.unrealengine.com/news/whats-changing-in-the-unreal-engine-eula-with-5-9 (10 Dec 2026) — `verified`
4. [EULA][4] — https://www.unrealengine.com/en-US/eula/unreal (accessed 28 Dec 2026) — `verified`
5. [Blender 5.3.1][5] — https://developer.blender.org/docs/release_notes/5.3/corrective_releases/ (8 Dec 2026) — `verified`
6. [Blender 5.3][6] — https://developer.blender.org/docs/release_notes/5.3/ (10 Nov 2026) — `verified`
7. [OSI GPL-3.0][7] — https://opensource.org/license/gpl-3-0 (29 Jun 2007) — `verified`
8. [Looman][8] — https://tomlooman.com/unreal-engine-render-character-wounds/ (updated 10 Apr 2026) — `verified`
9. [Vlachos][9] — https://diyhpl.us/~bryan/papers2/Rendering%20wounds%20in%20Left%204%20Dead%202.pdf (9 Mar 2010) — `verified`
10. [Lucht][10] — https://natalielucht.com/projects/48bAQ1 (29 Jun 2020) — `verified`
11. [Motion Warping Docs][11] — https://docs.unrealengine.com/en-US/motion-warping-in-unreal-engine/ (UE 5.6, accessed 28 Dec 2026) — `verified`
12. [ContextualAnim API][12] — https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/ContextualAnimation?lang=en-US (Dec 2026) — `verified`
13. [Vorixo][13] — https://vorixo.github.io/devtricks/contextual-anim/ (UE 5.3+, accessed 28 Dec 2026) — `verified`
14. [PhysicsControl API][14] — https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/PhysicsControl/UPhysicsControlComponent (Dec 2026) — `verified`
15. [FullBodyIK API][15] — https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/FullBodyIK?lang=en-US (Dec 2026) — `verified`
16. [FBIK Guide][16] — https://dev.epicgames.com/community/learning/tutorials/RByR/unreal-engine-how-to-tune-the-full-body-ik-solver (updated 1 Mar 2026) — `verified`
17. [Chaos Playbook][17] — https://dev.epicgames.com/community/learning/tutorials/KWeX/unreal-engine-a-tech-artist-s-playbook-for-chaos-performance (updated 8 Nov 2025) — `verified`
18. [UE Blog][18] — https://www.unrealengine.com/blog/game-animation-sample (2024) — `verified`
19. [PS Blog][19] — https://blog.playstation.com/2022/10/04/game-developers-explain-what-makes-god-of-war-2018s-combat-tick/ (4 Oct 2022) — `verified`
20. [PEGI][20] — https://pegi.info/what-do-the-labels-mean (accessed 28 Dec 2026) — `verified`
21. [UK GRA][21] — https://gamesratingauthority.org.uk/MzCms/ContentImage.ashx?cpath=000%5C000%5C948%5C943%5CRating+Violence.pdf (2014) — `verified`
22. [ESRB][22] — https://www.esrb.org/ratings-guide/ (accessed 28 Dec 2026) — `verified`
23. [USK][23] — https://usk.de/en/the-usk/faqs/age-categories/ (accessed 28 Dec 2026) — `verified`
24. [Steam Survey][24] — https://partner.steamgames.com/doc/gettingstarted/contentsurvey (accessed 28 Dec 2026) — `verified`
25. [Steam Germany][25] — https://store.steampowered.com/news/group/4145017/view/4183351393029705362 (2024) — `verified`

[1]: https://www.unrealengine.com/news/unreal-engine-5-9-is-now-available
[2]: https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes/
[3]: https://www.unrealengine.com/news/whats-changing-in-the-unreal-engine-eula-with-5-9
[4]: https://www.unrealengine.com/en-US/eula/unreal
[5]: https://developer.blender.org/docs/release_notes/5.3/corrective_releases/
[6]: https://developer.blender.org/docs/release_notes/5.3/
[7]: https://opensource.org/license/gpl-3-0
[8]: https://tomlooman.com/unreal-engine-render-character-wounds/
[9]: https://diyhpl.us/~bryan/papers2/Rendering%20wounds%20in%20Left%204%20Dead%202.pdf
[10]: https://natalielucht.com/projects/48bAQ1
[11]: https://docs.unrealengine.com/en-US/motion-warping-in-unreal-engine/
[12]: https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/ContextualAnimation?lang=en-US
[13]: https://vorixo.github.io/devtricks/contextual-anim/
[14]: https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/PhysicsControl/UPhysicsControlComponent
[15]: https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/FullBodyIK?lang=en-US
[16]: https://dev.epicgames.com/community/learning/tutorials/RByR/unreal-engine-how-to-tune-the-full-body-ik-solver
[17]: https://dev.epicgames.com/community/learning/tutorials/KWeX/unreal-engine-a-tech-artist-s-playbook-for-chaos-performance
[18]: https://www.unrealengine.com/blog/game-animation-sample
[19]: https://blog.playstation.com/2022/10/04/game-developers-explain-what-makes-god-of-war-2018s-combat-tick/
[20]: https://pegi.info/what-do-the-labels-mean
[21]: https://gamesratingauthority.org.uk/MzCms/ContentImage.ashx?cpath=000%5C000%5C948%5C943%5CRating+Violence.pdf
[22]: https://www.esrb.org/ratings-guide/
[23]: https://usk.de/en/the-usk/faqs/age-categories/
[24]: https://partner.steamgames.com/doc/gettingstarted/contentsurvey
[25]: https://store.steampowered.com/news/group/4145017/view/4183351393029705362

---

## RESEARCH BRIEF

**Question:** How to make melee blows, armour damage, persistent wounds, a synced finisher, dropped gear/ragdolls, and hurt movement look grounded in UE 5.9 + Blender 5.3.1, and how PEGI/ESRB/USK/Steam rate them.

**Key findings:**
- `VERIFIED` **UE 5.9 Motion Warping** adds socket warp offsets and notify-start caching ([UE 5.9 RN][2], 10 Dec 2026); `ContextualAnimation` and `FullBodyIK` remain **Experimental** ([ContextualAnim API][12], Dec 2026).
- `VERIFIED` **Skin-locked wounds** require `Pre-Skinned Local Position` + bone inverse-transform into a per-character Render Target (not sliding decals), or pose-space ellipsoid culling capped at ~2 deep wounds ([Looman][8], 10 Apr 2026; [Vlachos][9], 9 Mar 2010).
- `VERIFIED` **Dropped gear & ragdolls** settle cleanly with thickened convex hulls, Chaos `Inertia Conditioning`, light damping, low restitution, sleep thresholds, and `UPhysicsControlComponent` blending ([Chaos Playbook][17], 8 Nov 2025; [PhysicsControl API][14], Dec 2026).
- `VERIFIED` **Ratings & gore toggle:** Dismemberment or killing a surrendered/defenceless man triggers **PEGI 18**; Steam requires disclosing all adult content uploaded in builds even if disabled, so a gore toggle does **not** lower ratings ([PEGI][20], 2026; [Steam Survey][24], 2026).

**Open questions:**
- Verbatim PEGI/ESRB/USK standalone FAQ text on optional gore filters (not publicly hosted; Steam's build-disclosure rule is confirmed).
- Target rating choice for Troy: **PEGI 16 / USK 16** (no dismemberment or surrender kills) vs **PEGI 18 / ESRB M / USK 18**.
- Exact Chaos sleep/damping numbers for gladius/scutum (tune in PIE).

**Confidence level:** High on UE 5.9/Chaos/wound architecture and PEGI/USK/ESRB/Steam criteria; Medium on arena-sand blood drying curves and wall-fallback finisher tuning.
