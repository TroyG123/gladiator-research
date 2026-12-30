# 36: Losing and the last blow

Labels: VERIFIED = multiple solid sources; REPORTED = one source or a credible post; SPECULATION = my inference. Dates are publication dates; undated pages were checked on 30 Dec 2026. Much of the detailed evidence comes from large studios; their showcase material and short promotional X clips are not evidence that a feature works for players.

## 1. Three things that should change what we do

1. **Treat five seconds as untested, with skipping available:** DOOM cut three-second finishers to about 1–1.5 seconds, and The Callisto Protocol had to patch in death skipping [1][2]. VERIFIED that length and repetition matter; the right length here is unknown.
2. **Compare a few target zones against free aiming, and preview the exact path:** Metal Gear Rising drew the cut line and followed it, but free cutting forced its animators to keep adding reactions until the end of development [3][4]. REPORTED (one studio, two authors).
3. **Finish the camera in the same orientation it started, or restore that orientation smoothly:** DOOM's animation director reported disorientation and nausea when finishers ended looking elsewhere [1][5][6]. VERIFIED that transitions need deliberate blending.

## 2. Exact steps

These are observed techniques plus a combined sequence (SPECULATION) for testing; the design remains Troy's. Epic links marked 5.9 are documentation only; I did not run the engine. All tools named are built into Unreal or Blender.

1. **Block both outcomes as animatics (Q2, Q5).** In Blender, put both rigs and the sword and shield in one scene, block contact poses first, and pick camera angles early. Vertex School plans, sets constraints and poses together, then cuts and adjusts poses slightly across the cut [7]. REPORTED. DOOM and Mortal Kombat also judged pacing from animatics [1][8]. VERIFIED. Absolver was entirely hand-animated because Sloclap couldn't afford motion capture [9]. REPORTED.
2. **Align the pair (Q5).** In UE 5.9 Motion Warping, add a Motion Warping notify state to each root-motion montage, use Skew Warp, and call Add or Update Warp Target; finish warping before contact [10]. REPORTED. Contextual Animation (5.9) depends on Motion Warping and IK Rig and offers `GetAlignmentTransform` and IK target queries, but Epic still marks it Experimental [11][12]. REPORTED. Sync problems persisted for one developer in August 2026 [13]. REPORTED.
3. **Aim and commit (Q2).** Map stick direction to a target zone, move the blade with Control Rig Full-Body IK (FullBodyIK plugin, 5.9) [14], and lock the chosen paired montage on confirm (combined procedure: SPECULATION). Use IK Retargeter (5.9) for characters of different proportions, then recheck contacts [15]. REPORTED. Use `UGameplayStatics::SetGlobalTimeDilation` for slow motion and `AActor::CustomTimeDilation` for one actor (5.9) [16][17]. REPORTED.
4. **Camera (Q3).** Use a Cine Camera Actor and set Current Focal Length and Focus Settings (5.9) [18]. Enter and leave with `APlayerController::SetViewTargetWithBlend` (Blend Time, Blend Func, Lock Outgoing; checked in 5.4) [19], using `VTBlend_EaseInOut` [20]. For Sequencer (5.9), keep the gameplay Animation Blueprint, use a Slot, set transform tracks' When Finished to Keep State, and enable Can Blend on the Camera Cut Track [21]. The Level Sequence Actor can disable movement and look input; `SetCinematicMode` gives manual control, relevant if players must still skip [21]. REPORTED. Gameplay Cameras camera-rig transitions are another option but are Experimental in 5.9 [22].
5. **Weight without gore (Q4).** Put one Anim Notify on the contact frame for sound, dust and `APlayerCameraManager::StartCameraShake` (Perlin pattern: amplitude and frequency, 5.9) [23][55]. Lies of P used montages and notifications for this timing [24]. For a quiet pause, lower music and crowd through Audio Modulation Control Buses and Control Bus Mixes (5.9), leaving breath audible [25]. After contact, blend to ragdoll with Physics Control's `SetBodyModifierPhysicsBlendWeight` (5.9) [26]. REPORTED.
6. **Hide imperfect contact (Q5).** Documented camera and cutting tricks: frame the face during a grapple, and cut on movement, adjusting poses slightly across the cut; cloth was added later as secondary motion [7]. REPORTED. Using the shield to occlude contact or Niagara dust to cover it is SPECULATION; I found no developer account proving either. Reset Chaos Cloth after a reset or teleport with Force Next Update Teleport and Reset (5.9) [27].
7. **Defeat and retry (Q1).** Use `APlayerCameraManager::StartCameraFade` (5.9), whose `bShouldFadeAudio` fades audio too [55]. Send natural end and skip through one cleanup path that restores time dilation, camera, input, audio and cloth. Drive skip and scene-length timing from real time, because forum replies describe default timers as following time dilation [28]. REPORTED. Preloading the retry is an untested implementation idea (SPECULATION).
8. **Results (Q6).** End the fight music deliberately, hold on the scene briefly, then fade in a skippable result overlay [29][30]. REPORTED for each element.

## 3. Cases

**Losing scenes (Q1).** VERIFIED: repeated defeat is treated as part of play, and studios reduce its cost with speed or narrative. Super Meat Boy: time spent restarting was the penalty [31][32]. Hotline Miami: instant restart [33]. Hades: developers built narrative events that vary with what happened in the run [34]. Dark Souls overlays "YOU DIED" [35]; Hollow Knight breaks the mask and fades to black [36]. Sekiro lets the player resurrect on the spot when available [37]. I couldn't find reliable measured durations, a survey of crowd shots or winners standing over the loser, or data on the tenth defeat. SPECULATION: ten unavoidable five-second scenes add nearly a minute. A skippable scene and instant retry need not conflict, but combat mashing could skip a first viewing unintentionally.

**Steering the last blow (Q2).** Besides cases below, Bushido Blade killed only if the edge or tip passed significantly through head, torso or upper legs (I couldn't open GameFAQs, 403) [38]. The Surge executes by severing the locked-on body part [39]. Hellish Quart maps four buttons to four attack angles; its animation is motion-captured [40]. Kingdom Come: Deliverance 2 reduced five directions to four [41]. All REPORTED. Sekiro marks an available deathblow, which gives no choice of target, with a red dot [42]. REPORTED. I found no evidence on pre-impact victim reactions or on how many repetitions precede skipping.

1. **DOOM (2016), Alex Wiltshire, 15 Jul 2016 [1].** Before: gore was lost on distant enemies; finisher animatics ran about three seconds. Change: close synced kills of 30–60 frames, chosen by where the player looked. Problem: nausea on exit; control loss was controversial. Check: the exit view matches the entry direction, and control returns before the victim's animation ends. REPORTED.
2. **Metal Gear Rising, Tetsuro Noda / Takashi Wagatsuma, 12 Feb 2013, and Hirokazu Takeuchi, 17 Jan 2013 [3][4].** Before: fixed dismemberments. Change: sticks set angle, position and elevation; a displayed line shows the cut; selecting a weak point gives energy. Problem: stick and camera roles caused arguments into late development; procedural reactions looked weak; cutting used huge memory. Check: the first cut follows the displayed line. Reviews both praised and criticised the controls [43][44]. VERIFIED on controls and mixed reception.
3. **Mortal Crux (solo indie), @MortalCrux, 8 Nov 2025–8 Oct 2026 [45][46][47].** Before: distant camera made finishers rigid. Change: zooms, then head tracking. Problem: manual camera rotation during tracking needed smoothing; long falls pulled away from frame. Check: the developer posted tracking videos; I did not view them, and there is no player data. REPORTED.
4. **The Callisto Protocol, Jessica Filby, 22 Dec 2022 [2].** Before: lengthy death scenes were mandatory. Change: the 15 Dec 2022 patch added skipping. Problem: players disliked repeating gory deaths. Check: death scenes can be skipped on all platforms. REPORTED.
5. **Hades, Alissa McAloon / Greg Kasavin, 13 Feb 2020 [34].** Before: conventional roguelike deaths retained gear. Change: prewritten narrative events chosen from events in the run. Problem addressed: rage-quitting and feeling time was wasted. Check: repeated deaths produce different conversations. REPORTED.
6. **CIDER deckbuilder, gamedecisiondiagram, 13 Oct 2026 [30].** Before: the killing blow cut straight to rewards. Change: a victory banner and particles, with click-to-continue. Problem: players barely registered the win; long locks were a concern. Check: the developer reports better feel only, with no testing data. REPORTED.
7. **Ghost of Tsushima, Theodore Fishman, 25 Nov 2020 [48][49].** Before: duels used low health. Change: phased duels separated by sword clashes. Problem: early duels ended too fast; later ones dragged. Check: testing feedback on length. REPORTED.
8. **Ryse, Dean Takahashi / Luis Esteves, 6 Nov 2013 [5]; God of War, Alan Bradley, 1 May 2018 [6].** Ryse iterated execution cameras four or five times to frame enemies and the execution, interpolating in and back out. God of War used close, wide-angle cameras "within the action" and moved continuously; the approach required very clean camera movement and transitions. Check: watch for a continuous return to the fight camera. Both REPORTED individually. Found no measured distance, height or focal length for a final three seconds.

**Weight (Q4).** Hellblade II keeps characters breathing through fatigue and injury because silence straight after a hit broke immersion [50]. Ghost of Tsushima ties breathing to fatigue and injury, and used temporary music early [51]; its GDC slides separate blocked and damaging feedback as sparks versus blood [49]. REPORTED. Mortal Kombat checked animatics before final effects [8]; Vertex School adds clothing after main animation [7]. The exact order of adding sound, silence, breath and hands: not found.

**Results (Q6).** Hades resolves its music on cue when a boss falls [29]. CIDER adds a separate skippable beat [30]. Both REPORTED. An instant overlay felt abrupt to that developer [30].

## 4. What goes wrong when AI does it

- **Contact misses:** in a December 2026 video benchmark, 40% of scripted interactions were absent [52]. REPORTED. Look for a blade stopping short of the body or passing through a shield, and for hands not touching.
- **Rubber limbs and separated clothing:** an AI-scripted Blender/Unreal project looked fine standing and failed when moving; elbow weight transitions were 17–20 cm versus 5–11 cm in a reference [53]. REPORTED. Check bent elbows and knees, and skin showing through cloth.
- **Wrong layer fixed:** another AI assistant rewrote an animation asset and repeatedly failed to repair it in code; frame-by-frame captures exposed this [54]. REPORTED. Look for a sudden broken or changed pose compared with the previous build.
- **Paired desynchronisation:** even manual UE5 takedowns went out of sync [13]. REPORTED. Watch the first and last frames for popping, sliding feet or characters jumping apart. SPECULATION that AI shares this fault.
- **Sticky state after skipping:** SPECULATION, based on timer and time-dilation behaviour [16][28]. Record a skip mid-scene: slow movement on retry, black screen, missing camera or cloth stretching would show it.
- **Weightless hits and camera disorientation:** SPECULATION for AI specifically; the underlying faults are documented [1][50]. Look for the victim reacting before contact, sound and contact differing by frames, or a cut crossing to the other side of the pair.
- Checking method: show frame, build and camera on a debug overlay and compare before/after video [54]; give numeric contact and foot-slide limits [53]. VERIFIED as a general approach.

## 5. Links

1. [How Doom's Glory Kills Maintain Momentum — Alex Wiltshire](https://www.rockpapershotgun.com/doom-glory-kills-mechanic) — 15 Jul 2016 — *verified*
2. [Callisto Protocol update lets players skip deaths — Jessica Filby](https://www.dexerto.com/gaming/the-callisto-protocol-update-finally-lets-players-skip-gruesome-deaths-2016696/) — 22 Dec 2022 — *verified*
3. [Rising and the Role of the Programmer — Tetsuro Noda, PlatinumGames](https://www.platinumgames.com/official-blog/article/4732) — 12 Feb 2013 — *verified*
4. [Reacting to Blade Mode — Hirokazu Takeuchi, PlatinumGames](https://www.platinumgames.com/official-blog/article/4708) — 17 Jan 2013 — *verified*
5. [Crytek Ryse interview — Dean Takahashi](https://gamesbeat.com/crytek-stayed-true-to-the-vision-of-hair-trigger-combat-in-ryse-son-of-rome-interview/) — 6 Nov 2013 — *verified*
6. [Creating God of War's Single-Shot Cinematography — Alan Bradley](https://variety.com/2018/gaming/features/god-of-war-single-shot-camera-1202793441/) — 1 May 2018 — *verified*
7. [Learn How To Animate A Takedown — Daniel Perry, Vertex School](https://www.vertexschool.com/resource_redirect/downloads/file-uploads/sites/3722/themes/3603799/downloads/ffe6c42-7c57-8013-cda6-6cbf4a2facd_Learn_How_To_Animate_A_Takedown_FREE_EBOOK_.pdf) — 10 Mar 2023 — *verified*
8. [Designing Mortal Kombat's famously bloody fatalities — Chris Kerr](https://www.gamedeveloper.com/design/designing-i-mortal-kombat-s-i-famously-bloody-fatalities) — 6 Mar 2019 — *verified*
9. [Absolver interview — Edwin Evans-Thirlwell](https://www.eurogamer.net/the-quest-for-the-ultimate-videogame-martial-art) — updated 11 May 2020 — *verified*
10. [Motion Warping 5.9 — Epic Games](https://dev.epicgames.com/documentation/unreal-engine/motion-warping-in-unreal-engine?lang=en-US) — undated, checked 30 Dec 2026 — *verified*
11. [ContextualAnimation 5.9 — Epic Games](https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/ContextualAnimation?lang=en-US) — undated, checked 30 Dec 2026 — *verified*
12. [UContextualAnimSceneAsset 5.9 — Epic Games](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/ContextualAnimation/UContextualAnimSceneAsset?lang=en-US) — undated, checked 30 Dec 2026 — *verified*
13. [Takedown sync issues — NeelFrostrain](https://x.com/NeelFrostrain/status/2086483788629168417) — 9 Aug 2026 — *verified*
14. [Control Rig Full-Body IK 5.9 — Epic Games](https://dev.epicgames.com/documentation/unreal-engine/control-rig-full-body-ik-in-unreal-engine?lang=en-US) — undated, checked 30 Dec 2026 — *verified*
15. [IK Rig Retargeting 5.9 — Epic Games](https://dev.epicgames.com/documentation/unreal-engine/ik-rig-animation-retargeting-in-unreal-engine?lang=en-US) — undated, checked 30 Dec 2026 — *verified*
16. [Set Global Time Dilation 5.9 — Epic Games](https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/Utilities/Time/SetGlobalTimeDilation?lang=en-US) — undated, checked 30 Dec 2026 — *verified*
17. [AActor 5.9 — Epic Games](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/AActor?lang=en-US) — undated, checked 30 Dec 2026 — *verified*
18. [Cinematic Cameras 5.9 — Epic Games](https://dev.epicgames.com/documentation/unreal-engine/cinematic-cameras-in-unreal-engine?lang=en-US) — undated, checked 30 Dec 2026 — *verified*
19. [Set View Target with Blend 5.4 — Epic Games](https://docs.unrealengine.com/5.4/en-US/BlueprintAPI/Game/Player/SetViewTargetwithBlend/) — undated, checked 30 Dec 2026 — *verified*
20. [EViewTargetBlendFunction 5.9 — Epic Games](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/EViewTargetBlendFunction?lang=en-US) — undated, checked 30 Dec 2026 — *verified*
21. [Blending Gameplay and Sequencer 5.9 — Epic Games](https://dev.epicgames.com/documentation/unreal-engine/blend-gameplay-animation-to-cinematic-animation-in-unreal-engine?lang=en-US) — undated, checked 30 Dec 2026 — *verified*
22. [Gameplay Camera System Quick Start 5.9 — Epic Games](https://dev.epicgames.com/documentation/unreal-engine/gameplay-camera-system-quick-start?lang=en-US) — undated, checked 30 Dec 2026 — *verified*
23. [Camera Shakes 5.9 — Epic Games](https://dev.epicgames.com/documentation/unreal-engine/camera-shakes-in-unreal-engine?lang=en-US) — undated, checked 30 Dec 2026 — *verified*
24. [Lies of P developer interview — Mike Williams](https://www.unrealengine.com/developer-interviews/lies-of-p-takes-inspiration-from-pinocchio-french-history-and-marries-them-with-soulslike-combat) — 29 Aug 2023 — *verified*
25. [Audio Modulation Reference 5.9 — Epic Games](https://dev.epicgames.com/documentation/unreal-engine/audio-modulation-reference-guide-in-unreal-engine?lang=en-US) — undated, checked 30 Dec 2026 — *verified*
26. [UPhysicsControlComponent 5.9 — Epic Games](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/PhysicsControl/UPhysicsControlComponent?lang=en-US) — undated, checked 30 Dec 2026 — *verified*
27. [Force Next Update Teleport and Reset 5.9 — Epic Games](https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/ClothComponent/ForceNextUpdateTeleportandReset?lang=en-US) — undated, checked 30 Dec 2026 — *verified*
28. [Timers not affected by Time Dilation — Lawendt and forum replies](https://forums.unrealengine.com/t/timers-not-affected-by-time-dilation/467657) — 4 Jul 2020 — *verified*
29. [The Sound of Hades — James Parkinson](https://gameplay.co/hades-game-music-sound-design-darren-korb-supergiant-games/) — 24 Dec 2020 — *verified*
30. [Adding a VICTORY Screen — gamedecisiondiagram](https://dev.to/gamedecisiondiagram/devlog-adding-a-victory-screen-to-fix-abrupt-combat-transitions-in-our-deckbuilder-13d0) — 13 Oct 2026 — *verified*
31. [Postmortem: Super Meat Boy — Edmund McMillen and Tommy Refenes](https://www.gamedeveloper.com/audio/postmortem-team-meat-s-i-super-meat-boy-i-) — 14 Apr 2011 — *verified*
32. [Game design tips from Edmund McMillen — Game Developer](https://www.gamedeveloper.com/design/raw-meat-game-design-tips-from-team-meat-s-edmund-mcmillen) — 1 Feb 2012 — *verified*
33. [Hotline Miami interview — Dave Cook](https://www.vg247.com/hotline-miami-interview-have-you-met-the-new-guy) — 5 Nov 2012 — *verified*
34. [How Supergiant weaves narrative rewards into Hades — Alissa McAloon](https://www.gamedeveloper.com/design/how-supergiant-weaves-narrative-rewards-into-i-hades-i-cycle-of-perpetual-death) — 13 Feb 2020 — *verified*
35. [Dark Souls wiki: Death — Dark Souls Fandom contributors](https://darksouls.fandom.com/wiki/Death) — undated, checked 30 Dec 2026 — *verified*
36. [Hollow Knight wiki: The Knight — Hollow Knight Wiki contributors](https://hollowknight.wiki/w/The_Knight) — undated, checked 30 Dec 2026 — *verified*
37. [Sekiro beginner's guide — Dave Tach and Jeffrey Parkin](https://www.polygon.com/sekiro-guide/2019/3/21/18256340/beginners-tips-tricks-posture-vitality-resurrection-unseen-aid-deathblow-stealth/) — 21 Mar 2019 — *verified*
38. [Bushido Blade strategy guide — leifpowers, GameFAQs](https://gamefaqs.gamespot.com/ps/196844-bushido-blade/faqs/23447) — 16 May 2003 — *reported* (could not open: 403; search excerpt only)
39. [The Surge combat guide — Ryan Gilliam](https://www.polygon.com/the-surge-guide/2017/5/16/15640128/combat-fighting-blocking-execution-combos/) — 16 May 2017 — *verified*
40. [Hellish Quart press kit — Kubold](https://www.hellishquart.com/presskit) — undated, checked 30 Dec 2026 (date on page: 16 Feb 2021) — *verified*
41. [How Kingdom Come: Deliverance 2 Evolves Its Combat — Len Hafer](https://www.ign.com/articles/how-kingdom-come-deliverance-2-evolves-its-combat) — 6 Dec 2024 — *verified*
42. [Sekiro vitality, posture and deathblows — Jeffrey Parkin](https://www.polygon.com/sekiro-guide/2019/3/21/18274151/vitality-posture-damage-deflect-deathblows/) — 21 Mar 2019 — *verified*
43. [Metal Gear Rising review — Mitch Dyer](https://www.ign.com/articles/2013/02/19/metal-gear-rising-revengeance-review) — 19 Feb 2013 — *verified*
44. [Metal Gear Rising review — Pramath, GamingBolt](https://gamingbolt.com/metal-gear-rising-revengeance-review) — 19 Feb 2013 — *verified*
45. [Finisher camera zooms — Mortal Crux](https://x.com/MortalCrux/status/1986954364833988682) — 8 Nov 2025 — *verified*
46. [Smoother finisher camera — Mortal Crux](https://x.com/MortalCrux/status/2003893139640320183) — 24 Dec 2025 — *verified*
47. [Finisher fall tracking — Mortal Crux](https://x.com/MortalCrux/status/2108302222442528957) — 8 Oct 2026 — *verified*
48. [Honoring the blade — Theodore Fishman](https://blog.playstation.com/2020/11/25/honoring-the-blade-the-lethality-contract-and-combat-balance-in-ghost-of-tsushima/) — 25 Nov 2020 — *verified*
49. [GDC 2021 lethality slides — Ted Fishman](https://media.gdcvault.com/GDC+2021/GDC21_ghost_lethality_tedf_v2.pdf) — 2021 (search index: 23 Aug 2022) — *verified*
50. [Behind the sound of Hellblade II — Jennifer Walden](https://www.asoundeffect.com/senuas-saga-hellblade-ii-game-audio/) — 25 Jul 2024 — *verified*
51. [Crafting Ghost of Tsushima's sound — Jennifer Walden](https://www.asoundeffect.com/ghost-of-tsushima-sound/) — 22 Jul 2020 — *verified*
52. [ANIMACT — Shweta Bhardwaj et al.](https://arxiv.org/html/2612.13992) — 8 Dec 2026 — *verified*
53. [AI-built characters, limbs bending — SmilingTile7359](https://forums.unrealengine.com/t/day-10-of-my-first-game-i-burned-a-pile-of-tokens-on-characters-before-finding-this-limbs-bending-like-a-hose/2888352) — 26 Dec 2026 — *verified*
54. [AI game-dev animation post-mortem — Squad Engineering](https://gist.github.com/FLY1NGSQU1RR3L/de4a3358a31611907f6c0e96ddf747a0/raw/539999b8a92db0e9f243520bd37f589c62a4fd50/ica-animation-postmortem.html) — 2 Aug 2026, corrected 4 Aug 2026 — *verified*
55. [APlayerCameraManager 5.9 — Epic Games](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/APlayerCameraManager?lang=en-US) — undated, checked 30 Dec 2026 — *verified*

## RESEARCH BRIEF

**Question:** How should a realistic third-person sword duel end, in a skippable loss with instant retry and a player-steered final blow?

**Key findings:**
- VERIFIED — Length and repetition matter: DOOM shortened three-second finishers to about 1–1.5 seconds, and The Callisto Protocol patched in skippable deaths. No source confirms that five seconds is ideal. https://www.rockpapershotgun.com/doom-glory-kills-mechanic (15 Jul 2016); https://www.dexerto.com/gaming/the-callisto-protocol-update-finally-lets-players-skip-gruesome-deaths-2016696/ (22 Dec 2022)
- REPORTED — Metal Gear Rising displayed the intended cut line and made the first cut follow it; free cutting greatly increased animation work. https://www.platinumgames.com/official-blog/article/4732 (12 Feb 2013); https://www.platinumgames.com/official-blog/article/4708 (17 Jan 2013)
- VERIFIED — Camera exit direction and smooth transitions matter: DOOM's mismatched exit views caused nausea; Ryse interpolated into and out of execution cameras. https://www.rockpapershotgun.com/doom-glory-kills-mechanic (15 Jul 2016); https://gamesbeat.com/crytek-stayed-true-to-the-vision-of-hair-trigger-combat-in-ryse-son-of-rome-interview/ (6 Nov 2013)
- REPORTED — Breathing and foley sustain weight without relying on gore. https://www.asoundeffect.com/senuas-saga-hellblade-ii-game-audio/ (25 Jul 2024)
- REPORTED — A short, skippable beat before rewards avoids an abrupt cut. https://dev.to/gamedecisiondiagram/devlog-adding-a-victory-screen-to-fix-abrupt-combat-transitions-in-our-deckbuilder-13d0 (13 Oct 2026)
- REPORTED — In UE 5.9 documentation, Contextual Animation and Gameplay Cameras are still Experimental. https://dev.epicgames.com/documentation/unreal-engine/API/PluginIndex/ContextualAnimation?lang=en-US ; https://dev.epicgames.com/documentation/unreal-engine/gameplay-camera-system-quick-start?lang=en-US (both undated, checked 30 Dec 2026)

**Open questions:** How long will playtesters watch a defeat before skipping, especially after repeated losses? How do victims signal the chosen target before impact? How many times do players enjoy steering a final blow before wanting to skip it? Does any-button skipping accidentally discard the first viewing?

**Confidence:** Medium for general principles and engine documentation; low for exact timings, camera measurements and repeated-play behaviour.
