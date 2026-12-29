# Brief 19: menus and fight displays that feel premium and handmade

Written: 29 December 2026, 00:25. **V** VERIFIED, **R** REPORTED, **S** SPECULATION; n/s = not stated.

## 1. Three things that should change what we do

1. **V — Keep frequent menu interactions short and immediate:** Linear removed hover fade-in after testing, Carmack warned about long transitions, and a player complained about animation on every menu [2](https://x.com/artman/status/1956051331451642253)[3](https://x.com/ID_AA_Carmack/status/1371519522427969538)[10](https://www.reddit.com/r/SilverPalaceOfficial/comments/1yksvvr/the_ui_animations_are_making_me_want_to_quit/).
2. **V — Make shared components before individual screens:** people identified AI-like UI by repeated layouts and mismatched icons [4](https://x.com/hakimieiqbal/status/2132041088202371368)[5](https://www.reddit.com/r/aigamedev/comments/1x0rbsu/i_tried_to_fix_the_ai_slop_look_of_my_game_before/); developers improved consistency by starting from one concept or generating icons in sets [6](https://x.com/asynkimo/status/2088991621618471112)[5](https://www.reddit.com/r/aigamedev/comments/1x0rbsu/i_tried_to_fix_the_ai_slop_look_of_my_game_before/).
3. **V — Keep combat values readable when styling them as world objects:** players missed an exact health reading shown only through damaged clothing [7](https://steamcommunity.com/app/2499520/discussions/0/4406291330028981687/), and one themed health display needed five versions [8](https://gamedev.net/news/7112-players-didnt-understand-our-health-bar-it-took-5-tries/).

Rich decoration is not the only factor: one X user said hover sound is "half of why console menus feel expensive" [9](https://x.com/abyssroku/status/2128559727424806919), while another wanted to quit over animation on every menu [10](https://www.reddit.com/r/SilverPalaceOfficial/comments/1yksvvr/the_ui_animations_are_making_me_want_to_quit/) (**R**).

## 2. Cases, newest first

1. **R — Greg Herboek, 22 Dec 2026** [11](https://x.com/GregHerboek/status/2135179962617381119). Browser game. Tried a DOM/CSS HUD; HUDs break when everything moves. Put the loot count on a dark backing and the squad tray over plain dirt. Evidence: uncut battle capture; no test data.
2. **R — Veilmoth Games, 17 Dec 2026.** Showed its level screen before and after: red title banner became a fading engraved gold title, tile tray a beaded hairline plaque [12](https://x.com/veilmothgames/status/2133519132041818210); problem and result n/s.
3. **R — Sea Glass Games, 17 Dec 2026.** Reworked Dice With Death's start: slow loading on low-spec PCs and controller problems choosing characters; improved controller navigation [13](https://store.steampowered.com/news/app/3435260/view/662755701940027843). No measurements.
4. **R — Payne Robinson, 13 Nov 2026** [8](https://gamedev.net/news/7112-players-didnt-understand-our-health-bar-it-took-5-tries/). Medium Rare health display was misunderstood. Five versions: character face, simple bar, anatomical heart, heart icon, heartbeat monitor. Success reported only in a secondary summary.
5. **R — Nikodem Lokatelj, 5 Nov 2026** [14](https://x.com/BarrierXI/status/2118440343997948049). Added small health and stamina bars under the character, fading when values stop changing. Problem, fix and player reaction n/s.
6. **R — oTTe Engineering, 31 Oct 2026** [15](https://x.com/oTTeuMsTudio/status/2116430339778203843). Unreal action menu: after adding animations, arrow keys died because the hidden widget kept input. Fixed by setting it to Collapsed and calling Set Input Mode Game Only on closing. Says character switching then worked every time; beginner tutorial project.
7. **R — u/SushiMasterPro, 8 Oct 2026** [5](https://www.reddit.com/r/aigamedev/comments/1x0rbsu/i_tried_to_fix_the_ai_slop_look_of_my_game_before/). Browser RPG called AI slop: yellow/orange throughout, website-like UI, Cinzel font, nested rectangles, mismatched icons. Before-and-after: changed to blue/slate, changed fonts, removed boxes, replaced emojis, generated 9–20 icons per sheet under one style guide. Kept editing existing icons. About 5 of 39 gloves still had wrong finger counts; author says combat UI still needs work.
8. **R — Whitebeard Interactive, 28 Sep 2026** [16](https://x.com/WB_Interactive/status/2104625284574220747). Demo logs showed many players stopped at the main menu after the tutorial. Tutorial now ends with CONTINUE into the first real run. No after-data.
9. **R — Sebastian Aaltonen, 15 Sep 2026** [1](https://x.com/SebAaltonen/status/2099758458509635688). Custom engine; menu loading unwanted. Pre-allocates menus at start-up and keeps them alive (50 MB). Evidence: his speed-test video.
10. **R — Retro Arcade, 21 Aug 2026** [17](https://x.com/RetroArcadeSol/status/2090832597500723629). Updating score changed its width and moved mobile controls. Removed duplicate HUD counters, moved instructions to the main menu and gave the score fixed space. No player data.
11. **R — Kimo, 16 Aug 2026** [6](https://x.com/asynkimo/status/2088991621618471112). Generates one whole-screen concept, then extracts buttons with states, panels, bars and icons from it; later screens start from that concept. Claims everything matches; personal workflow.
12. **R — Pajke, 9 Aug 2026** [18](https://x.com/nerfpajke/status/2086501632234156529). Built a manual HUD-editing tool, generated mockups from a screenshot, had AI split and roughly place pieces, then polished placement by hand. Result n/s.
13. **R — Tuomas Artman, 14 Aug 2025 (older)** [2](https://x.com/artman/status/1956051331451642253). Linear, a project app, not a game: hover 50 ms in/250 ms out felt off. Changed to 0 ms in/150 ms out and removed fade-outs from menu-like elements to avoid overlapping fades. Team judgement only.

Versions: none of the cases above state an engine or product version, except oTTe's general UE5 tag. Text of every cited X post was opened through the X connector; videos and images were not examined.

## Findings by remaining topic

- **Materials and light — R:** Spirit Sunder (Unity, Dec 2025) replaced placeholder UI using one font with drop shadows, lighting, outlines and SDF materials, some text made to look 3D [19](https://goncalo-oliveira.itch.io/spiritsunder/devlog/1140605/devlog-2-ui-graphics-chests-status-effects). I found few first-hand accounts isolating lighting or spacing.
- **AI and bought packs — V:** generic, repeated layouts, fonts, icons and palettes [4](https://x.com/hakimieiqbal/status/2132041088202371368)[5](https://www.reddit.com/r/aigamedev/comments/1x0rbsu/i_tried_to_fix_the_ai_slop_look_of_my_game_before/)[20](https://steamcommunity.com/app/5092570/discussions/0/562546073917421237/). **R:** nonsensical icon details and odd symmetry [20](https://steamcommunity.com/app/5092570/discussions/0/562546073917421237/); no motion [21](https://x.com/froessell/status/2132737475441471767); copying another game's menu font and layout and only changing the background [22](https://x.com/msq_dev/status/2130152597667336515); Eiqbal's remedy is collecting game references and setting a visual language before prompting AI [4](https://x.com/hakimieiqbal/status/2132041088202371368). No ranking by frequency is possible. Players can also accuse a developer who denies using AI [20](https://steamcommunity.com/app/5092570/discussions/0/562546073917421237/).
- **Motion — R:** NN/g (2020, general software): simple feedback about 100 ms, modals 200–300 ms, exits shorter than entries, annoying around 500 ms [23](https://www.nngroup.com/articles/animation-duration/). Emil Kowalski: small elements under about 200 ms; compared 150 and 300 ms for full screens [24](https://x.com/emilkowalski/status/2043666802404696483). Frederik: in 150 ms ease-out, out 100 ms [21](https://x.com/froessell/status/2132737475441471767). I found no recent developer account giving timings specifically for a controller moving a highlight between rows. Annoyance comes from repetition and waiting [23](https://www.nngroup.com/articles/animation-duration/)[10](https://www.reddit.com/r/SilverPalaceOfficial/comments/1yksvvr/the_ui_animations_are_making_me_want_to_quit/).
- **Flow — R:** one player counted four screens to dismiss before loading a game, citing another game that resumes with zero input [25](https://arstechnica.com/civis/threads/game-start-screen-annoyance-anyone.1511793/); others complained about pop-ups and nested menus [26](https://steamcommunity.com/app/3065800/discussions/0/561406856400095727/) and an unclear exit from buying [27](https://x.com/Edygrin/status/2127499945280442778). Auto-playing was not always better: one developer stopped an intro auto-playing so players would not miss text [28](https://x.com/janbehchanbeh/status/2107680526924734896). No benchmark count of presses across good games found.
- **HUD — R:** Be My Horde removed its health bar; a player had to guess from torn clothes, and health voice lines tested as annoying [7](https://steamcommunity.com/app/2499520/discussions/0/4406291330028981687/). Deadlock player wanted old segmented bars back [29](https://www.reddit.com/r/DeadlockTheGame/comments/1wu7xeu/anyone_found_a_way_to_restore_the_old_blocks/). Treyarch planned optional enemy health bars after players felt uncertain [30](https://www.dexerto.com/call-of-duty/black-ops-7-devs-plan-to-bring-back-enemy-health-bars-after-player-demand-3247781/). Retro Arcade removed duplicate counters [17](https://x.com/RetroArcadeSol/status/2090832597500723629).

## 3. Steps and settings

- **R — Plain text over texture, UE 5.9:** UMG text can use Color and Opacity, a Font Material in the **User Interface** domain, and an outline with its own colour or material; at scale 1, one Slate unit is one pixel [31](https://dev.epicgames.com/documentation/unreal-engine/font-materials-and-outlines-in-unreal-engine?lang=en-US). **Separate Fill Alpha** separates outline and fill transparency [31](https://dev.epicgames.com/documentation/unreal-engine/font-materials-and-outlines-in-unreal-engine?lang=en-US). Xbox: standard text at least 4.5:1, large text 3:1; offers a solid or adjustable background option [32](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/102). **R — HDR:** one consultant says Unreal UI transparency darkens less in HDR [33](https://x.com/FilippoTarpini/status/2082925842879934917); his claim that this affects all Unreal games is unconfirmed.
- **R — SDF, UE 5.5+:** Project Settings > Engine > User Interface > UMG Fonts > **Enable Distance Field Font Rasterization**; enable per font face. Use **Msdf** for sharp corners; **Font Signed Distance** material node and **Material Is Stencil** allow glows. Outlines are more efficient with SDF, but small and thin text can lose quality [34](https://dev.epicgames.com/documentation/unreal-engine/using-signed-distance-field-text-rendering-in-unreal-engine?lang=en-US).
- **R — Whole-panel effects:** Retainer Box, **User Interface** material, matching **Texture Parameter** [35](https://unreal-garden.com/tutorials/ui-retainerbox/) (2017; exact current setup unchecked). **V:** retainers cost memory and blur moving text (**S:** keep small text outside retainers) [36](https://dev.epicgames.com/documentation/unreal-engine/invalidation-in-slate-and-umg-for-unreal-engine?lang=en-US)[37](https://www.youtube.com/watch?v=VxX1aah6TZM).
- **R — Cost:** Epic says try Invalidation Boxes first; **Slate.EnableGlobalInvalidation**; mark frequently changing widgets **Is Volatile** [36](https://dev.epicgames.com/documentation/unreal-engine/invalidation-in-slate-and-umg-for-unreal-engine?lang=en-US). **R:** material-only animation has no CPU cost; sequencer animation is high CPU cost; layout-changing animation is highest [38](https://dev.epicgames.com/documentation/unreal-engine/optimization-guidelines-for-umg-in-unreal-engine?lang=en-US). First use of each font character and size loads glyphs; SDF shares one entry across sizes [37](https://www.youtube.com/watch?v=VxX1aah6TZM). No measured millisecond or memory figure for textured text in UE 5.9 was found.
- **R — Consistency, UE 5.9:** **CommonTextStyle** holds shared text settings, including shadows; **CommonButtonStyle** holds padding and clicked and hovered sounds [39](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/CommonUI/UCommonTextStyle?lang=en-US)[40](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/CommonUI/UCommonButtonStyle?lang=en-US); **CommonGameViewportClient** routes input, and a **CommonUIInputData** asset sets universal Click and Back [41](https://dev.epicgames.com/documentation/unreal-engine/common-ui-quickstart-guide-for-unreal-engine?lang=en-US); activatable widgets deactivate on back and hand input to the layer below [42](https://dev.epicgames.com/documentation/unreal-engine/overview-of-advanced-multiplatform-user-interfaces-with-common-ui-for-unreal-engine?lang=en-US). Epic notes Common UI needs a reason, such as layered or cross-platform UI, and does not work with widgets on Widget Components [43](https://dev.epicgames.com/documentation/unreal-engine/design-guidelines-for-using-commonui-in-unreal-engine?lang=en-US).
- **R — Naming and checks:** Epic's pattern is prefix_name_descriptor, with **WBP_**, **M_**, **MI_**, **T_** (UE 5.6) [44](https://docs.unrealengine.com/latest/en-US/recommended-asset-naming-conventions-in-unreal-engine-projects/). Data Validation, UE 5.9: folder **Validate Assets in Folder**, **Tools > Validate Data...**, or a custom **UEditorValidatorBase** [45](https://dev.epicgames.com/documentation/unreal-engine/data-validation-in-unreal-engine?lang=en-US).

## 4. Recurring mistakes

| Mistake and how to spot it | Instead |
|---|---|
| **V** — Mixed icon styles, lighting or fonts across screens [5](https://www.reddit.com/r/aigamedev/comments/1x0rbsu/i_tried_to_fix_the_ai_slop_look_of_my_game_before/)[20](https://steamcommunity.com/app/5092570/discussions/0/562546073917421237/)[4](https://x.com/hakimieiqbal/status/2132041088202371368) | One reference screen and shared styles [6](https://x.com/asynkimo/status/2088991621618471112)[39](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/CommonUI/UCommonTextStyle?lang=en-US) |
| **V** — Animation delays repeated use; time it in a recording [10](https://www.reddit.com/r/SilverPalaceOfficial/comments/1yksvvr/the_ui_animations_are_making_me_want_to_quit/)[23](https://www.nngroup.com/articles/animation-duration/) | Short, non-blocking, shorter exits [2](https://x.com/artman/status/1956051331451642253)[23](https://www.nngroup.com/articles/animation-duration/) |
| **R** — Text loses contrast on bright scenes or HDR [11](https://x.com/GregHerboek/status/2135179962617381119)[33](https://x.com/FilippoTarpini/status/2082925842879934917) | Backing or outline; measure against 4.5:1 [32](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/102) |
| **V** — Blurry text inside a moving retainer [37](https://www.youtube.com/watch?v=VxX1aah6TZM)[36](https://dev.epicgames.com/documentation/unreal-engine/invalidation-in-slate-and-umg-for-unreal-engine?lang=en-US) | Invalidation Box for caching; keep text crisp [36](https://dev.epicgames.com/documentation/unreal-engine/invalidation-in-slate-and-umg-for-unreal-engine?lang=en-US) |
| **R** — Broken flow: control lost after closing, or a return to the main menu [15](https://x.com/oTTeuMsTudio/status/2116430339778203843)[16](https://x.com/WB_Interactive/status/2104625284574220747) | Return input on close; continue directly [15](https://x.com/oTTeuMsTudio/status/2116430339778203843)[16](https://x.com/WB_Interactive/status/2104625284574220747) |

The alternatives in this table are partly **S**, as combinations of the cited sources.

## 5. Ten-minute test

**S — proposed test; thresholds are my suggestions, not published standards.** Give a controller to someone who has not seen the build and record video.
1. 4 min: title to first fight, die, retry, open shop and leave.
2. 3 min: pause a fight in the brightest and darkest scenes; repeat with SDR and HDR if available.
3. 3 min: contact sheet of six screens side by side; open one menu ten times quickly.

**Pass:** each flow completed without help; start takes no more than 3 presses, retry and leaving the shop 1 press each (excluding loading); every input responds within the next few frames and none is lost; the tester reads every HUD value and names the selected row; standard text measures at least 4.5:1; six screens use the same fonts, frames and icon style; the tenth opening causes no complaint.

## 6. Free tools

- **R — Kenney Interface Sounds:** CC0 [46](https://kenney.nl/assets/interface-sounds); commercial use allowed [47](https://creativecommons.org/publicdomain/zero/1.0/). Widely available assets may themselves look familiar (**S**).
- **R — Krita:** GPL v3; allows commercial work [48](https://krita.org/en/about/license/).
- **R — Built-in UMG, Common UI and Data Validation:** no separate purchase is mentioned in the cited Epic docs; they are part of Unreal, whose own terms I did not recheck [42](https://dev.epicgames.com/documentation/unreal-engine/overview-of-advanced-multiplatform-user-interfaces-with-common-ui-for-unreal-engine?lang=en-US)[45](https://dev.epicgames.com/documentation/unreal-engine/data-validation-in-unreal-engine?lang=en-US).

## 7. Not found or confirmed

Recent X searches were heavily rate-limited and noisy, so X cases are thinner than requested. Missing: a benchmark for presses in good games; controller highlight timings; UE 5.9 performance numbers for textured text; a documented small-team process covering thirty screens; and measured player results for most cases. Kismet's AI-generated UE 5.9 battle HUD [49](https://x.com/KismetLiber/status/2136495470507905181) is a showcase without performance or usability data; similar polished demos are hype unless backed by measurements.

## Links

"verified" means I opened the source and it says so; it does not independently confirm the author's claim.

1. [Sebastian Aaltonen on X](https://x.com/SebAaltonen/status/2099758458509635688) — 15 Sept 2026 — verified
2. [Tuomas Artman on X](https://x.com/artman/status/1956051331451642253) — 14 Aug 2025 — verified
3. [John Carmack on X](https://x.com/ID_AA_Carmack/status/1371519522427969538) — 15 Mar 2021 — verified
4. [Hakimi Eiqbal on X](https://x.com/hakimieiqbal/status/2132041088202371368) — 13 Dec 2026 — verified
5. [u/SushiMasterPro, Reddit](https://www.reddit.com/r/aigamedev/comments/1x0rbsu/i_tried_to_fix_the_ai_slop_look_of_my_game_before/) — 8 Oct 2026 (search index; page says 3 months ago) — verified
6. [Kimo on X](https://x.com/asynkimo/status/2088991621618471112) — 16 Aug 2026 — verified
7. [PanDibbler and livejamie, Steam](https://steamcommunity.com/app/2499520/discussions/0/4406291330028981687/) — 30 Jun–2 Jul 2024 — verified
8. [GameDev.net on Payne Robinson](https://gamedev.net/news/7112-players-didnt-understand-our-health-bar-it-took-5-tries/) — 13 Nov 2026 — verified
9. [Rashid Aliev on X](https://x.com/abyssroku/status/2128559727424806919) — 3 Dec 2026 — verified
10. [Reddit player, Silver Palace](https://www.reddit.com/r/SilverPalaceOfficial/comments/1yksvvr/the_ui_animations_are_making_me_want_to_quit/) — 15 Dec 2026 (search index) — verified
11. [Greg Herboek on X](https://x.com/GregHerboek/status/2135179962617381119) — 22 Dec 2026 — verified
12. [Veilmoth Games on X](https://x.com/veilmothgames/status/2133519132041818210) — 17 Dec 2026 — verified
13. [Joel and Connagh, Sea Glass Games](https://store.steampowered.com/news/app/3435260/view/662755701940027843) — 17 Dec 2026 — verified
14. [Nikodem Lokatelj on X](https://x.com/BarrierXI/status/2118440343997948049) — 5 Nov 2026 — verified
15. [oTTe Engineering on X](https://x.com/oTTeuMsTudio/status/2116430339778203843) — 31 Oct 2026 — verified
16. [Whitebeard Interactive on X](https://x.com/WB_Interactive/status/2104625284574220747) — 28 Sept 2026 — verified
17. [Retro Arcade👾 on X](https://x.com/RetroArcadeSol/status/2090832597500723629) — 21 Aug 2026 — verified
18. [Pajke on X](https://x.com/nerfpajke/status/2086501632234156529) — 9 Aug 2026 — verified
19. [Goncalo Oliveira, itch.io](https://goncalo-oliveira.itch.io/spiritsunder/devlog/1140605/devlog-2-ui-graphics-chests-status-effects) — 4 Dec 2025 — verified
20. [R5XM and others, Steam](https://steamcommunity.com/app/5092570/discussions/0/562546073917421237/) — 30–31 Oct 2026 — verified
21. [✌︎ frederik ✌︎ on X](https://x.com/froessell/status/2132737475441471767) — 15 Dec 2026 — verified
22. [msq.sol on X](https://x.com/msq_dev/status/2130152597667336515) — 8 Dec 2026 — verified
23. [Page Laubheimer, Nielsen Norman Group](https://www.nngroup.com/articles/animation-duration/) — 9 Feb 2020 — verified
24. [Emil Kowalski on X](https://x.com/emilkowalski/status/2043666802404696483) — 13 Apr 2026 — verified
25. [orionquest, Ars Technica forum](https://arstechnica.com/civis/threads/game-start-screen-annoyance-anyone.1511793/) — 24 Feb 2026 — verified
26. [vanity, Steam](https://steamcommunity.com/app/3065800/discussions/0/561406856400095727/) — 4 Jun (year not shown) — verified
27. [Eddy on X](https://x.com/Edygrin/status/2127499945280442778) — 30 Nov 2026 — verified
28. [Jennifer - Everything MUST Fit! | Love, Ghostie on X](https://x.com/janbehchanbeh/status/2107680526924734896) — 7 Oct 2026 — verified
29. [Reddit player, Deadlock](https://www.reddit.com/r/DeadlockTheGame/comments/1wu7xeu/anyone_found_a_way_to_restore_the_old_blocks/) — 30 Sep 2026 (search index) — verified
30. [Cande Maldonado, Dexerto](https://www.dexerto.com/call-of-duty/black-ops-7-devs-plan-to-bring-back-enemy-health-bars-after-player-demand-3247781/) — 9 Sep 2025 — verified
31. [Epic, font materials and outlines](https://dev.epicgames.com/documentation/unreal-engine/font-materials-and-outlines-in-unreal-engine?lang=en-US) — UE 5.9 docs, undated, accessed 29 Dec 2026 — verified
32. [Microsoft, XBOX Accessibility Guideline 102 (archived copy)](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/102) — undated, accessed 29 Dec 2026 — verified
33. [Filippo Tarpini on X](https://x.com/FilippoTarpini/status/2082925842879934917) — 30 Jul 2026 — verified
34. [Epic, signed distance field text](https://dev.epicgames.com/documentation/unreal-engine/using-signed-distance-field-text-rendering-in-unreal-engine?lang=en-US) — UE 5.9 docs, undated, accessed 29 Dec 2026 — verified
35. [Unreal Garden, RetainerBox](https://unreal-garden.com/tutorials/ui-retainerbox/) — 7 Jun 2017 (search index) — verified
36. [Epic, UI invalidation](https://dev.epicgames.com/documentation/unreal-engine/invalidation-in-slate-and-umg-for-unreal-engine?lang=en-US) — UE 5.9 docs, undated, accessed 29 Dec 2026 — verified
37. [Cody Albert, Unreal Fest Chicago 2026](https://www.youtube.com/watch?v=VxX1aah6TZM) — 17 Aug 2026 — verified
38. [Epic, UMG optimisation guidelines](https://dev.epicgames.com/documentation/unreal-engine/optimization-guidelines-for-umg-in-unreal-engine?lang=en-US) — UE 5.9 docs, undated, accessed 29 Dec 2026 — verified
39. [Epic, UCommonTextStyle](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/CommonUI/UCommonTextStyle?lang=en-US) — UE 5.9 docs, undated, accessed 29 Dec 2026 — verified
40. [Epic, UCommonButtonStyle](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/CommonUI/UCommonButtonStyle?lang=en-US) — UE 5.9 docs, undated, accessed 29 Dec 2026 — verified
41. [Epic, Common UI quickstart](https://dev.epicgames.com/documentation/unreal-engine/common-ui-quickstart-guide-for-unreal-engine?lang=en-US) — UE 5.9 docs, undated, accessed 29 Dec 2026 — verified
42. [Epic, Common UI overview](https://dev.epicgames.com/documentation/unreal-engine/overview-of-advanced-multiplatform-user-interfaces-with-common-ui-for-unreal-engine?lang=en-US) — UE 5.9 docs, undated, accessed 29 Dec 2026 — verified
43. [Epic, CommonUI design guidelines](https://dev.epicgames.com/documentation/unreal-engine/design-guidelines-for-using-commonui-in-unreal-engine?lang=en-US) — UE 5.9 docs, undated, accessed 29 Dec 2026 — verified
44. [Epic, asset naming conventions](https://docs.unrealengine.com/latest/en-US/recommended-asset-naming-conventions-in-unreal-engine-projects/) — UE 5.6 docs, undated, accessed 29 Dec 2026 — verified
45. [Epic, data validation](https://dev.epicgames.com/documentation/unreal-engine/data-validation-in-unreal-engine?lang=en-US) — UE 5.9 docs, undated, accessed 29 Dec 2026 — verified
46. [Kenney, Interface Sounds](https://kenney.nl/assets/interface-sounds) — 11 Feb 2020 — verified
47. [Creative Commons, CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) — undated, accessed 29 Dec 2026 — verified
48. [Krita licence](https://krita.org/en/about/license/) — undated, accessed 29 Dec 2026 — verified
49. [Kismet on X](https://x.com/KismetLiber/status/2136495470507905181) — 25 Dec 2026 — verified

## RESEARCH BRIEF

**Question:** How do developers make menus and combat HUDs feel premium and handmade, and how can a small team build and keep them consistent in Unreal Engine 5.9?

**Key findings:**
- **VERIFIED:** Short, non-blocking motion is repeatedly favoured over waiting for animation. [Sebastian Aaltonen on X, 15 Sept 2026](https://x.com/SebAaltonen/status/2099758458509635688) [Tuomas Artman on X, 14 Aug 2025](https://x.com/artman/status/1956051331451642253) [Page Laubheimer, Nielsen Norman Group, 9 Feb 2020](https://www.nngroup.com/articles/animation-duration/)
- **VERIFIED:** Inconsistent icons, generic layouts and website-like navigation are named signs of AI-made UI; working from shared sets addresses this. [Hakimi Eiqbal on X, 13 Dec 2026](https://x.com/hakimieiqbal/status/2132041088202371368) [u/SushiMasterPro, Reddit, 8 Oct 2026 (search index; page says 3 months ago)](https://www.reddit.com/r/aigamedev/comments/1x0rbsu/i_tried_to_fix_the_ai_slop_look_of_my_game_before/) [Kimo on X, 16 Aug 2026](https://x.com/asynkimo/status/2088991621618471112)
- **VERIFIED:** Removing or restyling health information can cost players clarity. [PanDibbler and livejamie, Steam, 30 Jun–2 Jul 2024](https://steamcommunity.com/app/2499520/discussions/0/4406291330028981687/) [Reddit player, Deadlock, 30 Sep 2026 (search index)](https://www.reddit.com/r/DeadlockTheGame/comments/1wu7xeu/anyone_found_a_way_to_restore_the_old_blocks/) [GameDev.net on Payne Robinson, 13 Nov 2026](https://gamedev.net/news/7112-players-didnt-understand-our-health-bar-it-took-5-tries/)
- **REPORTED:** UE 5.9 supports font materials, outlines and SDF text; retainers cache UI but cost memory and can blur moving text. [Epic, font materials and outlines, UE 5.9 docs, undated, accessed 29 Dec 2026](https://dev.epicgames.com/documentation/unreal-engine/font-materials-and-outlines-in-unreal-engine?lang=en-US) [Epic, signed distance field text, UE 5.9 docs, undated, accessed 29 Dec 2026](https://dev.epicgames.com/documentation/unreal-engine/using-signed-distance-field-text-rendering-in-unreal-engine?lang=en-US) [Epic, UI invalidation, UE 5.9 docs, undated, accessed 29 Dec 2026](https://dev.epicgames.com/documentation/unreal-engine/invalidation-in-slate-and-umg-for-unreal-engine?lang=en-US) [Cody Albert, Unreal Fest Chicago 2026, 17 Aug 2026](https://www.youtube.com/watch?v=VxX1aah6TZM)
- **REPORTED:** Common UI styles and Data Validation support consistency across screens. [Epic, UCommonTextStyle, UE 5.9 docs, undated, accessed 29 Dec 2026](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/CommonUI/UCommonTextStyle?lang=en-US) [Epic, UCommonButtonStyle, UE 5.9 docs, undated, accessed 29 Dec 2026](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/CommonUI/UCommonButtonStyle?lang=en-US) [Epic, data validation, UE 5.9 docs, undated, accessed 29 Dec 2026](https://dev.epicgames.com/documentation/unreal-engine/data-validation-in-unreal-engine?lang=en-US)

**Open questions:** Which timings work for controller highlights between rows? What does textured text cost in UE 5.9? How many presses do comparable games need? How do players react after combat HUD elements are hidden?

**Confidence:** Medium for Unreal features and general motion guidance; low to medium for individual developer cases, most of which lack measured results.
