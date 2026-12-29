# Brief 18: sword effects that make a fight feel great, and show the rhythm of a string

**Prepared:** 29 December 2026 (Europe/London) · **Scope searched:** X full-archive search (29 June – 29 December 2026, ~100 queries), web pages, forums, Epic docs.
**Labels:** VERIFIED = several solid sources · REPORTED = one source or a credible post · SPECULATION = my inference.

**What I couldn't find:** no case in UE 5.9, no realistic sword-and-shield case with before/after numbers, and no measured ms cost for a sword trail. Most "sword trail" posts on X are stylised or magic packs, or adverts. Only two cases have numbers. I saw videos only as frame grabs (first ~2 s, 4 frames/s) and heard no audio.

## 1. Three things that should change what we do

1. **Test trails while moving, not standing.** Trails smear and cost more when the character runs. On animated sockets they wobble, and inside a Blueprint they can stop following. Four independent builders hit this ([Novak](https://dev.to/sam_novak_574b07811e18495/a-threejs-sword-slash-trail-on-a-running-character-mount-it-on-the-scene-or-on-the-hero-1305), Oct 2026; [envirai](https://realtimevfx.com/t/weapon-trail-project/32224), 29 Nov 2026; [DMeville](https://x.com/DMeville/status/2087741025586647225), 13 Aug 2026; [UE forum, Interpolated Spawning](https://forums.unrealengine.com/t/niagara-particle-spawn-is-jittery-when-owner-moves-fast/1798103/14), date not shown). **VERIFIED**
2. **Players remove trails and flashes when they hide threats.** A Phantom Blade Zero mod (29 Oct 2026) toggles swing trails, hit FX, radial blur and the red attack-indicator flash ([Nexus](https://www.nexusmods.com/phantombladezero/mods/8)). A 27 Dec 2026 review says screen shake and dimming make indicators "even harder to parse" ([Region Free](https://regionfree.net/phantom-blade-zero-review-wuxia-dark-souls/)). VFX educators repeat the rule "pure white only for the impact flash, cut trails early" ([VFX Apprentice](https://x.com/VFXApprentice/status/2136854559599534251), 26 Dec 2026). **VERIFIED**
3. **Pushback on "rhythm without anything on screen":** the realistic game players most discuss for combos (Kingdom Come: Deliverance II) uses an on-screen **light bar** to show when and where the next blow counts. A perfect block removes it, which ends the string ([Steam guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3442173547), Mar 2025). I found no realistic game that players praise for a purely in-world combo cue. **REPORTED** (one detailed guide; Reddit threads couldn't be opened)

## 2. The cases

16 cases found (two more, [@MuxGames](https://x.com/MuxGames/status/2122142363912933614) 16 Nov and [@Vitinhnhanh](https://x.com/Vitinhnhanh/status/2132114673281708255) 13 Dec 2026, only show work in progress). About 8 show the full chain (tried → went wrong → fixed → evidence), and 2 have numbers. None states UE 5.9. Engine versions are mostly not given ("n/s").

| # | Author, date | Engine | Tried | Went wrong | Fix | How you can see it worked |
|---|---|---|---|---|---|---|
| 1 | [@vidar_0208](https://x.com/vidar_0208/status/2130588845544530126), 9 Dec 2026 | Unity | Same hammer hit, with and without impact | Plain hit "passes through" | 6-frame (100 ms) hit-stop; 2 pure black/white frames; shake A=10 cm·e^(−t/70 ms), under 1 cm by 170 ms | Split-screen comparison; offsets measured per frame (13.9→3.7 cm). He says the values are design choices, not taken from a game. **REPORTED** |
| 2 | [Sam Novak](https://dev.to/sam_novak_574b07811e18495/a-threejs-sword-slash-trail-on-a-running-character-mount-it-on-the-scene-or-on-the-hero-1305), 13 Oct 2026 | three.js r185, NixieFX 0.1.20 | Trail lifetime 0.2–0.3 s, emitted by distance | Running: trail 2.44 vs 0.97 units behind hilt; 306 vs 184 px; **52% more particles** | Attach trail to the hero | Numbers match standing. Catch: a 90° turn shrinks it to 41 px on screen. **REPORTED** |
| 3 | [@DMeville](https://x.com/DMeville/status/2087741025586647225), 13–14 Aug 2026 | UE, n/s | Niagara ribbon inside an actor Blueprint | Invisible in BP, fine when placed in the world | Pass world position each tick into a user parameter → Particles.Position. He called it "gross" ([reply](https://x.com/DMeville/status/2088364688837087332)) | Trails appeared. **REPORTED** |
| 4 | [envirai](https://realtimevfx.com/t/weapon-trail-project/32224), 29 Nov 2026 | UE, n/s | First ribbon on sword sockets | "Very wavy" on character animation | Tested on the sword alone: smoother. Root cause not found | GIF on the thread. **REPORTED** |
| 5 | [@moonblade_game](https://x.com/moonblade_game/status/2084987582631301505), 5 Aug 2026 | n/s | Same test fight before/after trails, hit reactions, camera | Fight looked flat | Trails + reactions + camera tuning | 31 s clip, 666 views. Stylised look. **REPORTED** |
| 6 | [@rickard256](https://x.com/rickard256/status/2076150152285524318), 12 Jul 2026 | n/s | — | Players: "not obvious when an enemy is damaged" | Hit-stop + hit-flash + particles | 13 s clip, 931 views. **REPORTED** |
| 7 | [@GGGB572853](https://x.com/GGGB572853/status/2115812000328831341), 29 Oct 2026 | n/s | — | "Hits landing but felt weak" | Built an in-game tuning panel for knockback, reactions, effects, hit-stop and sound on one attack | Clip, 10 views. **REPORTED** |
| 8 | [@delaigrodela](https://x.com/delaigrodela/status/2087189141414891672), 11–31 Aug 2026 | UE5, n/s | Dust impacts | Cost worries about translucency | Masked blend + "Distance To Nearest Surface" for the opacity mask; [3-emitter ribbon beam replaced by 2 crossed planes](https://x.com/delaigrodela/status/2093687872419234087) | No numbers given. **REPORTED** |
| 9 | [@CinderWeaver](https://x.com/CinderWeaver/status/2090111940706373897), 19 Aug 2026 | UE5 | Particle-based flash instead of a hit flash | — | — | 5 s clip, 108 views. **REPORTED** |
| 10 | [@StrixOwlGames](https://x.com/StrixOwlGames/status/2103102856022905013), 24 Sep 2026 | Godot | Added sparks to a slash | — | — | Frames: cyan arc and sparks visible by 0.5–1.25 s. 1,527 views. Mecha, not realistic. **REPORTED** |
| 11 | [@iltaen](https://x.com/iltaen/status/2128883058099294501), 4 Dec 2026 | Blender→UE | Trail previewed in Blender | Looks different in UE ("configuring vfx in UE is crazy") | n/s | 867 views. **REPORTED** |
| 12 | [@litmonkeystu](https://x.com/litmonkeystu/status/2096479255685407119), 6 Sep 2026 | n/s | 3-hit axe string | Mashing | Per-swing sound, rumble, "button-mashing-proof combo" | 28 views. Method not stated. **REPORTED** |
| 13 | [@Retrogu777](https://x.com/Retrogu777/status/2137537258295009290), 28 Dec 2026 | SNES homebrew | Hit-stop/shake upgrade | Button mashing | AI tuned against mashing; 4 s cooldown on the combo cutscene | Release notes only. **REPORTED** |
| 14 | [@XzeedDev](https://x.com/XzeedDev/status/2122697890288345150), 17 Nov 2026 | n/s | Demo update | Readability complaints | "Unparryable outlines", combo flow changes from feedback | Patch post. **REPORTED** |
| 15 | [saomin_huang](https://discourse.threejs.org/t/knights-waltz-a-top-down-physics-sword-dueling-game-three-js-rapier-no-game-engine/93523), 15 Aug 2026 | three.js + Rapier | Physics swords | Best tactic was endless spinning; Safari can't decode OGG | Stamina limits sustained spinning; AAC for music | Playable. "Sword feel took far more iteration than the rendering." **REPORTED** |
| 16 | [@annngry_coder](https://x.com/annngry_coder/status/2132749516583362664), 15 Dec 2026 | three.js + WebGPU | Strikes, combos, an ultimate | — | — | See Q3. **REPORTED** |

**By question:**
- **Q1, effects on the blade without magic:** only #8 (dust) and #10 (sparks) are close. I found no X post showing air distortion, sand or edge glint built in Niagara, with a duration or strength. *Not found.*
- **Q2, rhythm of a string:** Two blogs say the last blow pauses longer: "if it was the last hit… the pause is longer" ([valdemird](https://valdemird.com/blog/hit-confirm-hitstop/), 18 Nov 2026). Suggested killing blow 12–20 frames vs light 2–3 ([GameDesignerX](https://gamedesignerx.com/blog/hit-feedback-in-frames-designing-impact-with-hit-stop-shake-and-knockback), 11 Oct 2026). **REPORTED**; these are blogs, not measurements. In Nioh the next-press cue is on the body: a blue swirl around the player marks when a Ki Pulse works ([wiki](https://nioh.wiki.fextralife.com/Ki+Pulse), 2020). **REPORTED**
  - **Pressing too early:** a forum dev used a 150 ms buffer. Others used 6–8 frames for attacks and 3–4 for dodges, fired the buffered press at the first valid frame, and tuned pad and keyboard separately ([Moonjump](https://moonjump.com/forum/game-dev/input-buffering-in-action-games-how-precise-is-precise-enough-and-what-s-your-actual-window-dbe216), Feb 2026, older than six months). **REPORTED**
  - **Mashing:** #12, #13 and #15 handled it, but only #15 says how.
- **Q3, browser clips:** none of the single-person three.js sword clips I found was "praised a lot". The top hand-built one had about 70 likes. The big numbers are AI-showcase posts (e.g. [@TokenGremlin](https://x.com/TokenGremlin/status/2133285790893633568), 16 Dec 2026, 108,313 impressions, "THREE PROMPTS"). **Flagged as hype:** no tuning detail. First two seconds, from frame grabs:
  - [INKBLADE](https://x.com/cherry_mx_reds/status/2097810287382389015) (9 Sep 2026, 1,396 video views): only a menu and an idle figure, no combat by 2 s.
  - [annngry_coder](https://x.com/annngry_coder/status/2132749516583362664) (300 views): run-in, then at about 1.5 s a red arc, a white burst and a damage number on the same frames.
  
  Why that works (**SPECULATION**): the action starts at once, the hit is confirmed in three ways together, and the trail's shape follows the swing. The colour-saturated arc and the numbers don't fit a realistic look. Sound and camera not judged.
- **Q4, effects hiding what matters:** see section 1, point 2. Also "A hit spark that hides the enemy telegraph is a problem" ([@game_developers](https://x.com/game_developers/status/2087817234789896273), 13 Aug 2026). **REPORTED**
- **Q5, sound:** "A sword swing with no whoosh is just a guy waving" ([@htamc10](https://x.com/htamc10/status/2135979749520351323), 24 Dec 2026). Ghost of Tsushima triggered different impacts from animation data via Wwise states ([Meyer](https://bradleymeyer.com/wp-core/2022/09/10/test-3/), 2022). I found **nothing** that compares how the swing, the next-press moment and the last blow sound. *Not found.*
- **Q6, accessibility:** God of War Ragnarök ties audio cues to unblockable rings and adds captions for critical sounds ([Santa Monica](https://sms.playstation.com/stories/god-of-war-ragnarok-accessibility-features), 2022). A deaf reviewer praised Sekiro's visual cues but worried that block timing relies on sound ([Can I Play That](https://caniplaythat.com/2019/03/31/deaf-game-review-sekiro-shadows-die-twice/), 2019). Nothing specific on combo rhythm for deaf or low-vision players in the last six months. *Not found.*
- **Q7, cost:** **no measured ms for sword trails found.** Epic's 5.9 docs give the method, not numbers (section 3). One viral claim, 400 emitters → 7 fps, "retention 4%→19%" ([@FundsaMentalism](https://x.com/FundsaMentalism/status/2136820920270328074), 26 Dec 2026), has no evidence. **Flagged as hype.**

## 3. Steps and settings by name

| Step / setting | Seen working in | Source |
|---|---|---|
| Unreal Insights with `-StatNamedEvents`; timers "Niagara Manager Tick [GT]", "GPU Emitter Dispatch [RT]"; System Editor → Show → "GPU Tick Information" | **UE 5.9 docs** (verified) | [Epic](https://dev.epicgames.com/documentation/unreal-engine/measuring-performance-in-niagara?lang=en-US) |
| Effect Types (scalability), pooling method on Spawn System at Location/Attached; fewer emitters per system | **UE 5.9 docs** | [Epic](https://dev.epicgames.com/documentation/unreal-engine/scalability-and-best-practices-for-niagara?lang=en-US) |
| `stat unit` / `stat unitgraph`; switch the material to Cutout to test whether overdraw is the cost | UE5, minor version n/s (Jan 2026) | [Lancarse](https://www.lancarse.co.jp/blog/2026/01/23/%e3%80%90ue5%e3%80%91niagara%e3%81%ae%e8%b2%a0%e8%8d%b7%e8%a8%88%e6%b8%ac%e3%81%a8%e9%ab%98%e9%80%9f%e5%8c%96%e3%81%aetips/) |
| Emitter "Interpolated Spawning" against gaps when the owner moves fast ("at greater expense") | Version and date not shown | [UE forum](https://forums.unrealengine.com/t/niagara-particle-spawn-is-jittery-when-owner-moves-fast/1798103/14) |
| User parameter → Particles.Position (ribbon in a Blueprint) | Version n/s, Aug 2026 | #3 |
| Scratch Pad custom ribbon facing for sword trails | **Older: UE 5.0-era (2022)**; reposted on the forum on 18 Nov 2026 | [CGHOW](https://cghow.com/animtrail-sword-trail-ribbon-trail-in-ue5-niagara-tutorial/) |
| Attribute Reader ribbons: fix for first-frame gaps | **Older: June 2025**, version n/s | [AntonTaraskin](https://realtimevfx.com/t/fixing-first-frame-gaps-in-niagara-ribbons/29170) |
| Masked blend + "Distance To Nearest Surface" → Opacity Mask | UE5, n/s | #8 |

Nothing here has been confirmed in 5.9 except the two Epic pages.

## 4. Mistakes that come up again and again

| Mistake | How you see it | What people did instead |
|---|---|---|
| Trail judged standing still | In a running capture, the trail's tail lags behind the hilt and the particle count goes up (+52% in #2) | Attach to the character, or compare both (#2) |
| Ribbon wobbles on animated sockets | Wavy edge in slow motion (#4) | Isolate the sword; Interpolated Spawning (forum) |
| Effects cover warnings | Telegraph hidden in frame-by-frame captures; players mod effects off | Reserve white for impact, short trails, effect toggles (section 1, point 2) |
| Every hit feels the same | Identical pause frames on hit 1 and the finisher | Longer finisher pause (valdemird, GameDesignerX) |
| Buffer eats or doubles presses | Mash 10 presses and count attacks that fire; a stick-driven second press fires twice | Separate windows per action; fire at the first valid frame (Moonjump) |

## 5. A ten-minute test

Record at 60 fps on the 3090 Ti, 3-hit string against a dummy:
1. **Standing vs running** (2 min): step through the frames. Check: newest trail point on the blade tip at swing end; tail length similar in both. *Pass mark is Troy's call*; #2 counts as same if within a few percent.
2. **Effects on/off GPU delta** (2 min): `stat unit` with 10 enemies swinging. Write down the ms. No outside benchmark exists to compare against.
3. **Telegraph check** (2 min): enemy swings during your finisher. Pass = the warning is visible in every frame.
4. **String readability, sound off** (2 min): a tester calls "1-2-3" with the TV muted, then blind with sound only. Pass = they name the finisher each time.
5. **Mash vs rhythm** (2 min): 10 presses mashed vs timed. Count blows executed and any double fires.

## 6. Free tools

- **Sonniss GDC Game Audio Bundles**: royalty-free, commercial use allowed, no attribution; AI/ML training banned ([Sonniss](https://sonniss.com/gameaudiogdc)). **VERIFIED** (page opened).
- **Knight's Waltz source**: GPL-3.0 ([forum](https://discourse.threejs.org/t/knights-waltz-a-top-down-physics-sword-dueling-game-three-js-rapier-no-game-engine/93523)). Fine to read. Copying code into a sold game would oblige you to release your source under GPL. **REPORTED**
- **PixelFX** (2D pixel effects): MIT according to [@BeyondTheBoxCN](https://x.com/BeyondTheBoxCN/status/2127379621025141164). Not checked on GitHub, and 2D/pixel, so it barely fits a realistic game. **REPORTED**
- Niagara itself comes under the Unreal EULA, not a free licence.
- A free Niagara spiral-ribbon Scratch Pad from [@antonio_vfx](https://x.com/antonio_vfx/status/2087163299943108860) (11 Aug 2026): licence not stated, so don't count on it.

## 7. Links, with dates

- vidar_0208 hit-stop comparison: https://x.com/vidar_0208/status/2130588845544530126 (9 Dec 2026) *verified (post text opened; frames not viewed)*
- Sam Novak, three.js trail mount test: https://dev.to/sam_novak_574b07811e18495/a-threejs-sword-slash-trail-on-a-running-character-mount-it-on-the-scene-or-on-the-hero-1305 (13 Oct 2026) *verified*
- DMeville Niagara ribbon in BP: https://x.com/DMeville/status/2087741025586647225 (13 Aug 2026) *verified (thread read)*
- DMeville workaround reply: https://x.com/DMeville/status/2088364688837087332 (14 Aug 2026) *verified*
- envirai weapon trail: https://realtimevfx.com/t/weapon-trail-project/32224 (29 Nov 2026) *verified*
- moonblade_game before/after: https://x.com/moonblade_game/status/2084987582631301505 (5 Aug 2026) *verified (text + first 2 s frames)*
- rickard256 hit feedback: https://x.com/rickard256/status/2076150152285524318 (12 Jul 2026) *verified (text)*
- GGGB572853 tuning panel: https://x.com/GGGB572853/status/2115812000328831341 (29 Oct 2026) *verified (text)*
- delaigrodela masked dust: https://x.com/delaigrodela/status/2087189141414891672 (11 Aug 2026) *verified (text)*
- delaigrodela beam optimisation: https://x.com/delaigrodela/status/2093687872419234087 (29 Aug 2026) *verified (text)*
- CinderWeaver particle flash: https://x.com/CinderWeaver/status/2090111940706373897 (19 Aug 2026) *verified (text)*
- StrixOwlGames sparks: https://x.com/StrixOwlGames/status/2103102856022905013 (24 Sep 2026) *verified (text + frames)*
- iltaen Blender vs UE: https://x.com/iltaen/status/2128883058099294501 (4 Dec 2026) *verified (text)*
- litmonkeystu axe combo: https://x.com/litmonkeystu/status/2096479255685407119 (6 Sep 2026) *verified (text)*
- Retrogu777 anti-mash: https://x.com/Retrogu777/status/2137537258295009290 (28 Dec 2026) *verified (text)*
- XzeedDev readability update: https://x.com/XzeedDev/status/2122697890288345150 (17 Nov 2026) *verified (text)*
- Knight's Waltz (three.js forum): https://discourse.threejs.org/t/knights-waltz-a-top-down-physics-sword-dueling-game-three-js-rapier-no-game-engine/93523 (15 Aug 2026) *verified*
- MuxGames: https://x.com/MuxGames/status/2122142363912933614 (16 Nov 2026) *verified (text)*
- Vitinhnhanh: https://x.com/Vitinhnhanh/status/2132114673281708255 (13 Dec 2026) *verified (text)*
- annngry_coder three.js combat: https://x.com/annngry_coder/status/2132749516583362664 (15 Dec 2026) *verified (text + frames)*
- INKBLADE three.js: https://x.com/cherry_mx_reds/status/2097810287382389015 (9 Sep 2026) *verified (text + frames)*
- TokenGremlin AI showcase: https://x.com/TokenGremlin/status/2133285790893633568 (16 Dec 2026) *verified (text via search; video not viewed)*
- Phantom Blade Zero effects-toggle mod: https://www.nexusmods.com/phantombladezero/mods/8 (29 Oct 2026) *verified*
- Region Free PBZ review: https://regionfree.net/phantom-blade-zero-review-wuxia-dark-souls/ (27 Dec 2026) *verified*
- VFX Apprentice, League guide takeaways: https://x.com/VFXApprentice/status/2136854559599534251 (26 Dec 2026) *verified (post); the League guide itself not opened (reported)*
- game_developers spark vs telegraph: https://x.com/game_developers/status/2087817234789896273 (13 Aug 2026) *verified*
- KCD2 combo guide (Steam): https://steamcommunity.com/sharedfiles/filedetails/?id=3442173547 (15 Mar 2025) *verified*
- KCD2 Reddit combo threads: https://www.reddit.com/r/kingdomcome/comments/1l06bs7/kcd2_does_anybody_else_really_hate_combos_in_this (date not seen) *guessed (fetch failed; not opened)*
- Nioh Ki Pulse wiki: https://nioh.wiki.fextralife.com/Ki+Pulse (17 Feb 2020) *verified*
- valdemird hit-stop: https://valdemird.com/blog/hit-confirm-hitstop/ (18 Nov 2026) *verified*
- GameDesignerX hit feedback: https://gamedesignerx.com/blog/hit-feedback-in-frames-designing-impact-with-hit-stop-shake-and-knockback (11 Oct 2026) *verified*
- Moonjump input buffering forum: https://moonjump.com/forum/game-dev/input-buffering-in-action-games-how-precise-is-precise-enough-and-what-s-your-actual-window-dbe216 (13–26 Feb 2026) *verified*
- htamc10 sound pass: https://x.com/htamc10/status/2135979749520351323 (24 Dec 2026) *verified*
- Brad Meyer, Ghost of Tsushima impacts: https://bradleymeyer.com/wp-core/2022/09/10/test-3/ (10 Sep 2022 (from URL)) *verified*
- God of War Ragnarök accessibility: https://sms.playstation.com/stories/god-of-war-ragnarok-accessibility-features (2022) *verified*
- Can I Play That, Sekiro: https://caniplaythat.com/2019/03/31/deaf-game-review-sekiro-shadows-die-twice/ (31 Mar 2019) *verified*
- FundsaMentalism viral claim: https://x.com/FundsaMentalism/status/2136820920270328074 (26 Dec 2026) *verified that it says so; the claim itself unverified*
- Epic: Measuring Performance in Niagara (5.9): https://dev.epicgames.com/documentation/unreal-engine/measuring-performance-in-niagara?lang=en-US (UE 5.9 docs, page date not shown) *verified*
- Epic: Scalability and Best Practices (5.9): https://dev.epicgames.com/documentation/unreal-engine/scalability-and-best-practices-for-niagara?lang=en-US (UE 5.9 docs) *verified*
- Lancarse Niagara load measurement: https://www.lancarse.co.jp/blog/2026/01/23/%e3%80%90ue5%e3%80%91niagara%e3%81%ae%e8%b2%a0%e8%8d%b7%e8%a8%88%e6%b8%ac%e3%81%a8%e9%ab%98%e9%80%9f%e5%8c%96%e3%81%aetips/ (23 Jan 2026) *verified*
- UE forum, Interpolated Spawning: https://forums.unrealengine.com/t/niagara-particle-spawn-is-jittery-when-owner-moves-fast/1798103/14 (date not shown) *verified (says so); date unknown*
- CGHOW sword trail tutorial: https://cghow.com/animtrail-sword-trail-ribbon-trail-in-ue5-niagara-tutorial/ (16 Jun 2022) *verified (search excerpt)*
- CGHOW forum repost: https://forums.unrealengine.com/t/community-tutorial-animtrail-sword-trail-ribbon-trail-guide-for-ue5-niagara/2857330 (18 Nov 2026) *verified*
- AntonTaraskin ribbon gaps: https://realtimevfx.com/t/fixing-first-frame-gaps-in-niagara-ribbons/29170 (11 Jun 2025) *verified*
- Sonniss GDC bundles: https://sonniss.com/gameaudiogdc (page current Dec 2026) *verified*
- PixelFX licence claim: https://x.com/BeyondTheBoxCN/status/2127379621025141164 (30 Nov 2026) *reported (GitHub not opened, got a 403)*
- antonio_vfx spiral ribbon: https://x.com/antonio_vfx/status/2087163299943108860 (11 Aug 2026) *verified (text); licence unknown*

## RESEARCH BRIEF

**Question:** Which sword effects make melee feel great in a realistic look, how do games show where you are in a string without on-screen buttons, and what do they cost? (Brief 18, 29 Dec 2026)

**Key findings:**
- VERIFIED: Trails must be tested while moving. Running smears them and adds 52% more particles (three.js, Novak, 13 Oct 2026). Ribbons wobble on sockets (envirai, 29 Nov 2026), fail inside Blueprints (DMeville, 13 Aug 2026), and gap at speed (UE forum: Interpolated Spawning).
- VERIFIED: Players switch off trails, hit FX and flashes that hide threats (PBZ mod, 29 Oct 2026; Region Free review, 27 Dec 2026; League guide via VFX Apprentice, 26 Dec 2026).
- REPORTED: KCD2's combo cue is an on-screen light bar; a perfect block removes it (Steam guide, Mar 2025). No praised purely in-world cue found in a realistic game.
- REPORTED: Longer pause on the finisher: suggested light 2–3 frames, finisher 12–20 (GameDesignerX, 11 Oct 2026; valdemird, 18 Nov 2026). Measured example: 6-frame stop + 2 B/W frames + decaying shake (vidar_0208, Unity, 9 Dec 2026).
- REPORTED: Input buffer of 150 ms; attacks 6–8 frames, dodges 3–4; fire at the first valid frame; tune pad separately (Moonjump forum, Feb 2026).
- NOT FOUND: measured ms cost of sword trails; Niagara cases confirmed in 5.9; sound design separating swing, next press and finisher; deaf or low-vision cues for combo rhythm; praised single-person three.js sword clips (the big ones are AI-showcase hype).

**Open questions:** Real GPU cost of a ribbon trail plus dust on a 3090 Ti in 5.9 (measure with stat unit and Insights). Whether a diegetic next-press cue can work without a HUD. Player reaction to KCD2 combos (Reddit not opened).

**Confidence:** Low–medium. Only 16 cases, 2 with numbers, none on UE 5.9 or in a realistic sword-and-shield game; links in the report file.
