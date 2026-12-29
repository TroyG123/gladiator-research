# Brief 17: markerless motion capture that holds up in a fight

29 December 2026. X searches, which were repeatedly rate-limited, yielded few detailed first-hand accounts, so forums, blogs and Epic's livestream fill the gaps. Attached videos were not watched; findings come from text and the livestream transcript.

## 1. Three things that could change the approach

- **Angle and visibility affect capture:** Epic says its solver invents hidden limbs; its presenter used about 40°, noting that a pure side view hides an arm. **VERIFIED** [1] [2]
- **Sudden jumps and jitter have different causes:** in 5.8, poses snapped between processing chunks; two users traced position jumps to chunking, and Epic still acknowledged chunk discontinuities in November. **VERIFIED** [3] [4] [1]
- **Export route for a custom character:** Epic's 5.9 docs specify this route and say older performer solves must be reprocessed to get SMPL-FN. **REPORTED** [5] [6]

## 2. Cases

Newest first. All are **REPORTED** unless marked. 

1. **KANA, 11 Dec 2026, UE 5.9 (X).** [8] Solved 16 seconds of AI-generated dance in about 11 minutes and retargeted to Manny. Problem: finger grip around a light stick. Fix: adjusted only the gripping fingers by script. Evidence: side-by-side video; author reports little foot sliding.
2. **Ken O'Donnell, 9 Dec 2026, UE 5.8 (YouTube).** [10] Filmed himself at home for a kitchen scene. Problem: MetaHuman took about 38 minutes per take (length unstated), with substantial foot-sliding cleanup. Change: switched to RGB MoCap, about five minutes per take. Evidence: visual comparison only.
3. **ShadeLurk, 23 Nov 2026, UE 5.9 (X).** [11] Tagged CapCut campaign post. Generated videos → MetaHuman extraction → Kimodo in AnimGenOffline → Blender for prop gripping. Evidence: claims synchronised comparisons. Problem, fix details and settings not given.
4. **Ben Kidd, 19 Nov 2026, Epic livestream (version unstated; SMPL-FN discussed).** [1] Put his tightrope capture on a non-MetaHuman zebra. Problem: hooves passed through the beam; later a toe caught on a ledge. Fix: physics control rig, then invisible planes and a ramp; baked the result. Evidence: before/after demonstration.
5. **@ChukwukaNwobi, 18 Nov 2026, BlendCap, version unstated (X).** [12] Side-view run. Problem: left and right limbs swapped for frames 60–141. Fix: compared knee bend and foot height with a front capture and mirrored flipped frames. Evidence: none shown.
6. **@EvanMMD20, 25 Oct 2026, QuickMagic, version unstated (X).** [13] Made a dance capture. Problem: hand, wrist and arm motion wrong. Fix: corrected those (method unstated). Evidence: attached media only.
7. **Alex Moon, 23 Oct 2026, UE 5.8.** [7] Filmed a phone combo (Epic-sponsored). Problem: captured hit fell on frame 14; the existing hit, sound and reaction were on frame 19. Fix: cut walk-in and walk-out, rotated root 90°, then changed timing and poses on a Control Rig layer. Evidence: played in game; toggling the layer shows before and after.
8. **FrostbitLab, 21–22 Sep 2026, UE 5.8.** [14] Walk across a 5 × 5 m area. Problem: character leaned progressively towards its start. Fix: Blend Source Translation = 1 in Pelvis Motion of RTG_SMPL_MH. Evidence: author says it seemed solved.
9. **Nagi, 30 Aug 2026, UE 5.8.** [15] Captured dance for an mGear rig based on MetaHuman. Problems: portrait video imported rotated; fists became open hands; hips wobbled when seated. Fixes: landscape filming, slightly bent fingers in the IK Retargeter pose, removed excessive hip movement in Maya. Evidence: visual checks after correcting the retargeter pose.
10. **Ciprian Stanciu, 1 Aug 2026, UE 5.8 era.** [3] Long captures. Problem: pose snaps every processing chunk. Fix: changed plugin constant `InnerWindow` from 192 to the clip length, then added rolling-average smoothing after export. Evidence: author says snapping disappeared.
11. **Fardnury and brs-rachid, Jul–Aug 2026, UE 5.8.** [16] Capture faced 180° the wrong way. Fix: Bake to Control Rig, additive layer, `body_Offset_ctl` −180°, bake out. Evidence: original poster confirmed it worked. Aftermath: he reported missing IK bone data after baking. [17]
12. **Mukai, Arcnel, 13 Jul 2026, UE 5.8.** [18] Several iPhone tests. Problem: arms clipped into the body; overlapping hands holding a golf club and a cat tracked poorly. Fix: none reported. Evidence: side-by-side videos.

## 3. Steps and settings by name

- **Filming:** one performer, fixed tripod, straight-on neutral height, full body with margin, even diffused light, contrasting fitted clothes, visible shoes. HD or 4K, 60 fps, H.264 at CRF 18 or better, about 25 Mbps for HD. **VERIFIED** for tripod, light and contrast [2] [19]; frame-rate figures **REPORTED** [2]. Epic's written guidance says straight-on, while Epic's livestream favours three-quarter views [1]. No Epic lens or distance figure found; Rokoko warns against ultra-wide and fisheye lenses and suggests chest height **REPORTED** [19].
- **Solve, 5.9:** Live Link Hub → Capture Manager → Mono Video Ingest; MetaHuman Performance → Body Tracking on, Facial Tracking off, Head Movement Mode = Disable. Trim first. **REPORTED** [6] [15]. Enable Tilt Correction is on by default in 5.9 **REPORTED** [5]. In 5.8, users could enter the performer's height instead of auto height **REPORTED** [20].
- **Retarget, 5.9:** Export Animation → **Performer Skeleton** → IK Retargeter to the custom character. Default performer-to-MetaHuman retargeter: `RTG_SMPLFN_MH`. **REPORTED** [6] [5]. Compare against the unretargeted solve: Epic's Michael Black said something was lost when transferring to MetaHuman **REPORTED** [21].
- **Retargeter settings:** documented on the 5.8 page shown under 5.9 docs; **REPORTED** [22]. Pelvis Motion → Scale Horizontal for height differences and Blend to Source Translation (the leaning fix; it uses exact source position, so different body sizes may not suit it **SPECULATION**); Pin Bones locks weapon IK bones to a hand; Filter Bones → One Euro Filter for chosen bones, Responsiveness 0.3–0.8 (higher is snappier), Velocity Cutoff Hz starting at 15–30.
- **Order observed:** trim → retarget to the target → correct selected limbs and contacts on additive or override layers → retime and align the hit → check the baked result in game **REPORTED** [7] [1]. No source established one universal order.
- **Hips, weapons, hidden limbs:** an override layer with keyed weight (1 = fully locked) fixes a hand or foot while the body keeps its captured motion **REPORTED** [1]. Older Blender method for two-handed swords: IK bone constraints (2022) **REPORTED** [23]. Fingers were overlaid with a hand-pose layer **REPORTED** [7].
- **Shoulders (2023 only):** one user rotated `clavicle_l` and `clavicle_r` in the retarget pose to stop drooping; the original poster found this caused other unwanted motion **REPORTED** [24].
- **Weight:** after retiming, right-click keys → Smart Snap to return keys to whole frames. One Epic animator used a non-linear time-warp curve. **REPORTED** [1]. ICE_N generated fight motion, aligned attacks on the impact frame, then adjusted spacing around impact to add hit-stop **REPORTED** [9]. Animworks put a lightly cleaned clip into the game before polishing **REPORTED** [7].

## 4. Recurring mistakes

| Mistake and how to spot it | Instead |
|---|---|
| Chunk jumps: whole body shifts abruptly at intervals. **VERIFIED** [3] [4] | Solve one short action whole, or overlap chunks (ななな used 20 frames) and blend. **REPORTED** [4] |
| Wrong capture frame rate: only part of the video processes, or the rate reads 0 or 1 fps. **VERIFIED** [25] [26] | Match frame rates in Capture Data and the image media source (5.8). **VERIFIED** [25] [26] |
| Judging only from the filming angle: orbiting reveals wrong depth. **VERIFIED** [18] [27] | Inspect from front, side and above. **SPECULATION** |
| Feet clean before retargeting but sliding afterwards, especially with different limb lengths. **VERIFIED** [28] [1] | Scale root or pelvis travel to the target's proportions and watch for IK pops. **REPORTED** [28] |
| Trusting the preview or the Sequencer edit: 5.9 preview can stretch very tall or long-armed MetaHumans; 5.8 baking stretched one user's skeleton; Kimodo preview lost floor contacts on export. **VERIFIED** that previews and exports can differ [29] [30] [31] | Check the final baked asset in game. **SPECULATION** |

## 5. Ten-minute test

**SPECULATION:** proposed test and thresholds, not reported by a source. Use one already-solved three-second clip; solving itself takes longer. On an RTX 3090 in 5.8, 10 seconds with face and body took 5 min 37 s without a preview object and 9 min 41 s with one **REPORTED** [32]. That user found leaving Visualization Object empty fastest.

1. Minutes 0–2: compare source video, raw solve and retargeted character at the start, impact and end.
2. Minutes 2–4: low side view; measure each planted foot's horizontal drift and height above the floor.
3. Minutes 4–6: orbit around the target; check shoulders, hips, elbows and bone lengths.
4. Minutes 6–8: attach sword and shield; check grip distance per frame.
5. Minutes 8–10: trigger the attack with a controller in Play In Editor.

**Pass:** planted-foot drift ≤ 2 cm per contact; feet within 2 cm of the floor; bone lengths constant within 1%; no limb swaps or penetrations visible from the side; grip remains closed with no visible gap; character travels the expected distance and faces the target; hit, sound and reaction occur on the same frame. Also record minutes spent cleaning.

## 6. Free tools

Paid options are omitted.

- **MetaHuman Animator Markerless Motion Capture:** free, Fab Standard License [33]. MetaHuman is included in the Unreal Engine licence, free below US$1 million revenue, with standard Unreal terms above that [34]. Commercial games are permitted under that licence **REPORTED** [34] [35]. Epic describes commercial licensing generally; Michael Black, noting he was not a lawyer, said performer-skeleton output carries the same licence **REPORTED** [36]. Specific wording for performer output shipped on a custom character was not found. A 5.9 user reported Smart App Control blocking the plugin **REPORTED** [37].
- **Blender 5.3:** GNU GPL; the GPL does not apply to artwork made with it, so exported animations can be sold. **REPORTED** [38]
- **BlendCap:** GPL-3.0-or-later; body model under Meta SAM License. Its authors say captured animations may be used commercially. **REPORTED** [39]
- **FreeMoCap:** AGPL-3.0. Multi-camera. Commercial permission for exported animation is not explicitly stated in its FAQ. **REPORTED** [40]

**Hype:** Epic's launch figures (34% less foot sliding, 29% smoother motion) are vendor measurements **REPORTED** [41]. A user on 15 Dec 2026 still found the tool and its smoothing poor beyond simple gestures **REPORTED** [14]. Epic's 5.9 claim of less cleanup is also a vendor claim [5].

**Not found or unconfirmed:** manual cleanup time for a three-second clip; any hands-on account of filming with a shield; a complete 5.9-specific cleanup workflow tested by an independent user; whether the 5.8 `InnerWindow` behaviour remains in 5.9; how much of an actor's original timing typically survives.

## 7. Links

*verified* = opened and confirmed; *reported* = second-hand; *guessed* = inferred.

1. Unreal Engine, Inside Unreal markerless mocap deep dive — 19 Nov 2026 — verified — <https://www.youtube.com/watch?v=zd7DCFBLCcc>
2. Epic, Video Capture Guidelines (5.9 docs) — accessed 29 Dec 2026; undated — verified — <https://dev.epicgames.com/documentation/metahuman/metahuman-animator-video-capture-guidelines-in-unreal-engine?lang=en-US>
3. Ciprian Stanciu, Epic forum — 1 Aug 2026 — verified — <https://forums.unrealengine.com/t/2729293/52>
4. ななな on note — 22 Jun 2026 — verified — <https://note.com/nanana_monokaki/n/n24cd7e78a44e?hl=en>
5. Epic, MetaHuman 5.9 release notes — 10 Dec 2026 — verified — <https://dev.epicgames.com/documentation/metahuman/metahuman-5-9-release-notes-in-unreal-engine?lang=en-US>
6. Epic, Process and Export Mono Video Animation (5.9 docs) — accessed 29 Dec 2026; undated — verified — <https://dev.epicgames.com/documentation/metahuman/process-and-export-mono-video-animation-in-unreal-engine-and-unreal-editor-for-fortnite?lang=en-US>
7. Harvey Newman and Alex Moon, Animworks (Epic-sponsored) — 23 Oct 2026 — verified — <https://anim.works/unreal-engine-5-8-markerless-motion-capture/>
8. KANA on X — 11 Dec 2026 — verified — <https://x.com/KanaWorks_AI/status/2131378196977172858>
9. ICE_N on X — 28 Dec 2026 — verified — <https://x.com/ice_n_game/status/2137390008529268967>
10. Ken O'Donnell on YouTube — 9 Dec 2026 — verified — <https://www.youtube.com/watch?v=W60DaxoTr9M>
11. ShadeLurk on X (CapCut campaign tag) — 23 Nov 2026 — verified — <https://x.com/ShadeLurk/status/2124680889494131149>
12. @ChukwukaNwobi on X — 18 Nov 2026 — verified — <https://x.com/ChukwukaNwobi/status/2123098918502511002>
13. @EvanMMD20 on X — 25 Oct 2026 — verified — <https://x.com/EvanMMD20/status/2114369170527723688>
14. FrostbitLab and YuriNK, Epic forum — 21 Sep–15 Dec 2026 — verified — <https://forums.unrealengine.com/t/2833015/2>
15. Nagi, 海ノ風研究所 — 30 Aug 2026 — verified — <https://note.com/umikaze_lab/n/n741536966f03?hl=en>
16. Fardnury and brs-rachid, Epic forum — 23 Jul–9 Aug 2026 — verified — <https://forums.unrealengine.com/t/2737958/2>
17. Fardnury, IK bones after baking, Epic forum — 9 Aug 2026 — verified — <https://forums.unrealengine.com/t/2737958/7>
18. Mukai, Arcnel — 13 Jul 2026 — verified — <https://note.com/arcnel/n/n172a2b162ee0?hl=en>
19. Rokoko Vision 3.0 filming guidance — accessed 29 Dec 2026; undated — verified — <https://support.rokoko.com/hc/en-us/articles/48823622640785-Best-Practices-for-Video-Capture-Rokoko-Vision-3-0>
20. brs-rachid, body processing walkthrough, Epic forum — 14 Jul 2026 — verified — <https://forums.unrealengine.com/t/2733427/2>
21. Michael Black, loss in retargeting, on X — 22 Jun 2026 — verified — <https://x.com/Michael_J_Black/status/2068931368625578195>
22. Epic, Retargeting Operation Stack (5.8 page shown under 5.9 docs) — accessed 29 Dec 2026; undated — verified — <https://dev.epicgames.com/documentation/unreal-engine/retargeting-operation-stack-in-unreal-engine-5-8?lang=en-US>
23. Jan van den Hemel, BlenderNation — 10 Jun 2022 — verified — <https://www.blendernation.com/2022/06/10/using-two-handed-props-in-mocap-animation/>
24. Bian_yx, drooping shoulders, Epic forum — 18 Sep 2023 — verified — <https://forums.unrealengine.com/t/1300706/2>
25. TactileVisions, frame-rate fix, Epic forum — 27 Jun 2026 — verified — <https://forums.unrealengine.com/t/2729293/41>
26. Arata_5656 confirming fix, Epic forum — 27 Jun 2026 — verified — <https://forums.unrealengine.com/t/2729293/42>
27. Zadrelpro1, Epic forum — 8 Jul 2026 — verified — <https://forums.unrealengine.com/t/2729293/48>
28. toyxyz on X — 12 Nov 2026 — verified — <https://x.com/toyxyz3/status/2120734406554116230>
29. Epic, MetaHuman Known Issues 5.9 — accessed 29 Dec 2026; undated — verified — <https://dev.epicgames.com/documentation/metahuman/metahuman-known-issues-5-9-in-unreal-engine?lang=en-US>
30. alinator_bambie1, baking distortion, Epic forum — 6 Aug 2026 — verified — <https://forums.unrealengine.com/t/2741803/1>
31. WeThePeople541, Kimodo export, Epic forum — 16 Nov 2026 — verified — <https://forums.unrealengine.com/t/2856312/1>
32. AZanarddy, RTX 3090 processing test, Epic forum — 26 Jun 2026 — verified — <https://forums.unrealengine.com/t/2731703/1>
33. Epic, markerless plugin on Fab — updated 9 Nov 2026 — verified — <https://www.fab.com/listings/4095b8e0-3eff-44f1-acb4-cb40b99228b9?lang=en>
34. Epic, MetaHuman licensing — accessed 29 Dec 2026; undated — verified — <https://www.metahuman.com/license>
35. Epic, Unreal Engine EULA — accessed 29 Dec 2026; undated — verified — <https://www.unrealengine.com/eula/unreal>
36. Michael Black, licensing, on X — 3 Jul 2026 — verified — <https://x.com/Michael_J_Black/status/2072917249619292378>
37. Wambo_62, Smart App Control in 5.9, Epic forum — 27 Dec 2026 — verified — <https://forums.unrealengine.com/t/2888685/1>
38. Blender 5.3 licence manual — accessed 29 Dec 2026; undated — verified — <https://docs.blender.org/manual/en/latest/getting_started/about/license.html>
39. Arcomade, BlendCap licensing — accessed 29 Dec 2026; undated — verified — <https://github.com/Arcomade/BlendCap/blob/main/docs/14-licensing-and-credits.md>
40. FreeMoCap FAQ — accessed 29 Dec 2026; undated — verified — <https://docs.freemocap.org/documentation/frequently-asked-questions-faq.html>
41. Michael Black, Epic, launch post on X — 17 Jun 2026 — verified — <https://x.com/Michael_J_Black/status/2067342601511141875>

## RESEARCH BRIEF

**Question:** How do people turn single-camera markerless capture into fight animation on a custom character in Unreal Engine 5.9?

**Key findings:**
- Hidden limbs are invented by the solver; three-quarter filming exposes more. **VERIFIED** [[1]](https://www.youtube.com/watch?v=zd7DCFBLCcc) (19 Nov 2026) [[2]](https://dev.epicgames.com/documentation/metahuman/metahuman-animator-video-capture-guidelines-in-unreal-engine?lang=en-US) (accessed 29 Dec 2026; undated)
- Some jumps come from processing chunks rather than general jitter. **VERIFIED** [[3]](https://forums.unrealengine.com/t/2729293/52) (1 Aug 2026) [[4]](https://note.com/nanana_monokaki/n/n24cd7e78a44e?hl=en) (22 Jun 2026) [[1]](https://www.youtube.com/watch?v=zd7DCFBLCcc) (19 Nov 2026)
- 5.9: export Performer Skeleton, then retarget; reprocess old 5.8 solves. **REPORTED** [[5]](https://dev.epicgames.com/documentation/metahuman/metahuman-5-9-release-notes-in-unreal-engine?lang=en-US) (10 Dec 2026) [[6]](https://dev.epicgames.com/documentation/metahuman/process-and-export-mono-video-animation-in-unreal-engine-and-unreal-editor-for-fortnite?lang=en-US) (accessed 29 Dec 2026; undated)
- Corrections are usually local: override or additive layers for hands, feet and grips; targeted filtering. **VERIFIED** [[1]](https://www.youtube.com/watch?v=zd7DCFBLCcc) (19 Nov 2026) [[7]](https://anim.works/unreal-engine-5-8-markerless-motion-capture/) (23 Oct 2026) [[8]](https://x.com/KanaWorks_AI/status/2131378196977172858) (11 Dec 2026)
- Align the captured impact frame with the game's hit frame. **REPORTED** [[7]](https://anim.works/unreal-engine-5-8-markerless-motion-capture/) (23 Oct 2026) [[9]](https://x.com/ice_n_game/status/2137390008529268967) (28 Dec 2026)

**Open questions:** cleanup minutes per clip; best way to capture a shield arm; whether 5.9 removed chunk jumps; licence wording for performer-skeleton output.

**Confidence:** medium for filming, export and general cleanup methods; low for weapon-and-shield specifics and 5.9-specific user results.
