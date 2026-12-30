# 27: Wounds where the blade lands

Labels: **VERIFIED** = opened source or several sources agree; **REPORTED** = single account; **SPECULATION** = my inference, for Troy to judge. Link numbers carry the source year or engine version; bare numbers are UE 5.9 Epic docs accessed 30 Dec 2026.

## 1. Three things that should change what we do
- **Eight fixed zones with two or three cuts each would miss the blade's actual contact point at 2 m.** One alternative is to place cuts from the hit point and angle in rest-pose space, keeping zones for gameplay (SPECULATION; VERIFIED evidence: Dead Island 2 rejected pre-authored wounds for accuracy [1, 2024]; a reviewer found Kingdom Come: Deliverance II's approximate overlays generic [2, 2025]).
- **UV-space painting is not automatically best for a small team: a few oriented shader masks need less setup.** Each extra mask costs shader time, while render targets cost setup, memory and hit spikes; a hybrid is another option (VERIFIED [3, 2017/26]; REPORTED: one developer failed to build the render-target version [4, 2026]). With two bodies, memory matters less than for hordes (SPECULATION).
- **A fixed 20 m ground render target is reasonable if drawn only on new marks; store abstract masks, not final colour (SPECULATION).** (Evidence VERIFIED [5, 2025] [1, 2024] [6, 2025]).

## 2. Exact steps and alternatives

**Comparison.** None of the sources gave costs or 2 m comparisons for this hardware.
- **Authored UV masks:** Mordhau began with a global blood texture it disliked [7, 2017]; Ghost of Tsushima added blood near sword strikes [8, 2021]. A dedicated second UV set is needed if the first overlaps, because painting requires unique UVs (VERIFIED [3, 2017/26]). UVs follow the skin and stretch only with it (VERIFIED [9, 2026]).
- **Painted UV render target:** Dead Island 2 stored depth, blood and bruising per texel (VERIFIED [1, 2024]). Unlimited accumulation, but needs unique UVs and seam padding; stretches at bends like the skin.
- **Rest-pose shader masks:** Tom Looman used sphere masks, suggesting 3–5 hits (VERIFIED [3, 2017/26]). No per-character texture and easy to enlarge or animate, but every mask adds shader cost (VERIFIED [3, 2017/26]).
- **Bone-attached decals:** quick; Klian used Custom Depth stencil to limit spillage [10, 2022/26]. They slide or stretch around bending joints, which shows at close range (VERIFIED [3, 2017/26] [11, 2025]).
- **Mesh decals:** geometry hugging the body, avoiding projection shear; no shadows, and LODs can cause intersection (VERIFIED [12, 5.9]).
- **Vertex colours:** 5.9's `Set Vertex Color Override` sets colours per component and per LOD (VERIFIED [13, 5.9]). Detail is limited by vertex spacing, so thin cuts would look jagged (SPECULATION).
- **Hidden wound geometry:** Left 4 Dead 2 clipped the skin with rest-pose ellipsoids and revealed wound models, limited to two active wounds (VERIFIED [14, 2010]).

**Option with the least setup: oriented rest-pose masks, extendable to a render target.** Only the position nodes were seen tested in 5.9; other 5.9 names below come from Epic's documentation. I tested nothing.
1. **Surface position.** In the body's material, add **Local Position**, set **Local Origin** to **Pre-Skinned Instance**, and connect it through **Vertex Interpolator** (VS to PS). Enable **Used with Skeletal Mesh**. The old pre-skinned position node is deprecated in 5.9 (VERIFIED, tested in 5.9.0 [9, 2026]). Also take **Pre-Skinned Local Normal** [15] through an interpolator.
2. **Hit into rest pose.** From the hit's `ImpactPoint` and `BoneName`: bone-local point = current bone transform from `GetSocketTransform(…, RTS_World)` applied inversely with `InverseTransformPosition` (as posted in 2018 [16, 2018–23]). Convert back with the bone's **component-space** reference transform. `GetRefBonePose()` and **Get Ref Pose Transform** return parent-relative transforms, so compose them up the parents using `GetParentIndex()` [17] [18]. One forum user called `FAnimationRuntime::GetComponentSpaceTransformRefPose(…)` (2023; not confirmed in 5.9 docs) [16, 2018–23]. Using one bone may offset hits near blended joints (SPECULATION).
3. **Blade angle.** Transform two points along the blade the same way and subtract to get direction **A**; remove its component along the surface normal **N**. Cross **N** and **A** for **B**. Dot the rest-position offset with A, B and N to project a thin cut texture or capsule. L4D2 used this dot-product basis (VERIFIED [14, 2010]); adapting it to the blade is SPECULATION. Limit depth along N, otherwise the cut also appears on the back or nearby skin (VERIFIED [14, 2010]).
4. **Repeated hits.** If the new hit is close to an existing cut, increase that cut's length, width and depth; otherwise fill a new slot. Looman described scaling masks by damage (VERIFIED [3, 2017/26]).
5. **Render-target variant.** Add a second, unique UV set if the first overlaps [3, 2017/26]. In Blender 5.3, bake **Position** with a **Margin** [19, 2026]; convert Blender's axes and units to Unreal and store floating-point data (SPECULATION; **RTF_RGBA16f** or **RTF_RGBA32f** [20]). Bake once and share it. Per character, use `CreateRenderTarget2D` and `ClearRenderTarget2D` [21], and give each character its own dynamic material with **Create Dynamic Material Instance** [22]. Draw the oriented cut with ping-pong targets, because a render target cannot be read and written simultaneously [23, 2025]. For repeats, add depth additively, as Dead Island 2 did (VERIFIED [1, 2024]). Feed depth to **NormalFromHeightmap** [24] and add high-resolution noise detail [1, 2024].

**Severed limbs.**
- In 5.9, `HideBoneByName` scales the bone to zero [25, 5.9]. An issue in Epic's tracker says it collapses towards the parent bone, distorting blended skin [26, 2024/26]. Split the mesh at the intended cut or use separate sections, because connected vertices stretch (VERIFIED [27, 2019]).
- Split sections stay valid across LODs only if hidden per LOD: `Show Material Section` takes a **LODIndex**, and sections add draw calls [28, 5.9] [29, 5.9]. Using separate sections also changes the single-material setup (SPECULATION).
- Attach a cap to the parent's cut joint, and spawn a pre-cut, capped limb at the current bone pose, then enable physics and impulse. One C++ reference implementation follows this order and disables physics below the hidden bone [30, undated]. Thyke's free MIT plugin hides bones and spawns physics limbs [31, 2024]. Do everything in the same frame and transfer existing wound data to the limb (SPECULATION). Hide or move attached weapons explicitly: hiding the bone does not hide attached components [32, 2026].

**Blood on skin.** Dead Island 2 repeatedly applied faint, world-downward gradient decals to reveal a shared, pre-authored drip map (VERIFIED [1, 2024]). The Last of Us Part II used chains of GPU particles on the surface and wrote effects into character UV space; it was described as very cheap (VERIFIED [33, 2021] [34, 2021]). Ghislain Girardot dried a 256² wetness grid by subtracting time × fade speed (UE 5.5) [35, 2025]. For drying, store each wound's time and blend towards brown and higher roughness in the shader (SPECULATION). I found no measured cost for gravity-following blood on a 5.9 character.

**Sand, 20 m across.**
- **Size (calculated):** for a 20 m square, 1024² gives 1.95 cm per texel (4 MiB at RGBA8), 2048² gives 0.98 cm (16 MiB), and 4096² gives 0.49 cm (64 MiB).
- **Many stamps:** queue marks. `DrawMaterialToRenderTarget` sets the target each time; Epic advises `BeginDrawCanvasToRenderTarget` / `EndDrawCanvasToRenderTarget` for several primitives [36]. Inside one session, `K2_DrawTexture` or `K2_DrawMaterial` draws rotated local stamps [37]. Niagara can write many marks through Grid2D [5, 2025].
- **Height and wetness:** I AM RIPPER used red for depression, blue for raised edges and green for scattered bits, driving Nanite displacement [6, 2025]. Derive normals with **NormalFromHeightmap** [24]. Keep blood in another channel. A ping-pong merge can use maximum [23, 2025].
- **Drying without redrawing:** store the time of the latest blood stamp in a floating-point channel and compare it with current time in the ground material; world-space noise can sharpen low-resolution blood edges [5, 2025] (timestamp method: SPECULATION). Repeated resampling blurred one user's footprints [38, 2026].
- **5.9 faults:** none specific to this found. Epic's posted 5.9 release known issues were unrelated [39, 2026]. The full release notes opened only partly.

## 3. Cases
1. **Dead Island 2** [1, 2024] — **Before:** pre-authored wounds and projected decals lacked accuracy. **Change:** damage textures. **Wrong:** high-resolution colour stamps were slow and pixellated; deforming along normals pushed fingers through. **Worked:** 128² masks drove detailed materials; morph targets fixed the deformation (VERIFIED).
2. **Tom Looman** [3, 2017/26] — **Before:** two render targets per character. **Change:** baked rest positions, then shader sphere masks. **Wrong:** draws cost 1.6–4.5 ms on an old GTX 850M. **Worked:** steadier cost and no per-character render target (VERIFIED; old hardware).
3. **Left 4 Dead 2** [14, 2010] — **Before:** five built-in, always-fatal wounds. **Change:** ellipsoids plus projected textures and shared wound models. **Wrong:** hard edges looked unnatural; projections marked the back. **Worked:** up to 54 wounds per model, at 13% of the old memory cost (VERIFIED).
4. **Let Them Come: Onslaught** [5, 2025] — **Before:** every kill spawned a ground decal. **Change:** Niagara writes to one global render target. **Wrong:** decals stacked and overlapped, hurting performance. **Worked:** the ground retained gore; their 256-entry array recycles old marks, so it is not fully permanent (REPORTED).
5. **AKU66** [11, 2025] — **Before:** attached decals stayed in world space. **Change:** custom stencil. **Wrong:** decals still stretched and moved on the stomach during animation. **Result:** unresolved in that thread (REPORTED).
6. **CreepCrax** [4, 2026] — **Before:** followed Ryan Brucks' render-target method. **Change:** tried Looman's shader method. **Wrong:** the render target painted only a circle at the texture centre. **Result:** shader method worked; render-target problem unanswered (REPORTED).
7. **AICG Seminar** [9, 2026] — **Before:** stripes slid on a walking mannequin in 5.9.0. **Change:** pre-skinned Local Position. **Wrong:** without Vertex Interpolator the character turned grey. **Worked:** measured pattern difference fell from 13% to 0.1% (REPORTED).
8. **BiaXThePanda1** [40, 2025] — **Before:** persistent ground masks drawn at spawn. **Change:** displayed the materials before drawing. **Wrong:** early draws froze blurry, not-yet-loaded textures into the target. **Worked:** the author said this fixed it (REPORTED).

## 4. What goes wrong when AI builds it
Observed faults below are sourced; attributing them to AI agents is SPECULATION. One user found two AI models jointly wrong on 128 UE 5.9 questions [41, 2026].
- **Wrong space or outdated node:** cut slides as the character moves; or the whole body is grey [9, 2026]. Film a walk at 2 m.
- **Parent-relative reference transform:** cuts appear far from the sword, though they may look correct in the reference pose [16, 2018–23]. Pause at impact in several poses.
- **Overlapping UVs or missing seam padding:** an identical cut appears on the opposite limb [3, 2017/26], or a line breaks across a seam [1, 2024].
- **No depth limit:** a chest cut shows through on the back [14, 2010]. Orbit the camera around the body.
- **Wrong blade angle:** every cut is horizontal or perpendicular to the swing. Compare diagonal and vertical swings [14, 2010].
- **Shared material or render target:** if both fighters share one, wounding one could wound the other (SPECULATION; each character may need its own target [3, 2017/26]). Hit only one.
- **Read/write on the same target:** earlier wounds vanish or flicker [23, 2025].
- **Severed limb faults:** stretched spikes [27, 2019], a one-frame gap or double limb, or a floating weapon [32, 2026]. Step through the frames around the cut.
- **Ground faults:** marks permanently blurrier over time [38, 2026], or the first marks blurry [40, 2025]. Compare the first and last minute.

**Not confirmed:** technical details for Chivalry 2, Black Myth: Wukong, Zombie Army and Resident Evil remakes. Showcase posts such as Antonio Lattanzio's procedural wounds [42, 2026] give no technical detail or performance data (hype). Mortal Kombat 11's cached blood took about six months [43, 2020]. X searches yielded little recent technical detail.

## 5. Links

1. Aaron Ridge and Dan Evans-Lawes, Dambuster Studios, Develop:Brighton — 25 Sep 2024 (older, canonical; UE4). <https://www.youtube.com/watch?v=98j3XacsocQ> — *verified*
2. Random Madness, Kingdom Come: Deliverance II blood observations (reviewer, not developer) — 9 Feb 2025. <https://www.youtube.com/watch?v=JPxzfOCODps> — *verified*
3. Tom Looman — 14 Aug 2017, updated 10 Apr 2026 (older, canonical; UE4). <https://tomlooman.com/unreal-engine-render-character-wounds/> — *verified*
4. CreepCrax, Unreal forums — 25 Jun 2026. <https://forums.unrealengine.com/t/how-do-i-fix-my-wound-system-that-uses-render-targets/2731253> — *verified*
5. Alex Underhill, Tuatara Games, Unreal Engine tech blog — 20 Nov 2025 (date from search listing; not shown on fetched page). <https://www.unrealengine.com/tech-blog/optimizing-blood-and-vfx-systems-in-ue5-for-let-them-come-onslaught> — *verified*
6. WPGLukaszKyc, Epic Developer Community — 22 Aug 2025. <https://dev.epicgames.com/community/learning/tutorials/pBDx/unreal-engine-epic-for-indies-how-to-create-footsteps-in-the-snow-using-render-targets> — *verified*
7. Marko Grgurovič, interviewed by Random Madness — 22 Mar 2017 (older). <https://www.youtube.com/watch?v=1aCngZKzOkk> — *verified*
8. Matt Vainio, Sucker Punch, PlayStation.Blog — 12 Jan 2021 (older, canonical). <https://blog.playstation.com/2021/01/12/how-stunning-visual-effects-bring-ghost-of-tsushima-to-life/> — *verified*
9. AICG Seminar (individual author not stated) — 25 Dec 2026 (UE 5.9.0). <https://yoshikawastudio.com/ue5-material-pattern-sliding-character/> — *verified*
10. Klian, Epic Developer Community — 12 Dec 2022, updated 3 Mar 2026. <https://dev.epicgames.com/community/learning/tutorials/VX35/unreal-engine-wound-blood-decals-on-skeletal-mesh-with-custom-stencil> — *verified*
11. AKU66 and others, Unreal forums — 13–16 Dec 2025. <https://forums.unrealengine.com/t/problems-with-attaching-decals-to-a-skeletal-mesh/2684625> — *verified*
12. Epic Games, Mesh Decals — UE 5.9 docs, accessed 30 Dec 2026 (publication date not stated). <https://dev.epicgames.com/documentation/unreal-engine/using-mesh-decals-in-unreal-engine?lang=en-US> — *verified*
13. Epic Games, Set Vertex Color Override — UE 5.9 docs, accessed 30 Dec 2026 (publication date not stated). <https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/Components/SkinnedMesh/SetVertexColorOverride?lang=en-US> — *verified*
14. Alex Vlachos, Valve, Rendering Wounds in Left 4 Dead 2 — 9 Mar 2010 (older, canonical). <https://diyhpl.us/~bryan/papers2/Rendering%20wounds%20in%20Left%204%20Dead%202.pdf> — *verified*
15. Epic Games, Vector Material Expressions — UE 5.9 docs, accessed 30 Dec 2026 (publication date not stated). <https://dev.epicgames.com/documentation/unreal-engine/vector-material-expressions-in-unreal-engine?lang=en-US> — *verified*
16. Visor90, NomadMonkey, anonymous user and zamy, Unreal forums — 24 Mar 2018 to 17 Aug 2023 (older). <https://forums.unrealengine.com/t/calculating-local-space-position-from-reference-pose-on-animated-mesh/420771> — *verified*
17. Epic Games, FReferenceSkeleton — UE 5.9 docs, accessed 30 Dec 2026 (publication date not stated). <https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/FReferenceSkeleton?lang=en-US> — *verified*
18. Epic Games, Get Ref Pose Transform — UE 5.9 docs, accessed 30 Dec 2026 (publication date not stated). <https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/Components/SkinnedMesh/GetRefPoseTransform?lang=en-US> — *verified*
19. Blender Foundation, Render Baking, Blender 5.3 manual — updated 29 Dec 2026. <https://docs.blender.org/manual/en/latest/render/cycles/baking.html> — *verified*
20. Epic Games, ETextureRenderTargetFormat — UE 5.9 docs, accessed 30 Dec 2026 (publication date not stated). <https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/ETextureRenderTargetFormat?lang=en-US> — *verified*
21. Epic Games, UKismetRenderingLibrary — UE 5.9 docs, accessed 30 Dec 2026 (publication date not stated). <https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UKismetRenderingLibrary?lang=en-US> — *verified*
22. Epic Games, Create Dynamic Material Instance — UE 5.9 docs, accessed 30 Dec 2026 (publication date not stated). <https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/Rendering/Material/CreateDynamicMaterialInstance?lang=en-US> — *verified*
23. Kenny Liu, Medium — 4 Mar 2025. <https://medium.com/@lzh18734323276/how-to-create-aaa-level-deformable-snow-in-unreal-engine-5-2a3f45b2be6b> — *verified*
24. Epic Games, Procedurals Material Functions — UE 5.9 docs, accessed 30 Dec 2026 (publication date not stated). <https://dev.epicgames.com/documentation/unreal-engine/procedurals-material-functions-in-unreal-engine?lang=en-US> — *verified*
25. Epic Games, HideBoneByName — UE 5.9 docs, accessed 30 Dec 2026 (publication date not stated). <https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/USkinnedMeshComponent/HideBoneByName?lang=en-US> — *verified*
26. Epic Games issue tracker, UE-220481 — 30 Jul 2024, updated 14 Sep 2026 (current status not shown). <https://issues.unrealengine.com/issue/UE-220481> — *verified*
27. 12YOK and Bas in het Veld, Stack Overflow — 28–30 Apr 2019 (older). <https://stackoverflow.com/questions/55886429/how-to-create-simple-dismemberment-in-unreal-engine-4> — *verified*
28. Epic Games, Show Material Section — UE 5.9 docs, accessed 30 Dec 2026 (publication date not stated). <https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/Components/SkinnedMesh/ShowMaterialSection?lang=en-US> — *verified*
29. Epic Games, Skeletal Mesh Rendering Paths — UE 5.9 docs, accessed 30 Dec 2026 (publication date not stated). <https://dev.epicgames.com/documentation/unreal-engine/skeletal-mesh-rendering-paths-in-unreal-engine?lang=en-US> — *verified*
30. Mustafa-Kum, ue5-dismamber-blood-system — undated; no explicit open-source licence. <https://github.com/Mustafa-Kum/ue5-dismamber-blood-system> — *verified*
31. Thyke, Dismemberment (MIT) — repository created 5 Aug 2024, last pushed 1 Mar 2025. <https://github.com/Thyke/Dismemberment> — *verified*
32. AgentMic0604 and ImYourBeast, Unreal forums — 8 Nov 2026. <https://forums.unrealengine.com/t/hidebonebyname-does-not-affect-attached-components/2852162> — *verified*
33. Artem Kovalovs, Naughty Dog, ACM SIGGRAPH Blog — 11 Feb 2021 (older, canonical). <https://blog.siggraph.org/2021/02/creating-the-highly-anticipated-the-last-of-us-part-ii.html/> — *verified*
34. Artem Kovalovs, Naughty Dog, GDC Vault — GDC 2021 (year from the page's asset path). <https://gdcvault.com/play/1027356/Enhancement-of-Particle-Simulation-Using> — *verified*
35. Ghislain Girardot, wetness and dripping on skeletal meshes in UE5 — 16 Feb 2025. <https://www.youtube.com/watch?v=BGNqkUH7IYQ> — *verified*
36. Epic Games, DrawMaterialToRenderTarget — UE 5.9 docs, accessed 30 Dec 2026 (publication date not stated). <https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UKismetRenderingLibrary/DrawMaterialToRenderTarget?lang=en-US> — *verified*
37. Epic Games, UCanvas — UE 5.9 docs, accessed 30 Dec 2026 (publication date not stated). <https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UCanvas?lang=en-US> — *verified*
38. Kalebjayboss, Unreal forums — 12 Feb 2026. <https://forums.unrealengine.com/t/deformable-snow-footprint-render-target-blur-issue/2699410> — *reported*
39. MorganC, Unreal Engine 5.9 Released, known issues — 10 Dec 2026. <https://forums.unrealengine.com/t/unreal-engine-5-9-released/2880274/4> — *verified*
40. BiaXThePanda1, Unreal forums — 10–17 Nov 2025. <https://forums.unrealengine.com/t/draw-material-to-render-target-is-low-resolution/2673489> — *verified*
41. RemotePlum6727, Unreal forums — 25 Dec 2026. <https://forums.unrealengine.com/t/i-quizzed-two-ai-models-on-ue-5-9-heres-what-both-got-wrong/2887538> — *reported*
42. Antonio Lattanzio (@alattanzio), X — 6 Nov 2026. <https://x.com/alattanzio/status/2118635742767534277> — *verified*
43. Jason Nadro and Aren Voorhees, NetherRealm, ACM SIGGRAPH Blog — 5 Mar 2020 (older, canonical). <https://blog.siggraph.org/2020/03/creating-the-killer-content-in-mortal-kombat-11.html/> — *verified*

**Could not open or incomplete:** web fetch of x.com posts returned 403, but the cited X posts were read through the X API. Two Reddit threads ([1](https://www.reddit.com/r/unrealengine/comments/1thrvkg/ultimate_dismemberment_system_in_unreal_engine_5/), [2](https://www.reddit.com/r/unrealengine/comments/1fwnfky/dismemberment_system_for_our_game_crowned_in_steel/)), [UE5DEV](https://ue5dev.online/resources/character-wound-system.896/) and the archived Froyok article provided no usable content. Guessed Epic documentation URLs for some functions returned only the documentation home page. The UE 5.9 release notes were truncated. No link above is marked guessed; inferred methods are labelled SPECULATION in the text.

## RESEARCH BRIEF
**Question:** How can a very small team place lasting, angled cuts and severed limbs accurately on an animated body in UE 5.9, with flowing and drying blood on skin and persistent marks on sand?

**Key findings:**
- VERIFIED: Use rest-pose coordinates so wounds stay on the skin. UE 5.9: Local Position → Pre-Skinned Instance → Vertex Interpolator. <https://yoshikawastudio.com/ue5-material-pattern-sliding-character/> (2026)
- VERIFIED: Shader masks avoid render-target spikes but cost more with each wound; render targets need unique UVs. <https://tomlooman.com/unreal-engine-render-character-wounds/> (2017, updated 2026)
- VERIFIED: Dead Island 2 stored additive depth, blood and bruise values in 128² maps and generated detail in the material; drips revealed a pre-authored map. <https://www.youtube.com/watch?v=98j3XacsocQ> (2024)
- VERIFIED: Oriented rest-pose ellipses align cuts and limit projection through the body. <https://diyhpl.us/~bryan/papers2/Rendering%20wounds%20in%20Left%204%20Dead%202.pdf> (2010)
- VERIFIED: HideBoneByName scales the bone to zero; attached components are not hidden. <https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/USkinnedMeshComponent/HideBoneByName?lang=en-US>, <https://forums.unrealengine.com/t/hidebonebyname-does-not-affect-attached-components/2852162> (2026)
- VERIFIED: Batch ground stamps into one canvas session; a shared render target can replace many ground decals. <https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UKismetRenderingLibrary/DrawMaterialToRenderTarget?lang=en-US>, <https://www.unrealengine.com/tech-blog/optimizing-blood-and-vfx-systems-in-ue5-for-let-them-come-onslaught> (2025)
- SPECULATION: Store stamp times to dry blood without redrawing.

**Open questions:** Measured GPU cost on the target hardware; whether fixed zones are noticeable at 2–6 m; 5.9-specific ground render-target faults; gravity-aware blood cost.

**Confidence:** Medium-high for the established techniques; medium-low for performance and untested 5.9 implementation details.
