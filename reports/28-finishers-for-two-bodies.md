# 28 — Finishers for two bodies
Written 30 December 2026.

**Labels:** VERIFIED = multiple solid sources; REPORTED = one source or a credible post; SPECULATION = my inference. Link statuses below use the brief's separate meanings. X was searched first and yielded few technical accounts; most detail came from forums, talks and Epic. Nothing was tested in-engine for this report.

## 1. Three things that should change what we do
- **Plan separate contact correction for different body sizes; aligning roots is not enough.** VERIFIED: Monolith forced characters to one scale during sync actions [1][1]; an indie developer uses IK to a neck target [2][2].
- **Neither main alignment plugin is marked production-ready in UE 5.9.** REPORTED: Epic labels Motion Warping **Beta** and Contextual Animation **Experimental**, both with a caution about shipping [3][3] [4][4].
- **Set timing and key poses before handing work to AI, and judge the moving result, not only measurements.** VERIFIED: Monolith's in-house timing pass improved outsourced work [1][1]; an AI user still saw stiffness after his metrics passed [5][5].

Working without motion capture is a real constraint: Monolith said it could not have built its system without mocap [1][1]. Sloclap hand-keyed most of *Sifu*, yet used mocap for takedowns and reworked those by about 80% [6][6].

## 2. Exact steps

**Authoring the pair**
1. Before any keyframe, put both Blender armatures at world origin, facing the same way (typically −Y), and apply Location, Rotation and Scale; export separately. In Unreal, enable root motion and set **Root Motion Root Lock** to **Zero**. REPORTED [7][7]. Another recorded method is a separate sync reference bone under the root, or simple per-character offsets. VERIFIED [8][8] [9][9].
2. Monolith loaded both characters, real in-game scales and weapons into one Maya scene, then ordered work: rough alignment, timing, key poses, and only then IK for contacts, baked back to the skeleton. REPORTED [1][1]. For Honor: raw capture → synchronise characters, timing and poses → camera pass → team review → integration. REPORTED [10][10].
3. **Sword:** Epic attaches weapons to a socket (Skeleton Tree → bone → **Add Socket**) [11][11]. During a contact, Monolith made the sword tip the parent of the sword arm's IK, blending in and out of that state [1][1]. REPORTED each. I found no source describing the sword as the permanent parent of the hand. 
4. **Different sizes:** Monolith quickly scaled victims to 110% during sync actions and drifted survivors back afterwards, hiding both transitions [1][1]. The alternative is runtime IK: **Two Bone IK**, with **IK Bone**, **Effector Location** set in **World Space** from the victim's socket, **Joint Target Location** for the elbow, and **Allow Stretching** [12][12]. REPORTED each [2][2] [12][12].

**UE 5.9 alignment — maturity as documented**
- **Motion Warping — Beta.** Enable the plugin; set **EnableRootMotion**; add **Motion Warping** component; montage notify **Add Notify State → Motion Warping**, from near the start until the strike. Root Motion Modifier: **Scale** or **Skew Warp**. Set **Warp Target Name**, **Warp Translation**, **Warp Rotation**, **Rotation Type** (Default/Facing), **Ignore ZAxis**. C++: **AddOrUpdateWarpTargetFromLocationAndRotation** or **AddOrUpdateWarpTargetFromComponent**. New in 5.9: warp point offsets accept sockets, previously a socket name silently fell back to identity; targets can be cached when the notify begins. REPORTED (Epic documentation) [13][13] [14][14] [15][15].
- **Contextual Animation — Experimental.** Add **ContextualAnimSceneActorComponent** to both actors. Create a **Roles Asset** and **Contextual Anim Scene**; set **Primary Role**; **New AnimSet** assigns one montage per role, collision behaviour and attachment; **Mesh to scene** adjusts offsets. Add **Warp Point Definitions**, click **Update Warp Points**, and use matching warp names in both montages. C++: **BP_CreateContextualAnimSceneBindingsForTwoActors**, then **StartContextualAnimScene**; **TransitionContextualAnimScene** changes section. Selection criteria include distance, cone and trigger area. The **IK Window** notify has **GoalName**, **BlendIn** and **BlendOut**. VERIFIED for setup [9][9] [16][16]; API REPORTED [17][17] [18][18] [19][19]. Setup evidence is from 5.3–5.6, not 5.9.
- **Sequencer.** Tag possessed-actor bindings (**RMB → Tags…**), then **Set Binding by Tag** with **Allow Bindings from Asset** off to replace the original actor. For placement, enable **Override Instance Data** and set **Transform Origin Actor**. REPORTED [20][20] [21][21]. Epic's pages give no maturity label for these.
- **Sync markers.** **Add Sync Marker… → New Sync Marker…**; same marker names and **Group Name**, **Method = Sync Group**. Followers change speed and have their notifies suppressed. Epic documents this for aligning animations within an Animation Blueprint, such as locomotion, and for montages blending out. REPORTED [22][22]. Those pages do not describe synchronising two separate characters.
- **Final IK.** **Control Rig** and **IK Rig** plugin pages state no Beta or Experimental label, and neither explicitly says Production. **Full Body IK**, a dependency of IK Rig, lives under **Plugins/Experimental** but its page has no status sentence. REPORTED [23][23] [24][24] [25][25].

**Victim, physics and entry**
- Sho Stilo starts a death with a strong impact reaction on the first frame; engine transitions soften it, so he checks it in-game. His game is stylised. REPORTED [26][26]. Gogan describes the main body driving the motion while hands and arms drag behind; overlap is added to limb keys. REPORTED [27][27].
- Physics (UE 5.9): assign a **Physics Asset**; **Set All Bodies Below Simulate Physics** starts simulation at a chosen bone; ramp **Set All Bodies Below Physics Blend Weight** from 0 to 1 each tick. REPORTED [28][28]. **Physics Control** also exists; its plugin page states no maturity [29][29]. Switch before the death montage returns towards idle. REPORTED [30][30].
- **Entry:** Naughty Dog gated each paired attack on range, facing and a clear line of motion [31][31]. Monolith authored separate entries for front, back and grounded states [1][1]. Doom chose glory kills by the body part aimed at [32][32]. Montages support **EMontageBlendMode::Inertialization**, which needs an Inertialization node after the montage's slot [33][33]. Entry methods: VERIFIED overall; each example REPORTED. Entry methods: VERIFIED overall; each example REPORTED. Selecting the closest of several short entries from the current blade position, then blending to a shared contact, is one possible combination. SPECULATION.

**Camera and rhythm.** Developer comments below are REPORTED. I could not time any of these by the second: no source found gives a per-second breakdown, and I cannot watch video. The five below are reference footage only; only developer comments are included.
- *Ghost of Tsushima*, finishers from 6:52 [34][34]. No timing found.
- *God of War Ragnarök* [35][35]. Weapons gained their own finishing moves [36][36].
- *The Last of Us Part II* [37][37]. Shorter finishers when other enemies were nearby, longer when alone; slight camera roll and shake on impacts [38][38].
- *Sekiro* [39][39]. No timing found.
- *Kingdom Come: Deliverance II* [40][40]. The video title says four weapons give four executions. No timing found.
- For Honor's developers describe the camera pass after synchronisation [10][10]. Monolith avoided camera cuts, added slow motion and moving cameras, and authored two or three camera angles with fallback to the gameplay camera [1][1].

## 3. Cases
1. **Monolith, *Shadow of War*** [1][1]. Before: paired kills were costly; the team cited three days each, reduced to 1.5 with mocap. Outsourced work still needed fixes; victims varied in size. Change: in-house hour-long timing and posing pass before outsourcing; runtime scale locking. Result: close to 2,500 sync actions shipped; a team playthrough showing a strong reaction is how they judged success. One lead engineer spent roughly his last three months troubleshooting.
2. **For Honor, Sohei execution** [10][10]. Before: horizontal blade pinned the enemy's head. A weapon change left the weapon off the floor. Change: retargeted the horizontal blade to the heart and the vertical blade to the head; the opponent ended nearly kneeling. I could not see the final result.
3. **Blender to Unreal throw** [7][7]. Before: pair exported separately. First fault: wrong victim axes; renaming and export settings cleared it. Second: characters tilted and warped through the floor. Advice: apply transforms before animating, otherwise redo the animation. Resolution of the second fault is not reported.
4. **Contextual Animation, UE 5.6** [16][16]. Before: alignment worked only face to face. Advice: warp settings per role, update warp points, matching notifies, disable **UseControllerRotationYaw** on the player. No confirmation from the original poster.
5. **Ragdoll switch** [30][30]. Before: ragdoll never started. Fix proposed: time it from the montage and trigger 0.2 s before the end, because a late switch made the body spring towards idle. The poster thanked the helper but did not explicitly confirm the fix. Separately, a UE 5.4 user saw all momentum lost at the switch; no fix was shown [41][41].
6. **Naughty Dog physics** [42][42]. Before: ragdolls floated in-game but behaved correctly in debug tools; days of damping tweaks seemed to help. Cause given by a programmer: the relevant setting was hardcoded. Check the running game's actual values.
7. **AI keyframes in Blender** [5][5]. Before: realistic-gravity prompts produced unusable motion. Change: more rules, then deleting the whole skill set and defining world-space trajectories, weapon paths and timing before solving keys. Faults: weightless sword, stiff limbs, twisted wrists. Cost: over 200 conversation rounds in three days. The author reported better results, but the motion was stylised, single-character, and he could not reproduce it in other models.

## 4. What goes wrong when AI makes the movement
- **Missed or penetrating contact.** Generated two-person motion stops short or passes through the body [43][43]. Check front and side stills at contact; measure blade-to-skin distance. VERIFIED [43][43] [44][44].
- **Video depth errors.** Epic's free Markerless Motion Capture is Beta in 5.9: one performer, static camera, Windows only [45][45]; props and other people should not occlude the body [46][46]. Arcnel saw wrong depth, overlapping hands and arms clipping into the body on 5.8; a 24-second clip took about nine and a half minutes [44][44]. Orbit to a side view unavailable to the original camera. 
- **Hand and wrist faults.** Agents produced reversed hands and 166° wrist flips in one frame; fixed with a dedicated hand solver and wrist rotation limits. Scrub the grip frame by frame [47][47]. REPORTED.
- **Sliding, jitter and timing.** Raw capture shows foot sliding and loose timing; Monolith fixed timing before locking contacts [1][1]. A two-person video pipeline measures foot slide, jitter, separation and mesh collisions, and renders a side-by-side review [48][48]. Watch a fixed side camera: planted feet or knees should stay still. VERIFIED.
- **Stiff, weightless movement despite correct grips.** The sword may track its grip exactly while the swing looks light; all joints may move together. Play at full speed and watch the tip's arc [5][5]. REPORTED.

Hype: video-to-motion and agent demonstrations are mostly authors' own showcases [48][48] [49][49]. **Licences:** Kailli's skill code is MIT [47][47]. The two-person pipeline's code is MIT, but it uses GVHMR and SMPL-X with separate third-party terms [48][48]; I did not confirm commercial rights, so do not assume it is free for a commercial release.

## Could not confirm
A realistic, sourced order of movement for neck, chest and side wounds; hold lengths; when the legs lose strength; per-second camera timings; costs in money; and any practitioner report of these features working in UE 5.9. The fetch of Avery Adams's God of War Ragnarök reel on Vimeo returned 403.

## Implications
- Body-size range affects both the rig and the animation plan, so it is worth settling as a fact before producing all three kills. SPECULATION.
- The Beta and Experimental labels mean a fallback of two montages started together remains relevant. SPECULATION.
- One performer per video means two-person captures need a separate alignment and contact pass. SPECULATION, based on [45][45].

## 5. Links
*Link status: verified = opened and it says so; reported = somebody says so; guessed = uncertain. X posts were read through X search or retrieval.*

1. Camille Chu and John Piel, Monolith (GDC 2018 talk) — 8 Feb 2021 — <https://www.youtube.com/watch?v=j0Bl_nBonos> — **verified**
2. @TrumpVideoGame, X — 15 Jul 2026 — <https://x.com/TrumpVideoGame/status/2077414948003590178> — **verified**
3. Epic, Motion Warping plugin index — UE 5.9, accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/MotionWarping?lang=en-US> — **verified**
4. Epic, ContextualAnimation plugin index — UE 5.9, accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/ContextualAnimation?lang=en-US> — **verified**
5. @icebakbum, X article (Chinese) — 19 Dec 2026 — <https://x.com/icebakbum/status/2134377441330385380> — **verified**
6. Kevin Roger, Sloclap, Point'n Think — 14 Dec 2023 — <https://www.pointnthink.fr/en/interview-kevin-roger-sifu/> — **verified**
7. Retroguy82 and brs-sebascova, Epic forum — 18–24 Mar 2026 — <https://forums.unrealengine.com/t/problem-with-importing-paired-animations-wrestling-throws-grapples-etc/2707105> — **verified**
8. MostHost_LA, PlayingKarrde and others, Epic forum — 29–30 Oct 2020 — <https://forums.unrealengine.com/t/whats-the-process-for-animating-two-characters-together/152882> — **verified**
9. Alvaro Jover-Alvarez, Devtricks — 1 Mar 2024 — <https://vorixo.github.io/devtricks/contextual-anim/> — **verified**
10. For Honor developers, Warriors' Den (archived by For Honor Updates) — 24 Jul 2024 — <https://www.youtube.com/watch?v=x30APHXYat4> — **verified**
11. Epic, Skeletal Mesh Sockets — UE 5.9, accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/skeletal-mesh-sockets-in-unreal-engine?lang=en-US> — **verified**
12. Epic, Two Bone IK — UE 5.9, accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/animation-blueprint-two-bone-ik-in-unreal-engine?lang=en-US> — **verified**
13. Epic, Motion Warping — UE 5.9, accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/motion-warping-in-unreal-engine?lang=en-US> — **verified**
14. Epic, UMotionWarpingComponent — UE 5.9, accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/MotionWarping/UMotionWarpingComponent?lang=en-US> — **verified**
15. Epic, UE 5.9 release notes — 10 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes?lang=en-US> — **verified**
16. Kaydo007 and Deeroy08, Epic forum — 5 Dec 2025; 26 May 2026 — <https://forums.unrealengine.com/t/contextual-animation-not-auto-aligning-actors-zombie-bite-from-side-back-misaligned/2682350> — **verified**
17. Epic, UContextualAnimSceneActorComponent — UE 5.9, accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/ContextualAnimation/UContextualAnimSceneActorCompone-?lang=en-US> — **verified**
18. Epic, UContextualAnimUtilities — UE 5.9, accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/ContextualAnimation/UContextualAnimUtilities?lang=en-US> — **verified**
19. Epic, UAnimNotifyState_IKWindow — UE 5.9, accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/ContextualAnimation/UAnimNotifyState_IKWindow?lang=en-US> — **verified**
20. Epic, Set Binding by Tag — UE 5.9, accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/Sequencer/Player/Bindings/SetBindingbyTag?lang=en-US> — **verified**
21. Epic, Level Sequences with Dynamic Transforms — UE 5.9, accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/creating-level-sequences-with-dynamic-transforms-in-unreal-engine?lang=en-US> — **verified**
22. Epic, Sync Groups — UE 5.9, accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/animation-sync-groups-in-unreal-engine?lang=en-US> — **verified**
23. Epic, Control Rig plugin index — UE 5.9, accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/ControlRig?lang=en-US> — **verified**
24. Epic, IK Rig plugin index — UE 5.9, accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/IKRig?lang=en-US> — **verified**
25. Epic, Full Body IK plugin index — UE 5.9, accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/FullBodyIK?lang=en-US> — **verified**
26. Sho Stilo, Riot Games (DevGAMM) — 5 May 2025 — <https://www.youtube.com/watch?v=PfZRZx5ExRU> — **verified**
27. Gogan, death animation tutorial — 28 May 2024 — <https://www.youtube.com/watch?v=x3IpJdIObCU> — **verified**
28. Epic, Physics-Based Animation — UE 5.9, accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/physics-driven-animation-in-unreal-engine?lang=en-US> — **verified**
29. Epic, PhysicsControl plugin index — UE 5.9, accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/PhysicsControl?lang=en-US> — **verified**
30. vnvtkan and BRGJuanCruzMK, Epic forum — 15–17 Mar 2026 — <https://forums.unrealengine.com/t/problem-with-ragdoll-activation-dead-animation/2706232> — **verified**
31. Ming-Lun Chou via Game Developer — 21 Jul 2021 — <https://www.gamedeveloper.com/design/how-naughty-dog-defined-melee-attacks-and-behaviors-in-i-the-last-of-us-part-ii-i-> — **verified**
32. Alex Wiltshire, PC Gamer — 18 Feb 2017 — <https://www.pcgamer.com/the-dark-art-of-creating-gorgeous-death-animations/> — **verified**
33. Epic, EMontageBlendMode — UE 5.9, accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/EMontageBlendMode?lang=en-US> — **verified**
34. GAME 4 Ref, Ghost of Tsushima combat animations — 25 Sep 2024 — <https://www.youtube.com/watch?v=uXcCugXLDfE> — **verified**
35. Trophygamers, God of War Ragnarok finishing moves — 8 Nov 2022 — <https://www.youtube.com/watch?v=Ros_2Xpsf70> — **verified**
36. Bruno Velazquez, interviewed by Eurogamer — 21 Oct 2022 — <https://www.eurogamer.net/moving-kratos-a-deep-dive-into-god-of-war-ragnaroks-animation> — **verified**
37. Geralt Roach, The Last of Us Part II takedowns and finishers — 1 Jul 2021 — <https://www.youtube.com/watch?v=PB8tUL_a-pw> — **verified**
38. Lee Davis, interviewed by Eric Jacobus — 5 May 2023 — <https://www.youtube.com/watch?v=_qe14wDrbig> — **verified**
39. Hatenak Le Petit Bridé, Sekiro executions — 1 Apr 2019 — <https://www.youtube.com/watch?v=wodFkPrFUag> — **verified**
40. Silenced Red Mage, Kingdom Come: Deliverance II executions — 23 Feb 2025 — <https://www.youtube.com/watch?v=TxXHijMvVv4> — **verified**
41. Neoptolemus, Epic forum — 18 Nov 2024 — <https://forums.unrealengine.com/t/blending-ragdoll-from-animation-montage-in-5-4/2133601> — **verified**
42. Michal Mach, Naughty Dog (GDC 2017 talk) — 26 Dec 2018 — <https://www.youtube.com/watch?v=7S-_vuoKgR4> — **verified**
43. RoCoCo authors, arXiv — 1 Dec 2026 — <https://arxiv.org/html/2612.02450v1> — **verified**
44. Mukai, Arcnel — 13 Jul 2026 — <https://note.com/arcnel/n/n172a2b162ee0?hl=en> — **verified**
45. Epic, MetaHuman 5.9 release notes — UE 5.9, accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/metahuman/metahuman-5-9-release-notes-in-unreal-engine?lang=en-US> — **verified**
46. Epic, MetaHuman Animator video capture guidelines — UE 5.9, accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/metahuman/metahuman-animator-video-capture-guidelines-in-unreal-engine?lang=en-US> — **verified**
47. Rémi Carbonne / Kailli, blender-procedural-animation-skill — undated, accessed 30 Dec 2026 — <https://raw.githubusercontent.com/remi-kailli/blender-procedural-animation-skill/main/README.md> — **verified**
48. squall01337, mixamo-llm-mocap — undated, accessed 30 Dec 2026 — <https://raw.githubusercontent.com/squall01337/mixamo-llm-mocap/main/README.md> — **verified**
49. @KotariX, X — 26 Oct 2026 — <https://x.com/KotariX/status/2114596042109010140> — **verified**

[1]: https://www.youtube.com/watch?v=j0Bl_nBonos
[2]: https://x.com/TrumpVideoGame/status/2077414948003590178
[3]: https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/MotionWarping?lang=en-US
[4]: https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/ContextualAnimation?lang=en-US
[5]: https://x.com/icebakbum/status/2134377441330385380
[6]: https://www.pointnthink.fr/en/interview-kevin-roger-sifu/
[7]: https://forums.unrealengine.com/t/problem-with-importing-paired-animations-wrestling-throws-grapples-etc/2707105
[8]: https://forums.unrealengine.com/t/whats-the-process-for-animating-two-characters-together/152882
[9]: https://vorixo.github.io/devtricks/contextual-anim/
[10]: https://www.youtube.com/watch?v=x30APHXYat4
[11]: https://dev.epicgames.com/documentation/unreal-engine/skeletal-mesh-sockets-in-unreal-engine?lang=en-US
[12]: https://dev.epicgames.com/documentation/unreal-engine/animation-blueprint-two-bone-ik-in-unreal-engine?lang=en-US
[13]: https://dev.epicgames.com/documentation/unreal-engine/motion-warping-in-unreal-engine?lang=en-US
[14]: https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/MotionWarping/UMotionWarpingComponent?lang=en-US
[15]: https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes?lang=en-US
[16]: https://forums.unrealengine.com/t/contextual-animation-not-auto-aligning-actors-zombie-bite-from-side-back-misaligned/2682350
[17]: https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/ContextualAnimation/UContextualAnimSceneActorCompone-?lang=en-US
[18]: https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/ContextualAnimation/UContextualAnimUtilities?lang=en-US
[19]: https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/ContextualAnimation/UAnimNotifyState_IKWindow?lang=en-US
[20]: https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/Sequencer/Player/Bindings/SetBindingbyTag?lang=en-US
[21]: https://dev.epicgames.com/documentation/unreal-engine/creating-level-sequences-with-dynamic-transforms-in-unreal-engine?lang=en-US
[22]: https://dev.epicgames.com/documentation/unreal-engine/animation-sync-groups-in-unreal-engine?lang=en-US
[23]: https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/ControlRig?lang=en-US
[24]: https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/IKRig?lang=en-US
[25]: https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/FullBodyIK?lang=en-US
[26]: https://www.youtube.com/watch?v=PfZRZx5ExRU
[27]: https://www.youtube.com/watch?v=x3IpJdIObCU
[28]: https://dev.epicgames.com/documentation/unreal-engine/physics-driven-animation-in-unreal-engine?lang=en-US
[29]: https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/PhysicsControl?lang=en-US
[30]: https://forums.unrealengine.com/t/problem-with-ragdoll-activation-dead-animation/2706232
[31]: https://www.gamedeveloper.com/design/how-naughty-dog-defined-melee-attacks-and-behaviors-in-i-the-last-of-us-part-ii-i-
[32]: https://www.pcgamer.com/the-dark-art-of-creating-gorgeous-death-animations/
[33]: https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/EMontageBlendMode?lang=en-US
[34]: https://www.youtube.com/watch?v=uXcCugXLDfE
[35]: https://www.youtube.com/watch?v=Ros_2Xpsf70
[36]: https://www.eurogamer.net/moving-kratos-a-deep-dive-into-god-of-war-ragnaroks-animation
[37]: https://www.youtube.com/watch?v=PB8tUL_a-pw
[38]: https://www.youtube.com/watch?v=_qe14wDrbig
[39]: https://www.youtube.com/watch?v=wodFkPrFUag
[40]: https://www.youtube.com/watch?v=TxXHijMvVv4
[41]: https://forums.unrealengine.com/t/blending-ragdoll-from-animation-montage-in-5-4/2133601
[42]: https://www.youtube.com/watch?v=7S-_vuoKgR4
[43]: https://arxiv.org/html/2612.02450v1
[44]: https://note.com/arcnel/n/n172a2b162ee0?hl=en
[45]: https://dev.epicgames.com/documentation/metahuman/metahuman-5-9-release-notes-in-unreal-engine?lang=en-US
[46]: https://dev.epicgames.com/documentation/metahuman/metahuman-animator-video-capture-guidelines-in-unreal-engine?lang=en-US
[47]: https://raw.githubusercontent.com/remi-kailli/blender-procedural-animation-skill/main/README.md
[48]: https://raw.githubusercontent.com/squall01337/mixamo-llm-mocap/main/README.md
[49]: https://x.com/KotariX/status/2114596042109010140

## RESEARCH BRIEF
**Question:** How can a very small team make two-body sword finisher animations connect, line up in UE 5.9 and transition into death, without a mocap studio?

**Key findings:**
- VERIFIED — Pair the bodies in one scene; fix timing and poses before contact IK. Monolith locked victim scale during sync actions; others use IK. [Camille Chu and John Piel, 8 Feb 2021](https://www.youtube.com/watch?v=j0Bl_nBonos) [For Honor developers, 24 Jul 2024](https://www.youtube.com/watch?v=x30APHXYat4) [@TrumpVideoGame, 15 Jul 2026](https://x.com/TrumpVideoGame/status/2077414948003590178)
- VERIFIED — Root exports need consistent origins and orientations; mismatched exports misalign the pair. [Retroguy82 and brs-sebascova, 18–24 Mar 2026](https://forums.unrealengine.com/t/problem-with-importing-paired-animations-wrestling-throws-grapples-etc/2707105) [MostHost_LA, 29–30 Oct 2020](https://forums.unrealengine.com/t/whats-the-process-for-animating-two-characters-together/152882)
- REPORTED — UE 5.9: Motion Warping is Beta; Contextual Animation is Experimental. [Epic, UE 5.9](https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/MotionWarping?lang=en-US) [Epic, UE 5.9](https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/ContextualAnimation?lang=en-US)
- REPORTED — Sequencer can bind existing actors by tag and change origin; sync markers are documented for blending within Animation Blueprints. [Epic, UE 5.9](https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/Sequencer/Player/Bindings/SetBindingbyTag?lang=en-US) [Epic, UE 5.9](https://dev.epicgames.com/documentation/unreal-engine/creating-level-sequences-with-dynamic-transforms-in-unreal-engine?lang=en-US) [Epic, UE 5.9](https://dev.epicgames.com/documentation/unreal-engine/animation-sync-groups-in-unreal-engine?lang=en-US)
- VERIFIED — Games select finishers from entry conditions or aimed body part and gate starts. [Camille Chu and John Piel, 8 Feb 2021](https://www.youtube.com/watch?v=j0Bl_nBonos) [Ming-Lun Chou via Game Developer, 21 Jul 2021](https://www.gamedeveloper.com/design/how-naughty-dog-defined-melee-attacks-and-behaviors-in-i-the-last-of-us-part-ii-i-) [Alex Wiltshire, 18 Feb 2017](https://www.pcgamer.com/the-dark-art-of-creating-gorgeous-death-animations/)
- REPORTED — Ragdoll by ramping physics blend weight; switching too late or losing velocity causes visible jumps. [Epic, UE 5.9](https://dev.epicgames.com/documentation/unreal-engine/physics-driven-animation-in-unreal-engine?lang=en-US) [Neoptolemus, 18 Nov 2024](https://forums.unrealengine.com/t/blending-ragdoll-from-animation-montage-in-5-4/2133601) [vnvtkan and BRGJuanCruzMK, 15–17 Mar 2026](https://forums.unrealengine.com/t/problem-with-ragdoll-activation-dead-animation/2706232)
- VERIFIED — AI and video motion miss contacts, misjudge depth and can look stiff even when measurements pass. [@icebakbum, 19 Dec 2026](https://x.com/icebakbum/status/2134377441330385380) [Mukai, 13 Jul 2026](https://note.com/arcnel/n/n172a2b162ee0?hl=en) [RoCoCo authors, 1 Dec 2026](https://arxiv.org/html/2612.02450v1)

**Open questions:** Wound-specific death sequencing; per-second camera timings; performance and stability of these plugins in a shipping 5.9 build; commercial licences for third-party video-capture models.

**Confidence:** Medium for engine features and alignment methods; low for death sequencing and camera timing. Troy makes all design decisions.
