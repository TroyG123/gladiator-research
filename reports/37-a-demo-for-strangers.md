# Brief 37: what makes strangers believe in a small team's demo within five minutes

Written 30 Dec 2026 (GMT). Generic search terms only; X was searched first but yielded few detailed developer accounts and much automated marketing. Findings: **VERIFIED** = several solid sources; **REPORTED** = one source or credible post; **SPECULATION** = inference. Bracketed numbers are dated links below. Options only; Troy decides.

## 1. The three things that should change what we do

1. **A tutorial-first opening is risky unless it feels like the real fight.** Players quit long, separate intros, yet games with no tutorial also lost players. **VERIFIED** [1, 2026](https://www.reddit.com/r/gamedev/comments/1q90ez7/spent_months_on_a_campaign_style_introtutorial/) [2, 2024](https://www.reddit.com/r/gamedev/comments/1eifhve/how_i_turned_around_my_demos_median_playtime/) [7, 2025](https://www.reddit.com/r/IndieDev/comments/1kzbo2c/postmortem_first_steam_game_from_a_solo_dev/).
2. **Judge the first minute by what an unfamiliar player does, not by the developer's own run.** In one browser game, 42% of tutorial losses happened within 47 seconds. **REPORTED** [3, 2026](https://www.reddit.com/r/gamedesign/comments/1vt3u36/success_45_more_players_came_back_for_a_second/). Another developer knew the controls too well to notice confusion. **REPORTED** [6, 2026](https://www.reddit.com/r/IndieDev/comments/1y28wc8/my_first_steam_game_10_days_sales_this_is_what_i/).
3. **If the demo is one boss, players who lose also need a route to the full game.** One developer found most players died before the ending and added a wishlist button to the game-over screen. **REPORTED** [29, 2026](https://x.com/NateButcher/status/2137957816249798940).

## 2. Steps and findings by question

**First sixty seconds.** The praised Half Sword demo went straight into narrow, core sword combat with no story [9, 2025](https://bossrush.net/2025/06/30/boss-rush-banter-half-sword-showcases-the-perfect-indie-demo/). **REPORTED**. I found no survey showing what good demos consistently show first. Measured losses:
- Idle Journey (browser game): 42% of all tutorial loss occurred within 47 seconds; by the end only 50.3% of the new cohort completed it [3, 2026](https://www.reddit.com/r/gamedesign/comments/1vt3u36/success_45_more_players_came_back_for_a_second/). **REPORTED**.
- Unstable Nuclear Reactor: 65% still playing at 10 minutes, 44% at 30 [6, 2026](https://www.reddit.com/r/IndieDev/comments/1y28wc8/my_first_steam_game_10_days_sales_this_is_what_i/). **REPORTED**. One X developer said 42% quit within ten minutes [5, 2026](https://x.com/joelindiedev/status/2135790040559071523). **REPORTED**.
- Across 130 demos, the median of median playtimes was 14 minutes; most developers designed for 30 [4, 2022, older data](https://howtomarketagame.com/2022/10/26/what-is-a-good-median-play-time-for-a-demo-benchmark/). **REPORTED**.
- Much repeated demo advice has no source behind it, so treat confident rules about ideal length with caution [31, 2026](https://recognizingpatterns.substack.com/p/a-guide-to-steam-demos). **REPORTED**.

**Faults that trigger "asset flip" or "AI made".** Comments point to a lack of care, inconsistent or recognisable untouched assets, and poor basics:
- "a bunch of other people's assets assembled badly" (Obey the Fist!, 2025) [14](https://steamcommunity.com/app/2570380/reviews/?l=english&browsefilter=toprated). **REPORTED**.
- A reviewer with six minutes' play cited a "dead, low-poly, laggy level", no volume setting and a stretched AI-generated menu background (Scariest Chris, 2026) [15](https://steamcommunity.com/app/4299850/reviews/?l=english&browsefilter=toprated). **REPORTED**.
- Extra fingers, odd proportions, robotic voices, unproofread text and undisclosed AI use [16, 2026](https://www.dexerto.com/gaming/steam-players-are-rejecting-lazy-and-soulless-generative-ai-games-study-finds-3439196/). **REPORTED**. Repetitive rooms and stupid enemy behaviour can reinforce that impression [17, 2025](https://steamcommunity.com/id/Akelaphobia/recommended/3232970/?l=english); the same perception of low effort appears across reviews [14](https://steamcommunity.com/app/2570380/reviews/?l=english&browsefilter=toprated)[19](https://www.reddit.com/r/unrealengine/comments/1pqcd9l/why_seeing_familiar_assets_makes_players_judge/). **VERIFIED** that reviewers associate these labels with perceived low effort.
- Forgiven by some: initially clunky physics when the sword combat is distinctive; responsive developers [18, 2026](https://steamcommunity.com/app/2397300/reviews/?browsefilter=toprated&p=1&l=english). Gun feel was praised even in a negative review [17, 2025](https://steamcommunity.com/id/Akelaphobia/recommended/3232970/?l=english). Some reviewers overlook AI used as a limited tool; others reject AI even when they enjoy the game [16, 2026](https://www.dexerto.com/gaming/steam-players-are-rejecting-lazy-and-soulless-generative-ai-games-study-finds-3439196/). **REPORTED**.

**Tutorial length.** No reliable threshold exists for action games.
- Idle Journey: separate, unguided tutorial completed by 36.5%; guided five-minute version by 44.4% in the comparable table [3, 2026](https://www.reddit.com/r/gamedesign/comments/1vt3u36/success_45_more_players_came_back_for_a_second/). **REPORTED**.
- One Steam demo lost stuck players within three minutes [12, 2026; self-promotional](https://www.linkedin.com/posts/siddhant-pandav-502507242_gamedev-indiedev-steamdemo-activity-7429240473409515520-c92z). **REPORTED**.
- A 15-minute mandatory intro lost players entirely [1, 2026](https://www.reddit.com/r/gamedev/comments/1q90ez7/spent_months_on_a_campaign_style_introtutorial/). **REPORTED**.
- Offering a first-run choice between a recommended guide and skipping raised tutorial completion from about 50% to 75% [10, 2025](https://www.reddit.com/r/gamedev/comments/1p3sw61/adding_a_start_screen_question_increased/). **REPORTED**. Shaving a tutorial too far also backfired [13, 2026](https://www.reddit.com/r/gamedev/comments/1yfvhrq/i_spent_6_months_on_my_games_tutorial_heres_what/). **REPORTED**.

**One boss as the whole demo.** 
- SKERDA ARMOR: a single challenging fight against one named character; later updates improved attack direction, lock-on camera and boss attacks [20](https://www.reddit.com/r/soulslikes/comments/1o5sqrf/gameplay_from_my_bossfight_demo_i_just_released/)[21](https://x.com/skerda_armor/status/1975594664955932798)[22](https://api.steampowered.com/ISteamNews/GetNewsForApp/v2/?appid=3814620&count=10&maxlength=0&feeds=steam_community_announcements). Cuts not stated. **REPORTED**.
- Dead as Disco: tutorial plus one named opponent's story mission, plus a replayable wave arena, custom music and leaderboards; another story stage was kept out [23](https://store.steampowered.com/api/appdetails?appids=3763830&l=english)[24](https://api.steampowered.com/ISteamNews/GetNewsForApp/v2/?appid=3404260&count=50&maxlength=0&feeds=steam_community_announcements). **REPORTED**.
- Die Deep: full game has no exploration; demo has a tutorial and first stage, and beating its boss unlocks a harder challenge mode [25, 2026](https://automaton-media.com/en/news/die-deep-a-no-nonsense-extreme-combat-action-game-drawing-cues-from-hollow-knights-colosseum-of-fools-gets-free-steam-demo/). **REPORTED**.
- Time Worlds: a mission and ability gifts before one boss, with cinematics; its developer questioned the difficulty of that first mission [26, 2025](https://forums.unrealengine.com/t/ue5-time-worlds-escalibur-demo-third-person-action-boss-fight/2682613). **REPORTED**.
- One consultant argues that a demo fails if players cannot see depth beyond the first impression [31, 2026](https://recognizingpatterns.substack.com/p/a-guide-to-steam-demos). **REPORTED**. **SPECULATION**: showing one phase or mechanic fully and hinting at others could address this.

**Ending.** No measured comparison of ending types was found; cliffhanger advice conflicts [31, 2026](https://recognizingpatterns.substack.com/p/a-guide-to-steam-demos). **REPORTED**. Observed options: a wishlist button in the pause menu and at the end [30, 2026](https://store.steampowered.com/news/app/5596320/view/686398238927880221?l=english), also on the defeat screen [29, 2026](https://x.com/NateButcher/status/2137957816249798940), and a replay option [44, 2026](https://x.com/feed_stati6762/status/2053551031577968830). Valve says the demo should show the real experience and not give away so much that players feel they have seen everything [27](https://partner.steamgames.com/doc/store/application/demos). Too much demo content left one developer regretting it [7, 2025](https://www.reddit.com/r/IndieDev/comments/1kzbo2c/postmortem_first_steam_game_from_a_solo_dev/). **VERIFIED** that demos are expected to represent the game while leaving something unseen. **SPECULATION**: an ending can name only features already built, with no release date unless fixed.

**Technical options (all free; documented, not run by me).**
- **Steam:** create a separate demo App ID via "All associated packages, DLC, demos and tools" → "Add Demo". The base game needs a visible Coming Soon page. After release, republish the base store page. Test with demo keys on a non-developer account. Valve recommends disabling demo achievements [27](https://partner.steamgames.com/doc/store/application/demos). **REPORTED**.
- **Wishlist button:** no separate wishlist API was documented there; Valve points to `SteamFriends()->ActivateGameOverlayToStore(AppId, eFlag)` for the full game's store page. Use `k_EOverlayToStoreFlag_None`, not the add-to-cart flags [27](https://partner.steamgames.com/doc/store/application/demos)[28](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayToStore). **REPORTED**.
- **UE 5.9 first launch:** `r.PSOPrecaching` is enabled by default. Hold the loading screen until `FShaderPipelineCache::NumPrecompilesRemaining()` reaches zero. Test cold with `-clearPSODriverCache`, and limit cores with `-corelimit=8` [32](https://dev.epicgames.com/documentation/en-us/unreal-engine/pso-precaching-for-unreal-engine). **REPORTED**.
- **Graphics, UE 5.9:** `UGameUserSettings::RunHardwareBenchmark` sets scalability values without applying them; follow with `ApplyHardwareBenchmarkResults` [33](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/UGameUserSettings/RunHardwareBenchmark). Scalability groups include `sg.PostProcessQuality` [43](https://dev.epicgames.com/documentation/en-us/unreal-engine/scalability-reference-for-unreal-engine). **REPORTED**.
- **UI and input:** UE 5.9 CommonUI Controller Data Assets map keys to icons; register them under Project Settings > Game > Common Input Settings > Platform Input [34](https://dev.epicgames.com/documentation/unreal-engine/common-ui-quickstart-guide-for-unreal-engine?lang=en-US). Valve recommends full default controller access [35](https://partner.steamgames.com/doc/steamdeck/recommendations). A UE 5.7 AI-built game used Enhanced Input, but its cursor sensitivity needed manual playtesting [37](https://limonlurevani.itch.io/hostile-takeover/devlog/1781966/hostile-takeover-the-dev-log). **REPORTED**.
- **Disclosure:** make the demo's Content Survey match the demo, including AI-created player-facing content [27](https://partner.steamgames.com/doc/store/application/demos)[36](https://partner.steamgames.com/doc/gettingstarted/contentsurvey). **REPORTED**.

**Ten-point checklist for the evening before showing it** (SPECULATION: my assembly of the cited sources)
1. Run the packaged build, not only the editor [37, 2026](https://limonlurevani.itch.io/hostile-takeover/devlog/1781966/hostile-takeover-the-dev-log).
2. Cold-start with `-clearPSODriverCache` and watch for hitches or popping [32](https://dev.epicgames.com/documentation/en-us/unreal-engine/pso-precaching-for-unreal-engine).
3. Check default graphics settings on the packaged build [33](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/UGameUserSettings/RunHardwareBenchmark)[43](https://dev.epicgames.com/documentation/en-us/unreal-engine/scalability-reference-for-unreal-engine).
4. Play start to finish using only a controller; check icon changes when switching devices [34](https://dev.epicgames.com/documentation/unreal-engine/common-ui-quickstart-guide-for-unreal-engine?lang=en-US)[35](https://partner.steamgames.com/doc/steamdeck/recommendations).
5. Time from launch to first real sword exchange [1](https://www.reddit.com/r/gamedev/comments/1q90ez7/spent_months_on_a_campaign_style_introtutorial/)[3](https://www.reddit.com/r/gamedesign/comments/1vt3u36/success_45_more_players_came_back_for_a_second/).
6. Add timestamped local logs for menu, each tutorial step, boss start, deaths, win and exit [4](https://howtomarketagame.com/2022/10/26/what-is-a-good-median-play-time-for-a-demo-benchmark/)[6](https://www.reddit.com/r/IndieDev/comments/1y28wc8/my_first_steam_game_10_days_sales_this_is_what_i/).
7. Test both victory and defeat, including retries after death [29](https://x.com/NateButcher/status/2137957816249798940)[42](https://www.reddit.com/r/IndieDev/comments/1r6fi22/players_quit_my_demo_after_7_minutes).
8. Proofread every line of text and check hands, faces and repeated props [14](https://steamcommunity.com/app/2570380/reviews/?l=english&browsefilter=toprated)[16](https://www.dexerto.com/gaming/steam-players-are-rejecting-lazy-and-soulless-generative-ai-games-study-finds-3439196/)[17](https://steamcommunity.com/id/Akelaphobia/recommended/3232970/?l=english).
9. Click every overlay/store link and check that the end screen promises only existing content [27](https://partner.steamgames.com/doc/store/application/demos)[28](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayToStore).
10. Watch one unfamiliar person play without helping [4](https://howtomarketagame.com/2022/10/26/what-is-a-good-median-play-time-for-a-demo-benchmark/)[6](https://www.reddit.com/r/IndieDev/comments/1y28wc8/my_first_steam_game_10_days_sales_this_is_what_i/)[39](https://howtomarketagame.com/2025/08/26/the-demo-effect-from-7000-wishlists-to-42000/).

## 3. Cases

All self-reported (**REPORTED**); none is a controlled experiment unless noted. Costs are unknown unless stated.

1. **Long intro** [1, Jan 2026](https://www.reddit.com/r/gamedev/comments/1q90ez7/spent_months_on_a_campaign_style_introtutorial/). Before: months of work on a 15-minute story-heavy intro. Problem: players at Gamescom and Next Fest quit; intro ran poorly. Change: replaced it with a short optional tutorial. Result: no follow-up numbers.
2. **Snowbound** [2, Aug 2024](https://www.reddit.com/r/gamedev/comments/1eifhve/how_i_turned_around_my_demos_median_playtime/). Before: no tutorial; median 4 minutes. Problem: players ignored text. Change: icon-based goals. Result: median 9 minutes.
3. **Idle Journey** [3, Aug 2026](https://www.reddit.com/r/gamedesign/comments/1vt3u36/success_45_more_players_came_back_for_a_second/). Before: 36.5% tutorial completion. Change: 25-step guided tutorial; cost one developer-month. Result: second-session return rose from 17.9% to 25.9%; day-1 retention showed no clear gain. Browser idle game, so transfer is uncertain.
4. **Tutorial choice** [10, Nov 2025](https://www.reddit.com/r/gamedev/comments/1p3sw61/adding_a_start_screen_question_increased/). Before: about 50% took a separate tutorial. Change: asked first-time players whether to take the guide; added hints for skippers. Result: 75%.
5. **Achievement hunters** [8, Oct 2025](https://www.reddit.com/r/gamedev/comments/1oa3s96/how_my_demos_median_playtime_went_from_31_min_to/). Before: private playtest median 31 minutes; public demo 3–4 minutes. Cause: players collected a launch achievement and quit; developer withdrew from Next Fest. Change: achievement after tutorial. Result: about 5 minutes, only partial recovery.
6. **Just One More Link** [12, Feb 2026](https://www.linkedin.com/posts/siddhant-pandav-502507242_gamedev-indiedev-steamdemo-activity-7429240473409515520-c92z). Before: players stuck and quit within 3 minutes. Change: ghost cursor, simpler text, one day of work. Result: claimed average session rose from about 5 to 45+ minutes. Treat with caution: promotional, no data shown.
7. **Dead as Disco** [23](https://store.steampowered.com/api/appdetails?appids=3763830&l=english)[24, 2025–26](https://api.steampowered.com/ISteamNews/GetNewsForApp/v2/?appid=3404260&count=50&maxlength=0&feeds=steam_community_announcements). Before: missed counters locked the player; attacks lacked clear warnings. Change: interruptible whiffs, flashing red warnings, clearer audio, looser camera. Result: developer later reported over 1.4 million demo players; cannot attribute that to these fixes.
8. **Unstable Nuclear Reactor** [6, Nov 2026](https://www.reddit.com/r/IndieDev/comments/1y28wc8/my_first_steam_game_10_days_sales_this_is_what_i/). Before: developer assumed mechanics were obvious. Change: opt-in telemetry and over a dozen updates. Result: median playtime up 50%. Full game still sold poorly: 46 Steam units.

## 4. What goes wrong when AI does it

- **Default or missing materials:** grey default surfaces, objects popping in. Check the packaged build; code-loaded materials can be omitted [37, 2026](https://limonlurevani.itch.io/hostile-takeover/devlog/1781966/hostile-takeover-the-dev-log)[32](https://dev.epicgames.com/documentation/en-us/unreal-engine/pso-precaching-for-unreal-engine). **VERIFIED**.
- **Wrong placement and animation:** buildings facing backwards, T-poses, hovering after combos, a boss vanishing. Watch continuous footage from several camera angles; repeated environments were also criticised by a player [37, 2026](https://limonlurevani.itch.io/hostile-takeover/devlog/1781966/hostile-takeover-the-dev-log)[17, 2025](https://steamcommunity.com/id/Akelaphobia/recommended/3232970/?l=english). **REPORTED**.
- **Interface clutter and title camera:** overlapping control columns, HUD elements covering each other, menu camera inside geometry. Capture every menu screen [37, 2026](https://limonlurevani.itch.io/hostile-takeover/devlog/1781966/hostile-takeover-the-dev-log). **REPORTED**.
- **Input feel:** a build compiled cleanly but the cursor was far too slow; a still image cannot show this [37, 2026](https://limonlurevani.itch.io/hostile-takeover/devlog/1781966/hostile-takeover-the-dev-log). **REPORTED**.
- **Writing and art tells:** repetitive sentence patterns, inconsistent descriptions, malformed hands, stretched images. Read all tutorial and end-screen text together [15](https://steamcommunity.com/app/4299850/reviews/?l=english&browsefilter=toprated)[16](https://www.dexerto.com/gaming/steam-players-are-rejecting-lazy-and-soulless-generative-ai-games-study-finds-3439196/)[40](https://steamcommunity.com/profiles/76561198037794909/recommended/5195200/?l=english). Accusations also arise for human or purchased assets [40](https://steamcommunity.com/profiles/76561198037794909/recommended/5195200/?l=english)[41](https://store.steampowered.com/news/app/3937960/view/670637001287926352?l=english). **VERIFIED**.
- **Testing the wrong thing:** automated tests ran on the title screen, and a test command disabled collision [37, 2026](https://limonlurevani.itch.io/hostile-takeover/devlog/1781966/hostile-takeover-the-dev-log). **REPORTED**.

## Not found or not confirmed

No published first-60-seconds drop-off data specific to realistic third-person sword demos; no detailed account listing what a single-boss demo's developers cut; no measured effect of wishlist-button placement or ending type; no confirmed Enhanced Input documentation page. Costs were rarely stated. Several Reddit pages omitted authors or exact dates; authors came from Reddit's embed data, and some dates from search indexes.

## 5. Links

Here, verified means I opened the page and it says so; reported means the underlying claim came through another source. No guessed sources are used.

1. u/johnyutah, Reddit: scrapped intro tutorial — 2026-01-10 — [verified (date from search index)] — <https://www.reddit.com/r/gamedev/comments/1q90ez7/spent_months_on_a_campaign_style_introtutorial/>
2. u/GalaxasaurusGames, Reddit: Snowbound demo median playtime — 2024-08-02 — [verified (date from search index)] — <https://www.reddit.com/r/gamedev/comments/1eifhve/how_i_turned_around_my_demos_median_playtime/>
3. u/couts-games, Reddit: Idle Journey tutorial data — 2026-08-20 — [verified (date from search index)] — <https://www.reddit.com/r/gamedesign/comments/1vt3u36/success_45_more_players_came_back_for_a_second/>
4. Chris Zukowski (zukalous), median demo play time benchmark — 2022-10-26 — [verified] — <https://howtomarketagame.com/2022/10/26/what-is-a-good-median-play-time-for-a-demo-benchmark/>
5. Joel, X: 42% quit demo in first 10 minutes — 2026-12-23 — [verified] — <https://x.com/joelindiedev/status/2135790040559071523>
6. u/UnityNinja, Reddit: Unstable Nuclear Reactor lessons — c. Nov 2026 — [verified] — <https://www.reddit.com/r/IndieDev/comments/1y28wc8/my_first_steam_game_10_days_sales_this_is_what_i/>
7. u/dragor220 (Growlery Games), Reddit: Risk & Riches postmortem — 2025-05-30 — [verified (date from search index)] — <https://www.reddit.com/r/IndieDev/comments/1kzbo2c/postmortem_first_steam_game_from_a_solo_dev/>
8. u/ShadowDev156, Reddit: median playtime 31 to 3 minutes — 2025-10-18 — [verified (date from search index)] — <https://www.reddit.com/r/gamedev/comments/1oa3s96/how_my_demos_median_playtime_went_from_31_min_to/>
9. Kyle Fraser, Boss Rush Banter: Half Sword demo — 2025-06-30 — [verified] — <https://bossrush.net/2025/06/boss-rush-banter-half-sword-showcases-the-perfect-indie-demo/>
10. u/brannvesenet, Reddit: start-screen tutorial question — 2025-11-22 — [verified (date from search index)] — <https://www.reddit.com/r/gamedev/comments/1p3sw61/adding_a_start_screen_question_increased/>
11. Whitebeard Interactive, X: tutorial to first run — 2026-09-28 — [verified] — <https://x.com/WB_Interactive/status/2104625284574220747>
12. Siddhant Pandav, LinkedIn: Just One More Link tutorial — 2026-02-16 — [verified (date decoded from post ID; content was not independently checked)] — <https://www.linkedin.com/posts/siddhant-pandav-502507242_gamedev-indiedev-steamdemo-activity-7429240473409515520-c92z>
13. u/Lemiraum, Reddit: six months on a tutorial — c. 2026-12-08 — [verified] — <https://www.reddit.com/r/gamedev/comments/1yfvhrq/i_spent_6_months_on_my_games_tutorial_heres_what/>
14. Steam review by Obey the Fist!, The Attic — 2025-12-19 — [verified] — <https://steamcommunity.com/app/2570380/reviews/?l=english&browsefilter=toprated>
15. Steam reviews by Scariest Chris (19 Mar), bbankrablo (22 Mar) and Obey the Fist! (2 May), Lawnmower Game 2026 — 2026 (Steam omits current year) — [verified] — <https://steamcommunity.com/app/4299850/reviews/?l=english&browsefilter=toprated>
16. Liam Mackay, Dexerto, on Northeastern University AI review study — 2026-12-24 — [reported for the underlying study (opened Dexerto only)] — <https://www.dexerto.com/gaming/steam-players-are-rejecting-lazy-and-soulless-generative-ai-games-study-finds-3439196/>
17. Akela, Steam review: Deadzone Rogue Demo — 2025-03-27 — [verified] — <https://steamcommunity.com/id/Akelaphobia/recommended/3232970/?l=english>
18. Steam review by Jackalicious (21 Feb) and Gray Fox (31 Jan), Half Sword — 2026 (Steam omits current year) — [verified] — <https://steamcommunity.com/app/2397300/reviews/?browsefilter=toprated&p=1&l=english>
19. u/Severe_Sea_4372, Reddit: familiar assets — 2025-12-19 — [verified (date from search index)] — <https://www.reddit.com/r/unrealengine/comments/1pqcd9l/why_seeing_familiar_assets_makes_players_judge/>
20. SKERDA ARMOR, Reddit: single boss fight demo — 2025-10-13 — [verified (date from search index)] — <https://www.reddit.com/r/soulslikes/comments/1o5sqrf/gameplay_from_my_bossfight_demo_i_just_released/>
21. SKERDA ARMOR, X: demo release — 2025-10-07 — [verified] — <https://x.com/skerda_armor/status/1975594664955932798>
22. skerda.armor, Steam news feed: updates 0.0.1 and 0.0.2 — 2026-03-05 and 2026-06-20 — [verified] — <https://api.steampowered.com/ISteamNews/GetNewsForApp/v2/?appid=3814620&count=10&maxlength=0&feeds=steam_community_announcements>
23. Brain Jar Games, Steam API: Dead as Disco Demo — 2025-05-29 — [verified] — <https://store.steampowered.com/api/appdetails?appids=3763830&l=english>
24. Gala, Brain Jar Games, Steam news feed: Dead as Disco patches — Sep 2025 and other dates; feed accessed 2026-12-30 — [verified] — <https://api.steampowered.com/ISteamNews/GetNewsForApp/v2/?appid=3404260&count=50&maxlength=0&feeds=steam_community_announcements>
25. Taijiro Yamanaka, AUTOMATON WEST: Die Deep demo — 2026-05-18 — [verified] — <https://automaton-media.com/en/news/die-deep-a-no-nonsense-extreme-combat-action-game-drawing-cues-from-hollow-knights-colosseum-of-fools-gets-free-steam-demo/>
26. arturo3d, Epic Developer Community Forums: Time Worlds demo — 2025-12-06 — [verified] — <https://forums.unrealengine.com/t/ue5-time-worlds-escalibur-demo-third-person-action-boss-fight/2682613>
27. Valve, Steamworks documentation: Demos — undated — [verified] — <https://partner.steamgames.com/doc/store/application/demos>
28. Valve, Steamworks documentation: ISteamFriends — undated — [verified] — <https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayToStore>
29. Nathan Butcher, X: wishlist button on game over screen — 2026-12-29 — [verified] — <https://x.com/NateButcher/status/2137957816249798940>
30. Dennis, Steam news: Till the Field demo update — 2026-12-02 — [verified] — <https://store.steampowered.com/news/app/5596320/view/686398238927880221?l=english>
31. Abbas Saleem Khan, Recognizing Patterns: guide to Steam demos — 2026-11-30 — [verified] — <https://recognizingpatterns.substack.com/p/a-guide-to-steam-demos>
32. Epic Games, UE 5.9 documentation: PSO Precaching — undated — [verified] — <https://dev.epicgames.com/documentation/en-us/unreal-engine/pso-precaching-for-unreal-engine>
33. Epic Games, UE 5.9 documentation: RunHardwareBenchmark — undated — [verified] — <https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Runtime/Engine/UGameUserSettings/RunHardwareBenchmark>
34. Epic Games, UE 5.9 documentation: Common UI Quickstart — undated — [verified] — <https://dev.epicgames.com/documentation/unreal-engine/common-ui-quickstart-guide-for-unreal-engine?lang=en-US>
35. Valve, Steamworks documentation: Steam Deck and Steam Machine recommendations — undated — [verified] — <https://partner.steamgames.com/doc/steamdeck/recommendations>
36. Valve, Steamworks documentation: Content Survey — undated — [verified] — <https://partner.steamgames.com/doc/gettingstarted/contentsurvey>
37. LimonluRevani, itch.io: Hostile Takeover AI-assisted UE 5.7 devlog — c. 2026-11-15 — [verified] — <https://limonlurevani.itch.io/hostile-takeover/devlog/1781966/hostile-takeover-the-dev-log>
38. u/RootwardGames, Reddit: SwitchTrack demo drop-off — 2026-01 (c.) — [verified] — <https://www.reddit.com/r/IndieDev/comments/1qgab4p/demo_has_a_very_high_drop_off_rate_a_month_on/>
39. Chris Zukowski (zukalous), Parcel Simulator demo case — 2025-08-26 — [verified] — <https://howtomarketagame.com/2025/08/26/the-demo-effect-from-7000-wishlists-to-42000/>
40. WhiteNinjer, Steam review, and Blizz developer response: Engagement — 2026-11-24 — [verified] — <https://steamcommunity.com/profiles/76561198037794909/recommended/5195200/?l=english>
41. QuackSquad, Steam news: From "Slop" 2 "Dope" — 2026-12-18 — [verified] — <https://store.steampowered.com/news/app/3937960/view/670637001287926352?l=english>
42. u/MorePainGames, Reddit: players quit demo after 7 minutes — 2026-02-16 — [verified (date from search index)] — <https://www.reddit.com/r/IndieDev/comments/1r6fi22/players_quit_my_demo_after_7_minutes>
43. Epic Games, UE 5.9 documentation: Scalability Reference — undated — [verified] — <https://dev.epicgames.com/documentation/en-us/unreal-engine/scalability-reference-for-unreal-engine>
44. Static Feed, X: replayable single-boss demo — 2026-05-10 — [verified] — <https://x.com/feed_stati6762/status/2053551031577968830>

**Could not open (not used as evidence):**
- https://www.reddit.com/r/gamedev/comments/1iv2z8a/help_demo_out_but_large_portion_of_players_quit/ — fetch refused (403 via curl).
- https://www.reddit.com/r/IndieDev/comments/1qrg5yi/the_demo_of_my_game_steinstern_spacewar_has/ — fetch failed.
- https://www.reddit.com/r/gamedev/comments/1y606me/ — fetch failed.
- https://www.reddit.com/r/gamedev/comments/1lemiws/my_friend_and_i_released_our_first_steam_demo/ — timed out.
- https://www.reddit.com/r/soulslikes/comments/1q2ub4f/just_launched_the_demo_for_my_soulslike_boss_rush/ — timed out.
- https://store.steampowered.com/app/3821090/SKERDA_ARMOR_Boss_Fight_Playtest/ and https://steamcommunity.com/app/3821090 — returned a generic Steam page.
- https://partner.steamgames.com/doc/marketing/upcoming_events/steam_next_fest — returned the Steamworks home page.
- Reddit posts on a poor tutorial and an asset-flip map had been removed by Reddit's filters.

## RESEARCH BRIEF

**Question:** What makes strangers believe in a small team's demo within five minutes?

**Key findings:**
- VERIFIED: Players leave when demos delay the core gameplay, but removing tutorials entirely also causes early exits. [1](https://www.reddit.com/r/gamedev/comments/1q90ez7/spent_months_on_a_campaign_style_introtutorial/) (Jan 2026); [2](https://www.reddit.com/r/gamedev/comments/1eifhve/how_i_turned_around_my_demos_median_playtime/) (Aug 2024).
- REPORTED: In a browser game, 42% of tutorial losses occurred within 47 seconds. [Idle Journey](https://www.reddit.com/r/gamedesign/comments/1vt3u36/success_45_more_players_came_back_for_a_second/) (Aug 2026).
- VERIFIED: "Asset flip" and "AI" complaints cite perceived low effort, repetition, inconsistent assets and unproofread text. [Steam review](https://steamcommunity.com/app/2570380/reviews/?l=english&browsefilter=toprated) (Dec 2025); [Dexerto](https://www.dexerto.com/gaming/steam-players-are-rejecting-lazy-and-soulless-generative-ai-games-study-finds-3439196/) (Dec 2026).
- REPORTED: Dead as Disco paired a tutorial and one named opponent with a replayable arena. [Steam](https://store.steampowered.com/api/appdetails?appids=3763830&l=english) (May 2025).
- REPORTED: Wishlist links can use Steam Overlay, and can also appear after defeat. [Steamworks](https://partner.steamgames.com/doc/store/application/demos) (undated); [Nathan Butcher](https://x.com/NateButcher/status/2137957816249798940) (Dec 2026).

**Open questions:** Ideal tutorial length for sword combat; what single-boss developers cut; which endings produce more wishlists.

**Confidence:** Medium on early-access friction and visual warning signs; low on exact timings, single-boss demos and endings.
