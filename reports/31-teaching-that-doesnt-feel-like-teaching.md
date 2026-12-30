# Brief 31: The first ten minutes: teaching a fight without it feeling like a lesson

**Date:** 30 December 2026. Searches used only general words, nothing about our own project: X first, then forums, talks, articles and Epic documentation. **VERIFIED** = opened and confirmed; **REPORTED** = single account; **SPECULATION** = inference.

## 1. Three things that should change what we do

1. **Stopping at every step is disputed:** players and developers complain about waiting without control and repeated testing [1][2][3]; one step-by-step sword drill was still praised [4] (VERIFIED: mixed evidence).
2. **Teaching too little also loses players:** Elden Ring had to signpost its optional tutorial [5], and one playtesting firm found poor onboarding in nearly half its indie games [6] (VERIFIED).
3. **Several shipped games isolate moves early and combine them in a live fight:** Tsushima, Yotei, Sekiro and Sifu all follow this order [7][8][9][10] (VERIFIED).

## 2. Exact steps

These are implementation options using free, built-in Unreal features. Functions are **VERIFIED** in documentation; their combination is untested (**SPECULATION**).

1. **Controller prompts:** add Enhanced Input contexts with `AddMappingContext` and remove them with `RemoveMappingContext` [11]. Feed actions to `UCommonActionWidget::SetEnhancedInputAction` [12]; use `UCommonInputSubsystem::GetCurrentInputType` for other device-dependent UI [13]. Project Settings > Game > Common Input Settings > **Enable Enhanced Input Support** is required. Epic's UE 5.9 page still labels this integration Experimental and does not recommend shipping with it [14].
2. **Stop or slow:** `UGameplayStatics::SetGamePaused` stops the game; `SetGlobalTimeDilation` slows it. `GetRealTimeSeconds` ignores pausing and dilation, so it suits real-time prompt timers [15]. Restore time after completion, skipping and restarting; NOSTRA encountered saves stuck in slow motion [16].
3. **Record outcomes:** send blocked, deflected, early or out-of-range results through `UAbilitySystemBlueprintLibrary::SendGameplayEventToActor` with an `FGameplayTag`. It sends nothing if the actor lacks an Ability System Component [17].
4. **Warnings:** place `UAnimNotifyState` windows on enemy montages, starting warnings in `NotifyBegin`; use one window per blow for double attacks. `UAnimNotifyState_TimedNiagaraEffect` is available in UE 5.9 [18]. Pair colour with shape or sound [19].
5. **Measure:** log time without control, failures and later unprompted use per lesson (**SPECULATION**, following [1]).

## 3. Cases and findings

### First ten minutes (question 1)
Play order only, except where times appear; **?** = not found. All eight are close-up fights.

| Game | Order taught; who speaks | Stops, repeats, release |
|---|---|---|
| Ghost of Tsushima, sword [7][20] | Mounted attack; battle attack and dodge; later Uncle Shimura teaches attacks, block, parry, spear dodge and healing | Voice and on-screen prompts; ends in sparring, then one live opponent |
| Ghost of Yotei, sword [8][21] | Cinematic; town fight teaches block, light attack, throwing a dropped weapon; then target switching | First enemies come singly; next is a group, then a boss |
| Sekiro, sword [22] | Climbing and stealth; Kuro gives sword and healing; two guards practise combat | No compulsory trainer here; Hanbei's later training is optional [9] |
| Sifu, fists [10][23] | One opponent: block, attack; six fighters; thrown objects; group; boss | Edited video: basics 0:37, brawl 3:19, boss 8:10. More tutorials over credits |
| Batman: Arkham Asylum, fists [24] | Long cinematic walk; strike and counter; Batarangs; another small fight | Second fight reuses countering; ? stops, ? repeats |
| Devil May Cry 5, sword/guns [25] | Climb; one enemy: melee, gun, lock-on; pack; launcher; boss | Extra lessons only "If the Tutorial is on"; intended lost boss fight |
| Lies of P, close weapons [26] | Lamp; choose weapon; single puppet; healing; three puppets; melee plus ranged enemy | Groups grow; ? speaker, ? stops |
| Stellar Blade, sword [27][28] | Follow Tachy: weak and heavy attacks; new enemy: block/parry; skills; healing | Companion gives short barks; video boss at 9:06 |

### Trainer lines (question 2)
- Ghost of Tsushima, Shimura: "Don't block too early. Disguise your intent. Block as late as you can." (13 words). After a failed defence: "Good thing these are wooden swords." (6). [20] (**VERIFIED**).
- Sekiro, Hanbei: "A warm body that can't die might prove useful to you. I volunteer mine." (14). Moving to combined combat: "I think it's about time we tried something closer to a real fight, don't you?" (15) [9] (**VERIFIED**).
- Shimura corrects timing through fighting advice ("Disguise your intent"), jokes about mistakes and leaves the buttons to on-screen prompts [7][20] (**VERIFIED**).

### Waiting or continuing; mixing; failure (questions 3 and 5)
- Waiting protects slow readers: one player needs three times as long to read. Accessibility guidance favours dismissing text by player action, or allowing replay or pausing [29] (**VERIFIED**). Experienced players are served by opt-outs: Nightreign allows disabling prompts, skipping and replaying [30][31] (**VERIFIED**).
- Hanbei's separate drills unlock free combat, then applied drills (consecutive deflections, thrusts, sweeps), then applied free combat [9]. For Honor went from dummies to one, several and then a moderate opponent, repeating each task two or three times [4] (**VERIFIED**).
- Hanbei's training does no Vitality damage and can be left at any moment [9]. Khazan and Sifu offered easier difficulty and, in Sifu, repeatable training [32][33] (**VERIFIED**).

### Feedback and attack signs (questions 4 and 7)
- Sekiro separates a deflection (high clang, sparks) from a block (duller ring) [22]. NOSTRA shows one result word beneath its timing ring [16] (**VERIFIED**). Shimura voices a different correction for each mistake [20].
- For Honor warned with an arrow and a grunt; its ordinary matches used softer cues, which the reviewer found harder to read [4] (**REPORTED**). Arkham counters use lightning bolts [24]. Ghost of Tsushima based its blue/red glints on God of War's yellow/red rings [34]; red marks an unblockable [20] (**VERIFIED**).
- Sekiro's red danger sign only announces danger; the animation distinguishes thrust, sweep and grab [35]. Sucker Punch found realistic sword speeds too fast to react to [36]. Ghost of Yōtei added hand signals for called shots, "not just another glint" [21] (**VERIFIED**). I found no sign that is never understood.

### Player views (question 6)
- ResetEra users disliked forced repeat tutorials and ones they could not revisit [37] (**REPORTED**).
- Kotaku praised For Honor's repeated practice [4]. One X user praised Absolum's skippable trainer as preparation for the boss [38]. Another quit Sifu during its tutorial, later skipped it, and lost the first fight [39] (**REPORTED**).

### Cases
1. **Itchie, 19 Dec 2025 [1][2] — REPORTED.** Before: mobile players dropped out. Went wrong: extra explanations went unread; logs showed players disliked waiting. Changed: merged actions, cut 30 seconds. Result: he saw better retention; no figures.
2. **Ubisoft, For Honor, 8 Jun 2023 [40] — VERIFIED.** Before: earlier trials caused player frustration. Changed: much shorter tutorials, all unlocked, optional, plus a bot match. Went wrong: redundancy, Ubisoft says. Result: no measure published.
3. **Cameron Koch, Elden Ring, 19 Apr 2022 [5] — VERIFIED.** Before: optional tutorial was easily missed. Changed: patch 1.04 added a compulsory pointer; the tutorial stayed optional. Went wrong: the entrance was unclear. Result: the prompt appears before leaving; uptake not published.
4. **Neo Miles, NOSTRA, 22 Sep 2026 [16] — REPORTED.** Before: testers did not know when to parry. Changed: moving timing ring, graded results, cue sound. Went wrong: old saves stayed in slow motion; repaired. Result: tester outcome not published.
5. **Junho Lee, Khazan, 24 Jun 2025 [32] — REPORTED.** Before: Normal and Easy modes. Went wrong: players quit rather than lower difficulty to Easy. Changed: renamed modes and default, added Beginner. Result: used usage data beforehand; later outcome not published.
6. **Solo developer, r/gamedev, 8 Dec 2026 [3] — REPORTED.** Before: a bakery simulation taught and tested every feature. Went wrong: 2–3 months of implementation; players felt it was a class. Changed: short core loop, details in a help window. Result: some players progressed alone; no figures. Different genre.

**Hype:** Itchie's viral post (over 2.2 million views) concerns an unnamed mobile game and gives no data [1]. The onboarding statistics come from a firm selling playtesting [6]. Tsushima and Yotei are big-studio games.

## 4. What goes wrong when AI does it

I found no direct account of AI building a combat tutorial; visual checks here are **SPECULATION** unless labelled.
- **Wrong engine details:** two AI models made the same mistakes on UE 5.9 questions when answering without lookup (**REPORTED**) [41]. A correct-looking prompt film would not reveal this; compare the implementation with Epic docs [14].
- **Wrong button:** remapping before a melee tutorial could lock a player in Destiny Rising (**REPORTED**) [42]. Film the lesson after remapping block: the displayed icon should match the controller button used.
- **Persistent slow motion:** seen after a non-AI update [16] (**REPORTED**). Film after skipping, dying and finishing; everything still moves slowly.
- **False success:** players act unexpectedly [3], and the lesson advances when a swing misses. In film, praise appears without blade contact.
- **Obscured warnings:** subtitles, effects or camera shake hide the wind-up. Check still frames of each first warning, including in greyscale [19].

## Could not find / not confirmed
- Minute-by-minute timings, total word counts, stopping behaviour and repetition counts for most openings.
- Comparable trainer lines about healing or calling for help; most development costs and measured post-change results.
- Direct reports of AI-built combat tutorials. Most X results lacked detail. Two unused Reddit pages could not be opened (listed below).

## 5. Links

*verified* = opened and confirmed; *reported* = single account; *guessed* = inferred.

1. Itchie (@itchie_tatsumi), X post — 19 Dec 2025 — <https://x.com/itchie_tatsumi/status/2001947000292692236> — *verified*
2. Amber V, AUTOMATON WEST — 24 Dec 2025 — <https://automaton-media.com/en/news/players-hate-them-and-they-wont-even-try-to-look-for-them-until-they-absolutely-have-to-japanese-game-developers-discuss-the-pitfalls-of-tutorials/> — *verified*
3. r/gamedev solo developer (username not shown), six months on a tutorial — 8 Dec 2026 — <https://www.reddit.com/r/gamedev/comments/1yfvhrq/i_spent_6_months_on_my_games_tutorial_heres_what/> — *verified*
4. Cecilia D'Anastasio, Kotaku, For Honor's Tutorial Is Very Good — 14 Feb 2017 — <https://kotaku.com/for-honors-tutorial-is-very-good-1792358053> — *verified*
5. Cameron Koch, GameSpot, Elden Ring tutorial patch — 19 Apr 2022 — <https://www.gamespot.com/articles/elden-ring-easy-to-miss-tutorial-is-now-much-more-obvious/1100-6502591/> — *verified*
6. r/IndieDev playtesting company WePlaytestGames (username not shown) — 18 Jul 2026 — <https://www.reddit.com/r/IndieDev/comments/1uzpb17/we_playtested_over_2000_indie_games_here_are_the/> — *verified*
7. Angie Harvey et al., IGN, Ghost of Tsushima Prologue — updated 21 Jun 2024 — <https://www.ign.com/wikis/ghost-of-tsushima/Prologue> — *verified*
8. KBABZ et al., IGN, Ghost of Yotei Prologue — updated 23 Oct 2025 — <https://www.ign.com/wikis/ghost-of-yotei/Prologue_Walkthrough> — *verified*
9. Sekiro Fandom wiki contributors, Hanbei the Undying — undated (accessed 30 Dec 2026) — <https://sekiro-shadows-die-twice.fandom.com/wiki/Hanbei_the_Undying> — *verified*
10. Samuel Heaney et al., IGN, Sifu Prologue — 8 Feb 2022 — <https://www.ign.com/wikis/sifu/Prologue> — *verified*
11. Epic Games, Enhanced Input subsystem interface, UE 5.9 — accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/EnhancedInput/IEnhancedInputSubsystemInterface?lang=en-US> — *verified*
12. Epic Games, UCommonActionWidget, UE 5.9 — accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/CommonUI/UCommonActionWidget?lang=en-US> — *verified*
13. Epic Games, UCommonInputSubsystem, UE 5.9 — accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/CommonInput/UCommonInputSubsystem?lang=en-US> — *verified*
14. Epic Games, Using CommonUI with Enhanced Input, UE 5.9 — accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/using-commonui-with-enhnaced-input-in-unreal-engine?lang=en-US> — *verified*
15. Epic Games, UGameplayStatics, UE 5.9 — accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UGameplayStatics?lang=en-US> — *verified*
16. Neo Miles, NOSTRA parry update, via GameHypes — 22 Sep 2026 — <https://gamehypes.com/news/parry-update-contact-point-counter-chain-and-bullet-time> — *verified*
17. Epic Games, SendGameplayEventToActor — accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/GameplayAbilities/UAbilitySystemBlueprintLibrary/SendGameplayEven-?lang=en-US> — *verified*
18. Epic Games, UAnimNotifyState, UE 5.9 — accessed 30 Dec 2026 — <https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UAnimNotifyState?lang=en-US> — *verified*
19. Game Accessibility Guidelines, colour alone — undated (accessed 30 Dec 2026) — <https://gameaccessibilityguidelines.com/ensure-no-essential-information-is-conveyed-by-a-fixed-colour-alone/> — *verified*
20. Knowll (author not shown), Ghost of Tsushima walkthrough — undated; image path dated Jun 2020 — <https://www.knowll.com/g/766/ghost-of-tsushima-100-walkthrough> — *verified*
21. Theodore Fishman, GDC 2026 slides, Ghost of Yōtei — 2026 (search listing 1 Apr 2026) — <https://media.gdcvault.com/gdc2026/Slides/Fishman_Theodore_honing_the_blade_evolving_combat_for_ghost_of_yotei.pdf> — *verified*
22. Clayton Petras et al., IGN, Sekiro Ashina Reservoir — updated 6 Apr 2019 — <https://www.ign.com/wikis/sekiro-shadows-die-twice/Ashina_Reservoir_(Tutorial)> — *verified*
23. JustCG, YouTube, Sifu walkthrough (edited recording) — 21 Feb 2022 — <https://www.youtube.com/watch?v=UxgYNsiW2h0> — *verified*
24. Jason Venter et al., IGN, Batman: Arkham Asylum Intro / Intensive Treatment — updated 16 Apr 2017 — <https://www.ign.com/wikis/batman-arkham-asylum/Intro_/_Intensive_Treatment> — *verified*
25. Casey DeFreitas et al., IGN, Devil May Cry 5 Prologue — updated 8 Mar 2019 — <https://www.ign.com/wikis/devil-may-cry-5/Prologue> — *verified*
26. Sam Stewart et al., IGN, Lies of P Krat Central Station — updated 18 Oct 2023 — <https://www.ign.com/wikis/lies-of-p/Krat_Central_Station> — *verified*
27. Callum Williams et al., IGN, Stellar Blade 7th Airborne Squad — updated 10 May 2024 — <https://www.ign.com/wikis/stellar-blade/7th_Airborne_Squad_Walkthrough> — *verified*
28. Michelle _, YouTube, Stellar Blade mission 1 — 3 Jul 2026 — <https://www.youtube.com/watch?v=zEoBj8SReag> — *verified*
29. Game Accessibility Guidelines, text prompts at own pace — undated (accessed 30 Dec 2026) — <https://gameaccessibilityguidelines.com/allow-players-to-progress-through-text-prompts-at-their-own-pace/> — *verified*
30. Bandai Namco Europe, Elden Ring Nightreign starter guide — 17 Jun 2025 — <https://en.bandainamcoent.eu/elden-ring/news/elden-ring-nightreign-the-official-starter-guide> — *verified*
31. Suman Biswas, Deltia's Gaming, Nightreign tutorial replay — 6 Jun 2025 — <https://deltiasgaming.com/how-to-replay-the-tutorial-in-elden-ring-nightreign/> — *verified*
32. Junho Lee (Khazan_CM), Khazan difficulty dev note, via GameHypes — 24 Jun 2025 — <https://gamehypes.com/news/dev-note-the-background-behind-the-difficulty-rework-and-the-june-update> — *verified*
33. Sampad Banerjee, GamingBolt, Sifu 1.08 patch notes — 3 May 2022 — <https://gamingbolt.com/sifu-update-adds-difficulty-options-advanced-training-mode-and-more> — *verified*
34. PlayStation.Blog, editors and designers on God of War (2018) — 4 Oct 2022 — <https://blog.playstation.com/2022/10/04/game-developers-explain-what-makes-god-of-war-2018s-combat-tick/> — *verified*
35. Fextralife contributors, Sekiro Perilous Attacks — edited 15 Sep 2026 — <https://sekiroshadowsdietwice.wiki.fextralife.com/Perilous+Attacks> — *verified*
36. Chris Zimmerman, PlayStation.Blog, Ghost of Tsushima katana — 23 Jun 2020 — <https://blog.playstation.com/2020/06/23/ghost-of-tsushima-mastering-the-katana/> — *verified*
37. Mary Celeste, Jakenbakin and others, ResetEra — 24 Dec 2025 — <https://www.resetera.com/threads/%E2%80%9Cplayers-hate-them-and-they-won%E2%80%99t-even-try-to-look-for-them-until-they-absolutely-have-to-%E2%80%9D-japanese-game-developers-discuss-the-pitfalls-of-tutorial.1391914/> — *verified*
38. Sebastian Sohn, X post on Absolum — 29 Dec 2026 — <https://x.com/sebastiansohn/status/2138016604491596042> — *verified*
39. Ast Jiete (@Jiete), X post on Sifu — 20 Aug 2026 — <https://x.com/Jiete/status/2090349081709461920> — *verified*
40. Ubisoft, For Honor New Onboarding Process FAQ — 8 Jun 2023 — <https://www.ubisoft.com/en-gb/game/for-honor/news-updates/2WLJVU7sD6bHeX721QFxdW/new-onboarding-process-faq> — *verified*
41. RemotePlum6727, Epic Developer Community Forums, AI quiz on UE 5.9 — 25 Dec 2026 — <https://forums.unrealengine.com/t/i-quizzed-two-ai-models-on-ue-5-9-heres-what-both-got-wrong/2887538> — *verified*
42. @QuenteyN, X post on remapping before a melee tutorial in Destiny Rising — 28 Aug 2025 — <https://x.com/QuenteyN/status/1961103245553664317> — *verified*

Could not open (not cited): Reddit, r/IndieDev, 4 Sep 2025 — <https://www.reddit.com/r/IndieDev/comments/1n88lk1/we_reworked_our_tutorial_to_be_less_learning_by/> — *reported* (search listing only); Reddit, r/aigamedev, 30 Nov 2026 — <https://www.reddit.com/r/aigamedev/comments/1y96tfw/agentdriven-level-production-in-unreal-58-failure/> — *reported* (search listing only).

```text
RESEARCH BRIEF
Question: How do action games teach close combat in the first ten minutes, especially through a short trainer, without it feeling like a lesson?
Key findings:
- VERIFIED: Waiting without control draws complaints; step-by-step drills are also sometimes praised. (19 Dec 2025: https://x.com/itchie_tatsumi/status/2001947000292692236) (14 Feb 2017: https://kotaku.com/for-honors-tutorial-is-very-good-1792358053) (8 Dec 2026: https://www.reddit.com/r/gamedev/comments/1yfvhrq/i_spent_6_months_on_my_games_tutorial_heres_what/)
- VERIFIED: Hidden or absent tutorials also cause problems. (19 Apr 2022: https://www.gamespot.com/articles/elden-ring-easy-to-miss-tutorial-is-now-much-more-obvious/1100-6502591/) (18 Jul 2026: https://www.reddit.com/r/IndieDev/comments/1uzpb17/we_playtested_over_2000_indie_games_here_are_the/)
- VERIFIED: Training moves from isolated actions to combined fights. (undated (accessed 30 Dec 2026): https://sekiro-shadows-die-twice.fandom.com/wiki/Hanbei_the_Undying) (undated; image path dated Jun 2020: https://www.knowll.com/g/766/ghost-of-tsushima-100-walkthrough)
- VERIFIED: Trainer corrections can be short, in character and specific to the mistake. (undated; image path dated Jun 2020: https://www.knowll.com/g/766/ghost-of-tsushima-100-walkthrough)
- VERIFIED: Waiting helps slower readers; opt-outs and replay help experienced players. (undated (accessed 30 Dec 2026): https://gameaccessibilityguidelines.com/allow-players-to-progress-through-text-prompts-at-their-own-pace/) (17 Jun 2025: https://en.bandainamcoent.eu/elden-ring/news/elden-ring-nightreign-the-official-starter-guide)
- REPORTED: Players may quit rather than choose help labelled as easier. (24 Jun 2025: https://gamehypes.com/news/dev-note-the-background-behind-the-difficulty-rework-and-the-june-update)
Open questions: Exact opening timings; limits of a four-minute trainer; results after most developer changes.
Confidence: Medium. Many first-hand accounts, few measured outcomes.
```
