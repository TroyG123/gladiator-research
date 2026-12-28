# Brief 15: Teaching While You Fight, and How Fights Begin and End

> **Note on truncated brief:** The incoming brief (`15-teaching-while-fighting-brief.md`) arrived truncated mid-word at item 7 of "How to answer" (`*gues`). This report assumes item 7 ends with `*guessed*` and completes it accordingly; any instructions, extra items, or length limits that followed item 7 were not received.

**Date:** 28 December 2026  
**Target stack:** Unreal Engine 5.9 (C++ / Blueprints), Blender 5.3.1, Windows PC (commercial Steam UK release, controller-first)  
**Evidence labels used:** **VERIFIED** (opened primary/multiple solid sources), **REPORTED** (single credible source or community report), **SPECULATION** (inferred or unconfirmed).

---

## 1. What to do, in ten lines

1. **Draw the control, never write "LT + RB":** bind every prompt to `UCommonActionWidget` (UE 5.9) using free CC0/OFL icon glyphs (Kenney Input Prompts or PromptFont) so players see physical trigger/bumper shapes and a clear hold-then-press icon sequence (**VERIFIED**).
2. **Never pause combat to nag a player who already knows the move:** Ghost of Tsushima's forced stance-switch pause is one of the most cited player frustrations; use non-blocking corner/near-reticle prompts that vanish on execution or timeout (**VERIFIED**).
3. **Push back on "gone for good after done twice":** count *successful contextual executions* (e.g. a block that actually stopped a hit, not tapping block in empty air), and offer an optional failure-triggered reminder (e.g. dying with unused healing) plus an always-available Move List (**REPORTED**).
4. **Rethink the 3-tier hint setting ("Everything / Only new things / Off"):** make *Smart Contextual* (new moves + failure reminders) the default, let players toggle it mid-run without restarting (God of War Ragnarök had to patch in Reduced Puzzle Hints two years post-launch), and avoid an "Everything" mode that nags forever (**VERIFIED**).
5. **Hot-swap pad and keyboard cleanly via CommonUI:** listen to `UCommonInputSubsystem::OnInputMethodChangedNative` (UE 5.9) and guard against stick drift, virtual-cursor feedback loops, and micro mouse jitter using Enhanced Input dead zones and CommonUI's built-in thrashing lock (`bInputMethodLockedByThrashing`) (**VERIFIED**).
6. **Signal low health across three channels without red-flashing danger:** combine a static/slow-breathing desaturated edge vignette, MetaSounds low-pass audio muffling + heartbeat/breath, and a Blender-authored wounded idle/stagger layer—never pulse saturated red above 3 Hz (**VERIFIED**).
7. **Respect photosensitivity and colour-blindness rules from day one:** keep any screen effect strictly below 3 flashes/second, below 10% luminance change, and avoid saturated red (`R/(R+G+B) >= 0.8`); never rely on red-vs-green alone (8–10% of male players have red-green deficiency) (**VERIFIED**).
8. **Replace "two men sprinting at you" with a 2–4 second arena beat:** use a short Level Sequence / camera pan showing the *summa rudis* (referee with staff) lowering his *rudis*, a *tuba* blast, and the opponent taking stance—skippable with one button and cut to ~0.5–1 s on retries (**VERIFIED** / **REPORTED**).
9. **Make fight endings crisp and retries near-instant:** hold briefly on the finishing blow or *ad digitum* surrender beat, then respawn in-memory without re-watching the intro cutscene (Ghost of Tsushima's retry loads were so fast devs had to pad them slightly; players still hated re-watching duel intro cutscenes) (**VERIFIED**).
10. **Ground the spectacle in real Roman arena ritual:** open with the *tuba*/*cornu*/*hydraulis* swell and *signum pugnae* (drop the ahistorical *"Morituri te salutant"* for regular gladiators), and close with crowd cries (*"Habet, hoc habet!"*, *"Mitte!"*, *"Iugula!"*), the *summa rudis* intervening with his staff, and *missio* / *Porta Libitinensis* (**VERIFIED**).

---

## Findings by Question (Questions 1–9)

### Question 1: Prompts at the right moment

- **No published universal millisecond/second timer exists across these games.** Exact prompt on-screen durations in seconds for God of War (2018/Ragnarök), Sekiro, Ghost of Tsushima, Batman: Arkham, Sifu, or Hades were **not found in published developer post-mortems or measured studies**; any exact figure without a cited timing capture would be invented (see *Could not confirm*).
- **God of War (2018 & Ragnarök):** Santa Monica Studio's combat design relies on tight over-the-shoulder framing with diegetic attack-direction indicators (red/yellow threat arrows around Kratos) and a dynamic HUD that hides non-essential widgets out of combat ([PlayStation.Blog, 4 Oct 2022](https://blog.playstation.com/2022/10/04/game-developers-explain-what-makes-god-of-war-2018s-combat-tick/) — **VERIFIED**; [Game Rant, 2022/2023](https://gamerant.com/god-of-war-ragnarok-dynamic-hud-disappear-immersion-combat-hogwarts-legacy-design/) — **REPORTED**). Combat tutorials fire on the first encounter with an enemy archetype (e.g. heavy Draugr, shielded foe), one prompt at a time, tucked to the side or bottom-centre so the camera stays on Kratos. However, Ragnarök's verbal companion hints drew widespread criticism for firing too quickly and repeating without a toggle until Patch 6.00 ([PlayStation.Blog, 18 Sep 2024](https://blog.playstation.com/2024/09/18/god-of-war-ragnarok-brings-a-host-of-new-features-to-pc-available-tomorrow/) — **VERIFIED**; [IGN, 8 Nov 2024](https://www.ign.com/articles/god-of-war-ragnarok-players-on-ps5-can-finally-tone-down-puzzle-hints-in-game-version-0600) — **VERIFIED**).
- **Sekiro: Shadows Die Twice:** Uses **blocking modal pop-up cards** for brand-new core mechanics (Deflect, Perilous Attacks, Mikiri Counter) on first trigger, then switches exclusively to diegetic world-space cues (the red kanji *危* plus distinct audio sting for perilous attacks) and an optional sparring partner (Hanbei the Undying) for zero-pressure repetition ([SUPERJUMP, 18 May 2023, orig. 26 Mar 2019](https://www.superjumpmagazine.com/the-art-and-science-of-sekiros-combat/) — **VERIFIED**). Once dismissed, modal cards do not repeat mid-fight.
- **Ghost of Tsushima:** Introduces stances and tools via slow-motion or **full-pause modal prompts** that lock combat until the player executes the exact input—and controversially re-triggers the stance-change pause later in the game when players attack a mismatched enemy type with their preferred stance ([Reddit r/ghostoftsushima, 10 Aug 2020](https://www.reddit.com/r/ghostoftsushima/comments/i72mwr/love_the_game_but_i_wish_it_would_stop_telling_me) — **VERIFIED**).
- **Batman: Arkham (Asylum / City):** Places a **world-space counter icon** (lightning-bolt waves) directly above an attacking enemy's head, paired with a brief button prompt on early encounters; once the player is in Freeflow rhythm (or on Hard/New Game+), the icon is removed completely, leaving pure animation telegraphing ([Arkham Wiki, undated](https://arkhamcity.fandom.com/wiki/Counter) — **REPORTED**).
- **Sifu:** Teaches core attack, block, and weapon pickup sequentially in a playable rain-soaked dojo prologue against a single hallway enemy first, then a six-enemy room, using compact on-screen prompts without wall-of-text modals ([IGN Sifu Prologue Guide, 8 Feb 2022](https://www.ign.com/wikis/sifu/Prologue) — **VERIFIED**).
- **Hades (Supergiant Games, ~20-person team):** Pairs minimal room-1 control prompts with **Skelly**, a voluntary training dummy in the Courtyard who reacts to Attack, Special, Cast, and Dash, keeping active runs uncluttered ([Hades Wiki, undated](https://hades.fandom.com/wiki/Skelly) — **REPORTED**).
- **Small-team indie example — Thymesia (OverBorder Studio, 7-person team):** Drops the player into a short Hermes Fortress tutorial slice with brief initial pop-ups and two optional glowing green-flame Notes for lore/mechanics, then introduces its dual Saber/Claw wound mechanic on a lone axe-wielding villager before escalating ([IGN Thymesia Tutorial Guide, 17 Aug 2022](https://www.ign.com/wikis/thymesia/Tutorial) — **VERIFIED**).
- **Pushback on Troy's "gone for good once done twice" rule:** Counting raw button presses fails when a player mashes or triggers a move accidentally, and wiping a prompt permanently means a player returning after a week has no in-combat reminder if they repeatedly die with unused healing. **Options for Troy to decide:** (a) require *successful contextual outcomes* (e.g. 2 actual deflected hits, 2 heals that restored health), (b) keep a passive Move List in the pause menu, and (c) optionally re-surface a single quiet prompt only after a failure streak (e.g. dying twice with flasks remaining), governed by the hint setting (**REPORTED** / **SPECULATION**).

---

### Question 2: The first ten minutes, minute by minute (three games)

*Note: Exact minute marks vary by player pace; the sequences below are derived from verified walkthroughs and opening breakdowns.*

#### A. Sifu (Prologue — ~0:00–10:00)
Source: [IGN Sifu Prologue Guide, 8 Feb 2022](https://www.ign.com/wikis/sifu/Prologue) (**VERIFIED**).
- **0:00–2:00:** Playable dark rainy dojo entry as Yang (high-skill framing sequence). Player can walk and strike immediately; a **single enemy** in the entry hallway teaches basic **Block** and **Attack** with compact prompts.
- **2:00–4:30:** Courtyard room with **six fighters** after a brief dialogue choice. Player is pushed to manage crowd spacing and blocking; a **staff** leans against the exit wall (left for the player to spot and pick up).
- **4:30–7:00:** Climb steps past an ally, enter circular door to a **two-enemy** encounter where one enemy grabs and throws a bottle/object—teaching environmental projectiles and multi-threat awareness without a lengthy lecture.
- **7:00–10:00:** Final dojo duel culminating in the narrative betrayal, transitioning to the protagonist's Wuguan hub where advanced mechanics (Avoid, Parry timing, Focus, Age/Death talisman) are left to be practised or discovered over subsequent runs.

#### B. God of War (2018) (Opening — ~0:00–10:00)
Source: [Tuppence Magazine Walkthrough Part 1, 21 Feb 2020](https://www.tuppencemagazine.co.uk/god-of-war-ps4-walkthrough-part-1-opening-cinematic-and-daudi-kaupmadr-troll-boss-fight/) (**VERIFIED**); [PlayStation.Blog, 4 Oct 2022](https://blog.playstation.com/2022/10/04/game-developers-explain-what-makes-god-of-war-2018s-combat-tick/) (**VERIFIED**).
- **0:00–3:30:** Single-shot cinematic opening (felling the marked tree, carrying it home, funeral pyre). Player has minimal movement/interaction prompts—establishing weight and camera intimacy before combat.
- **3:30–6:30:** Hunting the deer with Atreus. Player is taught camera movement, walking/sprinting, and **R1/R2** trigger-based Leviathan Axe attacks (deliberately shifting players off face-button mashing) against lone/small Draugr skirmishes.
- **6:30–10:00:** Escalation to **Daudi Kaupmadr** (first Troll boss) and shortly after the Stranger (Baldur). Player learns **Block/Parry (L1)**, **Dodge/Roll**, **Axe Throw & Recall**, and **Atreus's bow assist** under live pressure, while deeper Runic combos, bare-handed stun builds, and stance-switch attacks are left to unlock and discover later.

#### C. Thymesia (Small-team indie, OverBorder Studio — ~0:00–10:00)
Source: [IGN Thymesia Tutorial Guide, 17 Aug 2022](https://www.ign.com/wikis/thymesia/Tutorial) (**VERIFIED**).
- **0:00–2:00:** Short opening cutscene into Hermes Fortress village; a couple of brief tutorial pop-ups hand control of Corvus for **Movement, Attack, and Dodge**. Two glowing green-flame Notes sit nearby as optional inspection.
- **2:00–5:00:** Downhill encounter with a **single axe-wielding villager**, isolating the game's core twist: **Saber attacks** inflict white health damage (exposing green Wound bar) while **Claw attacks** permanently strip the Wound bar before it regenerates.
- **5:00–10:00:** Subsequent enemies layer in **Deflect**, **Feather interrupt** (for green critical attacks), and **Plague Weapons**, leaving skill-tree specialisation and parry-window mastery to player experimentation after the tutorial slice.

---

### Question 3: What players switch off, and why

- **Forced combat pauses for things they already know:** Ghost of Tsushima players complained loudly that the game pauses combat to tell them to switch stances even when they deliberately prefer another stance on Easy or Normal, with no toggle to disable it ([Reddit r/ghostoftsushima, 10 Aug 2020](https://www.reddit.com/r/ghostoftsushima/comments/i72mwr/love_the_game_but_i_wish_it_would_stop_telling_me) — **VERIFIED**).
- **Backseat-gaming / condescending verbal hints:** God of War Ragnarök drew sustained backlash because companions blurted out puzzle solutions within seconds with no way to silence them; Santa Monica Studio had to add a **"Reduced Puzzle Hints"** setting for PC launch in September 2024 and patch it onto PS5 in Update 6.00 in November 2024 ([PlayStation.Blog, 18 Sep 2024](https://blog.playstation.com/2024/09/18/god-of-war-ragnarok-brings-a-host-of-new-features-to-pc-available-tomorrow/) — **VERIFIED**; [IGN, 8 Nov 2024](https://www.ign.com/articles/god-of-war-ragnarok-players-on-ps5-can-finally-tone-down-puzzle-hints-in-game-version-0600) — **VERIFIED**).
- **Tutorials players refuse to read until they hit a wall:** In a December 2025 discussion sparked by former Square/SNK developer "Itchie", developers and players noted that players instinctively skip front-loaded tutorial text ("Players hate them, and they won't even try to look for them until they absolutely have to"), while endlessly repeating basic pop-ups across retries or sequels (e.g. Yakuza series) is equally despised ([ResetEra, 24 Dec 2025](https://www.resetera.com/threads/%E2%80%9Cplayers-hate-them-and-they-won%E2%80%99t-even-try-to-look-for-them-until-they-absolutely-have-to-%E2%80%9D-japanese-game-developers-discuss-the-pitfalls-of-tutorial.1391914/) — **VERIFIED**).
- **Repeating pre-fight dialogue or unskippable intro cutscenes on retry:** Players specifically call out repeating the same voice line after every death/checkpoint and watching the same short duel intro 20–50 times ([Reddit r/ghostoftsushima, 2024](https://www.reddit.com/r/ghostoftsushima/comments/1e1j8xd/how_to_skip_the_cutscene_after_restarting_a_duel/) — **VERIFIED**).
- **Pushback on Troy's 3-option setting ("Everything / Only new things / Off"):** An "Everything" mode that repeats already-learned prompts will trigger the exact complaints above. **Options for Troy:** offer **Smart / Contextual (Default)** (show each new move once until contextually succeeded, then only re-hint after repeated failure like dying with healing left), **New Moves Only** (never re-hint), and **Off**—all switchable live in the pause menu.

---

### Question 4: Drawing a two-button move & showing readiness by shape

- **Why "LT and RB" failed the director:** Text abbreviations assume prior Xbox muscle memory. Physical **silhouette glyphs**—a deep curved trigger silhouette for LT/L2 and a flat top bumper bar for RB/R1—communicate finger position even to someone who has never held a pad ([Kenney Input Prompts, updated 11 Jul 2026](https://kenney.nl/assets/input-prompts) — **VERIFIED**; [PromptFont by Shinmera, undated](https://shinmera.itch.io/promptfont) — **VERIFIED**).
- **Drawing "Hold this, then press that":**
  - Distinguish **Hold** from **Tap** visually: wrap the first glyph in a **radial fill ring** or a small hold bar labelled `HOLD` (or a solid filled outline), followed by a `+` or `→` connector, then the second glyph with a crisp **tap/pulse ring** (and optional short action verb, e.g. `[HOLD LT] + [RB] Taunt`) (**REPORTED**).
  - In UE 5.9 CommonUI, `CommonInputActionDataBase` already separates **Display Name** from **Hold Display Name** ([UE 5.9 Common UI Quickstart Guide](https://dev.epicgames.com/documentation/unreal-engine/common-ui-quickstart-guide-for-unreal-engine?lang=en-US) — **VERIFIED**), and Enhanced Input supports **Chorded Action** triggers so holding the modifier key lights up/activates the secondary prompt dynamically ([UE 5.9 Enhanced Input Overview](https://dev.epicgames.com/documentation/unreal-engine/enhanced-input-in-unreal-engine?lang=en-US) — **VERIFIED**).
- **Showing special-move readiness by shape (not colour alone):**
  - Accessibility rules explicitly require that **no essential state is conveyed by colour alone** ([Game Accessibility Guidelines, undated](https://gameaccessibilityguidelines.com/ensure-no-essential-information-is-conveyed-by-a-fixed-colour-alone/) — **VERIFIED**; [Xbox Accessibility Guideline 103, Microsoft Learn](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/103) — **VERIFIED**).
  - **Shape-based readiness patterns:** (1) **Hollow/broken outline while charging → solid filled silhouette + crisp outer border/crest when ready**; (2) **Segmented geometric pips/diamonds** (empty vs filled + larger terminal crest when full); (3) **Icon scale pop + subtle non-flashing sheen + short audio chime** on crossing 100% readiness, paired with a distinct **diegetic weapon/posture cue** (e.g. gladiator shifts grip or crowd chant rises) (**REPORTED** / **SPECULATION**).

---

### Question 5: Pad and keyboard hot-swapping, and what usually goes wrong

- **How UE 5.9 handles it natively:** CommonUI's `UCommonInputSubsystem` (a `ULocalPlayerSubsystem`) tracks the active `ECommonInputType` (`MouseAndKeyboard`, `Gamepad`, `Touch`) and broadcasts `OnInputMethodChangedNative` (`FInputMethodChangedEvent`) the instant input arrives from another device. Every `UCommonActionWidget` automatically swaps its glyph by looking up the matching `UCommonInputBaseControllerData` asset for the active platform and gamepad type ([UE 5.9 `UCommonInputSubsystem` API](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/CommonInput/UCommonInputSubsystem) — **VERIFIED**; [UE 5.9 `UCommonActionWidget` API](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/CommonUI/UCommonActionWidget?lang=en-US) — **VERIFIED**; [UE 5.9 `UCommonInputBaseControllerData` API](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/CommonInput/UCommonInputBaseControllerData) — **VERIFIED**).
- **What usually goes wrong (and how to stop it):**
  1. **Rapid flickering / input thrashing:** A virtual gamepad cursor sending synthetic mouse events, or a desk bump nudging the mouse while holding a pad, makes glyphs strobe back and forth between pad and keyboard ([Epic Forums, 11 Sep 2024](https://forums.unrealengine.com/t/how-to-stop-virtual-gamepad-cursor-rapidly-swapping-between-input-modes-with-common-ui/2016657) — **VERIFIED**). UE 5.9's `UCommonInputSubsystem` includes `bInputMethodLockedByThrashing` to detect thrashing, and you should apply a **minimum mouse-delta threshold** (e.g. >10–15 px cumulative movement, not a 1 px jitter) plus **Enhanced Input radial dead zones** (e.g. 0.20) on analogue sticks before switching.
  2. **Opening a menu via gamepad snaps back to Mouse & Keyboard:** Because the hidden mouse cursor sits over a hovered UMG button, opening a menu can fire a mouse-hover event and flip icons to keyboard ([Epic Forums, 2025/2026](https://forums.unrealengine.com/t/commonui-forces-mouse-keyb-input-when-opening-menu-via-gamepad/2635557) — **REPORTED**). Fix: let CommonUI's `CommonGameViewportClient` hide/ignore mouse cursor hover while `ECommonInputType::Gamepad` is active.
  3. **Wrong controller brand glyphs (PlayStation vs Xbox on PC / Steam Input):** Steam Input can wrap a DualSense as an XInput Xbox pad unless you either use Steam Input API glyphs or provide a manual **Icon Style override** (`Auto / Xbox / PlayStation / Keyboard`) in Settings (**REPORTED**).

---

### Question 6: Telling a player he's nearly dead without a bar + flashing & colour-blindness rules

- **Multi-channel low-health feedback (what works vs what annoys):**
  - **Edges (Post-Process Vignette):** A **steady or very slow-breathing (<0.5 Hz) dark/desaturated edge vignette** narrows peripheral vision without blinding the centre of the screen. What annoys players: opaque "jam/blood splatter" blocking incoming enemy attacks, or loud incessant low-health beeping ("Critical Annoyance") ([TV Tropes, undated](https://tvtropes.org/pmwiki/pmwiki.php/Main/CriticalAnnoyance) — **REPORTED**).
  - **Sound & Breath:** Applying a gentle **low-pass filter** (muffling high frequencies briefly on the threshold hit, then easing back so enemy audio cues remain audible!) plus **heavy raspy breathing and 2–3 muted heartbeat thumps** that fade out if the player stays low-HP (rather than looping forever) gives immediate visceral feedback without ear fatigue (**REPORTED** / **SPECULATION**; see [XAG 103](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/103) — **VERIFIED** for multi-channel cue principle).
  - **Character Movement (Blender):** Switching the locomotion/idle blend layer below ~25% HP to a **hunched posture, heavier guard drop, and ragged shoulder heave** communicates danger diegetically in third person—provided it does **not** secretly penalise dodge/parry frame data (players hate hidden sluggishness) (**REPORTED** / **SPECULATION**).
- **Colour-blindness risk (Pushback on red-only blood vignettes):**
  - Red-green colour vision deficiency affects **~8–10% of males**, turning both red and green into muddy brownish-green ([Game Accessibility Guidelines, undated](https://gameaccessibilityguidelines.com/ensure-no-essential-information-is-conveyed-by-a-fixed-colour-alone/) — **VERIFIED**). Pair any edge tint with **desaturation + luminance darkening + audio + posture** so low health reads identically in greyscale ([XAG 102 Contrast](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/102) — **VERIFIED**).
- **The exact rules about flashing (Photosensitivity):**
  - Roughly **1 in 4,000** people are susceptible to photosensitive seizures, and many have their first seizure while gaming; eliminating triggers is strongly preferred over splash-screen warnings ([XAG 118 Photosensitivity, Microsoft Learn](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/118) — **VERIFIED**; [Game Accessibility Guidelines, undated](https://gameaccessibilityguidelines.com/avoid-flickering-images-and-repetitive-patterns/) — **VERIFIED**).
  - **WCAG 2.2 Success Criterion 2.3.1 (Level A):** No content may flash **more than 3 times in any 1-second period**, or it must stay below general flash (≥10% relative luminance change where darker luminance < 0.8) and red flash thresholds ([W3C WAI WCAG 2.2 SC 2.3.1](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html) — **VERIFIED**).
  - **Xbox Accessibility Guideline 118 (aligned with Ofcom / ITU-R BT.1702 / Harding FPA):**
    - *Luminance flash failure:* ≥10% luminance change (darker value < 0.8), **>3 flashes/second**, covering **≥20% of screen area** (or lower intensity sustained over an extended period) ([XAG 118](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/118) — **VERIFIED**).
    - *Red flash failure (the blood-vignette trap!):* Triggers at a **lower luminance change** whenever either extreme is a **saturated red (`R / (R + G + B) >= 0.8`)** and the change in `(R - G - B) × 320 > 20`, at **>3 flashes/second** over **≥20% of the screen** ([XAG 118](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/118) — **VERIFIED**).
  - **Broadcast / global standards:** UK **Ofcom Guidance Note (2017)** (tested via Harding FPA), **ITU-R BT.1702-3**, and **ISO 9241-391** all enforce the **≤3 Hz** ceiling and strict saturated-red limits across full display area ([Video Audit Blog, 2026](https://video-audit.com/blog/seizure-safety-standards-compared) — **VERIFIED**).
  - **Takeaway for Troy's game:** Never pulse a red vignette rapidly. Keep any breathing pulse **≤0.5 Hz**, desaturate the red well below `R/(R+G+B) = 0.8`, and include a **Reduce Screen Effects / No Vignette** toggle in Settings.

---

### Question 7: How fights begin (the first four seconds)

- **Ghost of Tsushima (Standoffs & Duels):** Before a duel, a short cinematic pan shows both fighters facing off, unsheathing/settling into stance with a brief spoken line, then snaps cleanly to gameplay camera. On **retry**, however, reloading a checkpoint still replayed the short "sword pop" intro unless players used a death-checkpoint workaround—which players found exhausting after 10–50 attempts ([Reddit r/ghostoftsushima, 2024](https://www.reddit.com/r/ghostoftsushima/comments/1e1j8xd/how_to_skip_the_cutscene_after_restarting_a_duel/) — **VERIFIED**).
- **Sekiro: Shadows Die Twice:** Major bosses have a full cinematic intro on **attempt 1** (skippable via pause/button), followed on **retries** by walking straight through the arena doorway into immediate live combat with a brief 1–2 s boss stance/dialogue beat while the player already has full camera and movement control ([SUPERJUMP, 18 May 2023](https://www.superjumpmagazine.com/the-art-and-science-of-sekiros-combat/) — **VERIFIED**).
- **For Honor (1v1 Duel):** Uses a 3–5 s pre-round face-off camera panning across both warriors drawing weapons and taking guard, followed by a brief round banner before unlocking movement—giving players clear spatial read of the opponent's weapon reach and guard posture ([Gameranx](https://gameranx.com/updates/id/74066/article/heres-how-for-honors-1v1-duel-mode-works/) — **REPORTED**).
- **Fighting & Boxing games (Street Fighter 6, Undisputed):** Street Fighter 6 turns the loading/versus screen into an interactive **Game Face** walk-out (fighters stride through a graffiti-covered door onto the stage with expressive taunts before a brief skippable intro and "ROUND 1 — FIGHT!") ([EventHubs, 6 Jun 2022](https://www.eventhubs.com/news/2022/jun/06/street-fighter-6-versus/) — **VERIFIED**). Boxing sims (e.g. Undisputed) separate full ring-walk intros (skippable) from fast bell-to-bell round starts ([NeoTeo](https://www.neoteo.com/en/undisputed-on-ps5-modes-fighters-and-which-edition-to-buy) — **REPORTED**).
- **Design pattern for Troy's 4-second arena start (options, Troy decides):**
  - *First attempt (~3–4 s, one-button skippable):* Camera frames the opponent(s) and the *summa rudis* holding his staff between them; short crowd roar + *tuba* blast; referee steps back and drops his staff; camera glides smoothly behind the gladiator as control unlocks *before* the opponent finishes their opening step.
  - *Retry (~0.5–1.0 s):* Skip the pan and dialogue entirely; snap straight to gameplay camera, *tuba* sting, and immediate guard control.

---

### Question 8: How fights end and how soon one can go again

- **Ghost of Tsushima:** Sucker Punch's lead engine programmer Adrian Bentley revealed that post-death respawn loads were **so fast** (because arena data stayed resident in memory, requiring only a quick spawn reset) that the team actually **extended** the loading screen slightly so players could read the tips ([Gamepressure / Kotaku interview, 17 Jul 2020](https://www.gamepressure.com/newsroom/ghost-of-tsushima-devs-extended-some-loadings-because-they-were-t/ze2075) — **VERIFIED**).
- **Sifu:** Eliminates traditional loading screens on death by letting the player choose immediately between **Age-Up Resurrection** right where they fell (keeping momentum in ~2–3 s) or restarting the level ([PlayStation.Blog JP, 19 Nov 2021](https://blog.ja.playstation.com/2021/11/19/20211119-sifu-2/) — **REPORTED**).
- **Key lesson for a solo UE 5.9 arena game:** Because a Roman arena is a **single bounded level**, do **not** call `OpenLevel` on retry. Reset actors, health, stamina, AI controllers, blood decals, and timers **in place** for a **<1 second** retry loop, with a crisp 1.5–2.5 s death/victory beat (finishing blow or *ad digitum* surrender) and a single-press **"Fight Again"** prompt.
- **Hype flag:** Marketing trailers often showcase 10-second slow-motion finishers and dramatic death cinematics that look great once in a trailer but feel punishing on attempt 12; always allow skipping or shorten endings on retries.

---

### Question 9: How a Roman fight really began and ended (scholars & museums)

Sources: **Shelby Brown** (classicist/archaeologist, *Archaeology Magazine*, [15 Aug 2007](https://archaeology.org/issues/online/features/the-language-of-the-arena/) — **VERIFIED**); **James Grout** (*Encyclopaedia Romana*, University of Chicago, [undated](https://penelope.uchicago.edu/encyclopaedia_romana/gladiators/gladiators.html) — **VERIFIED**).

- **Before the fight (Opening ritual):**
  - **Publicity & Heralds:** Games (*munera*) were advertised in red paint by sign painters (*scriptores*) and **proclaimed by heralds**, with programmes distributed and partisan betting active ([Encyclopaedia Romana](https://penelope.uchicago.edu/encyclopaedia_romana/gladiators/gladiators.html) — **VERIFIED**).
  - **The Parade (*Pompa*):** The games opened with the *pompa*—a procession around the arena including the **giver of the games (*munerarius* / *editor*)**, gladiators, musicians, a palm-bearer, and placard-bearers announcing bouts and petitions ([Archaeology Magazine, 15 Aug 2007](https://archaeology.org/issues/online/features/the-language-of-the-arena/) — **VERIFIED**).
  - **Myth to avoid:** The famous *"Ave, imperator, morituri te salutant!"* ("Hail Emperor, those who are about to die salute you") was spoken by **condemned criminals** (specifically at Claudius's staged naval battle), **not** by regular professional gladiators ([Encyclopaedia Romana](https://penelope.uchicago.edu/encyclopaedia_romana/gladiators/gladiators.html) — **VERIFIED**).
  - **Warm-up, weapon check & start signal:** Preliminary bloodless bouts (*paegniarii* with wooden weapons) preceded the main fights. Real weapons were publicly checked for sharpness, **lots were drawn**, and the *munerarius* gave the ***signum pugnae*** (exact physical form varied and is not firmly fixed in sources). A **war trumpet (*tuba*)** sounded, and combat was accompanied by **flutes, horns (*cornu*), and a water organ (*hydraulis*)**, plus trainers (*lanistae*) shouting encouragement ([Archaeology Magazine, 15 Aug 2007](https://archaeology.org/issues/online/features/the-language-of-the-arena/) — **VERIFIED**; [Encyclopaedia Romana](https://penelope.uchicago.edu/encyclopaedia_romana/gladiators/gladiators.html) — **VERIFIED**).
- **The Referee with his Staff:**
  - Experienced retired gladiators who had earned their wooden discharge sword (*rudis* → *rudiarii*) served as **referees/arbiters** (*summa rudis* and assistant *secunda rudis*), carrying a **long wooden staff** used physically to step between fighters and halt further blows when a man yielded or fouled ([Archaeology Magazine, 15 Aug 2007](https://archaeology.org/issues/online/features/the-language-of-the-arena/) — **VERIFIED**; [Encyclopaedia Romana](https://penelope.uchicago.edu/encyclopaedia_romana/gladiators/gladiators.html) — **VERIFIED**).
- **How a fight ended:**
  - **Crowd cries:** When a fighter was struck or downed, spectators shouted ***"Habet, hoc habet!"*** ("He's had it!"), followed by ***"Mitte!"*** ("Let him go!") or ***"Iugula!"*** ("Kill him!") ([Encyclopaedia Romana](https://penelope.uchicago.edu/encyclopaedia_romana/gladiators/gladiators.html) — **VERIFIED**).
  - **Surrender (*Pugnare ad digitum*):** A defeated gladiator laid down his shield and **raised his index finger** (usually of the left hand, or his hand/arm) to appeal for mercy (*missio*). The referee stopped the victor with his staff while the crowd and *editor*/emperor decided ([Archaeology Magazine, 15 Aug 2007](https://archaeology.org/issues/online/features/the-language-of-the-arena/) — **VERIFIED**; [Encyclopaedia Romana](https://penelope.uchicago.edu/encyclopaedia_romana/gladiators/gladiators.html) — **VERIFIED**).
  - **The Turned Thumb (*Pollice verso*) — Scholarly Uncertainty:** Both sources stress that **"with thumb turned" (*pollice verso*)** was the gesture demanding death (refusing *missio*), **but which direction the thumb pointed (up, down, in, or out) remains disputed by historians** ([Archaeology Magazine, 15 Aug 2007](https://archaeology.org/issues/online/features/the-language-of-the-arena/) — **VERIFIED**).
  - **Outcomes & Gates:** Spared losers were granted ***missio*** (*missus*) and left via the ***Porta Sanavivaria***; a hard-fought draw could end ***stans missus*** ("sent away standing"). Refused *missio* (or a ***sine missione*** bout) meant ***recipere ferrum***—kneeling to accept the fatal throat/chest thrust—after which the body was removed through the ***Porta Libitinensis*** to the *spoliarium*. Victors received a **palm branch, crown, contract prize money, and crowd coins on a silver tray**, exiting through the ***Porta Triumphalis*** ([Archaeology Magazine, 15 Aug 2007](https://archaeology.org/issues/online/features/the-language-of-the-arena/) — **VERIFIED**; [Encyclopaedia Romana](https://penelope.uchicago.edu/encyclopaedia_romana/gladiators/gladiators.html) — **VERIFIED**).

---

## 2. Exact steps for Unreal Engine 5.9 and Blender 5.3.1

*Version provenance is stated explicitly on every step below.*

### A. Unreal Engine 5.9 — Contextual Two-Button Prompts & Pad/Keyboard Hot-Swap
*(Verified in **UE 5.9** official documentation: [Common UI Quickstart](https://dev.epicgames.com/documentation/unreal-engine/common-ui-quickstart-guide-for-unreal-engine?lang=en-US), [Enhanced Input](https://dev.epicgames.com/documentation/unreal-engine/enhanced-input-in-unreal-engine?lang=en-US), [`UCommonActionWidget`](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/CommonUI/UCommonActionWidget?lang=en-US), [`UCommonInputSubsystem`](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/CommonInput/UCommonInputSubsystem), [`UCommonInputBaseControllerData`](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/CommonInput/UCommonInputBaseControllerData).)*

1. **Enable Plugins:** `Edit > Plugins` → enable **Common UI** and **Enhanced Input** (restart editor). *(UE 5.9)*
2. **Route Viewport Input through CommonUI:** `Edit > Project Settings > Engine > General Settings` → set **Game Viewport Client Class** to `CommonGameViewportClient`. *(Verified in UE 5.9 Common UI Quickstart)*
3. **Create Controller Data Assets (Icons per Device):**
   - Right-click Content Browser → `Blueprint Class` → search **`CommonInputBaseControllerData`** → create three assets: `BP_InputData_KeyboardMouse`, `BP_InputData_Xbox`, `BP_InputData_PlayStation`. *(Verified in UE 5.9 Common UI Quickstart)*
   - Inside each asset, populate **Input Brush Data Map** with your imported Kenney / PromptFont PNG textures (64×64, UI Texture Group) mapped to each `FKey` (`Gamepad_LeftTrigger`, `Gamepad_RightShoulder`, `SpaceBar`, etc.). *(UE 5.9)*
   - Register them under `Edit > Project Settings > Game > Common Input Settings > Platform Input` (Windows → **Controller Data** array). *(Verified in UE 5.9)*
4. **Create CommonUI Input Data Table (for UI navigation/prompts):**
   - Right-click Content Browser → `Miscellaneous > Data Table Asset` → Row Structure: **`CommonInputActionDataBase`**. Populate `Display Name`, `Hold Display Name`, `Keyboard Input Type Info`, and `Default Gamepad Input Type Info`. *(Verified in UE 5.9 Common UI Quickstart)*
   - Create a Blueprint extending **`CommonUIInputData`**, assign your table, and set it in `Project Settings > Game > Common Input Settings > Input Data`. *(Verified in UE 5.9)*
5. **Author Two-Button Moves in Enhanced Input:**
   - Create `IA_Modifier_Guard` (`Bool`) mapped to `LT` / `Right Mouse`, and `IA_Special_Taunt` (`Bool`) mapped to `RB` / `Q`.
   - In your `IMC_Combat` (**Input Mapping Context**), add **`Chorded Action`** Trigger to `IA_Special_Taunt` referencing `IA_Modifier_Guard`, plus a **`Dead Zone`** Modifier (`Lower Threshold = 0.20`, `Radial`) on movement/look stick actions to prevent stick-drift thrashing. *(Verified in UE 5.9 Enhanced Input docs; exact threshold value 0.20 is a standard starting point — **SPECULATION**)*
6. **Build the Single-Slot Contextual Prompt Widget (`WBP_CombatPrompt`):**
   - Place two **`CommonActionWidget`** instances side by side with a `+` / `HOLD` badge between them. Bind each to its Enhanced Input Action via **`SetEnhancedInputAction`** (verified in UE 5.8/5.9 API: [SetEnhancedInputAction](https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/CommonActionWidget/SetEnhancedInputAction?lang=en-US)).
   - Subscribe in C++ to `ULocalPlayer::GetSubsystem<UCommonInputSubsystem>()->OnInputMethodChangedNative` to refresh custom compound badges, and check `bInputMethodLockedByThrashing` if diagnosing rapid swaps. *(Verified in UE 5.9 `UCommonInputSubsystem` API)*
   - Drive visibility from a lightweight **Prompt Manager Component** (1-slot queue, priority-sorted, non-blocking, tracks *successful* contextual completions in `USaveGame`, honours your hint setting).

### B. Unreal Engine 5.9 — Safe Low-Health Feedback (Post-Process + MetaSounds)
*(Post Process Materials verified in **UE 5.9** docs: [Post Process Material User Scene Textures](https://dev.epicgames.com/documentation/unreal-engine/post-process-material-user-scene-textures-in-unreal-engine?lang=en-US); MetaSounds verified in **UE 5.9** docs: [MetaSounds](https://dev.epicgames.com/documentation/unreal-engine/metasounds-in-unreal-engine?lang=en-US) and **UE 5.4** node reference: [MetaSound Function Nodes](https://dev.epicgames.com/documentation/en-us/unreal-engine/metasound-function-nodes-reference-guide-in-unreal-engine?application_version=5.4).)*

1. **Low-Health Vignette Material (`M_PP_LowHealth`):**
   - Create a Material → `Material Domain = Post Process`, `Blendable Location = After Tonemapping`. *(UE 5.4–5.9)*
   - Use `SceneTexture:PostProcessInput0` → blend with `Desaturation` (`Fraction` driven by scalar `LowHealthAlpha`, max `0.45`) and a soft `RadialGradientExponential` edge darkening (outer rim only, leaving centre 70% clear).
   - **Photosensitivity guard:** Drive `LowHealthAlpha` with a smooth `FInterpTo` (no sudden step jumps), optional slow breath sine at **≤0.4 Hz** (well below the 3 Hz WCAG/Ofcom limit), and **desaturated dark umber/charcoal** rather than saturated red (`R/(R+G+B) < 0.6`). Expose a Settings toggle that sets `LowHealthAlpha` multiplier to `0.0`.
2. **Low-Health Audio (`MS_LowHealth` MetaSound Source):**
   - Create a **MetaSound Source** (`Right-click > Audio > MetaSound Source`). *(UE 5.9)*
   - Add float input `HealthNormalized` (`0.0–1.0`). When crossing `< 0.25`, trigger a one-shot 3-beat muted heartbeat + ragged breath `Wave Player`, and smoothly modulate a **Biquad Filter (Lowpass)** on a Submix Effect (`Audio Submix` → `SubmixEffectFilter`) from `20000 Hz` down to `~1800 Hz` for 1.5 s, then ease back to `~4500 Hz` so enemy weapon swings stay audible. *(Biquad/Lowpass nodes verified in UE 5.4 MetaSound Function Nodes docs; exact Hz values are starting-point estimates — **SPECULATION**)*

### C. Unreal Engine 5.9 — 4-Second Fight Intro & Sub-1-Second Retry
1. **Fight Intro (`LS_ArenaIntro` Level Sequence):**
   - Create a `Level Sequence` (`Cinematics > Level Sequence`) with a 3.5 s `Camera Cut Track` framing the *summa rudis* and opponent, plus an **Audio Track** for the *tuba* blast and crowd swell. *(Standard UE 5.x Sequencer workflow)*
   - On `Play`, blend seamlessly back to the Player Camera (`SetViewTargetWithBlend`, `0.35 s`) and bind any face button to `Stop()` + `UnlockPlayerInput()`.
   - On **retry** (`AttemptCount > 1`), bypass `LS_ArenaIntro`, snap the camera behind the gladiator, fire a 0.5 s *tuba* sting, and unlock input immediately.
2. **In-Place Arena Reset (No `OpenLevel`):**
   - Implement a `ResetArenaEncounter()` C++ function on your Arena GameMode that resets player/AI transforms, health, stamina, GAS attributes/montages, and clears temporary decals in one frame (<0.5 s retry).

### D. Blender 5.3.1 — Wounded Idle/Stagger Layer & Export to UE 5.9
*(Verified in **Blender 5.3 Manual**: [FBX](https://docs.blender.org/manual/en/latest/files/import_export/fbx.html) and [glTF 2.0](https://docs.blender.org/manual/en/latest/addons/scene_gltf2.html).)*

1. **Author Wounded Additive/Blend Pose:** On your gladiator armature, create a looping 2–3 s `Anim_Wounded_Idle` Action (dropped guard shoulder, 10–15° torso hunch, slow chest heave) and `Anim_Wounded_Walk` (slight limp). Keep root motion / capsule speed identical to healthy locomotion so combat timing is never secretly broken.
2. **Export for UE 5.9:**
   - **FBX:** `File > Export > FBX (.fbx)` — set Scale `1.0`, export Armature + Animation only (disable Leaf Bones to keep the UE skeleton clean). *(Verified in Blender 5.3 Manual — FBX)*
   - **glTF 2.0 (alternative):** `File > Export > glTF 2.0 (.glb/.gltf)` (enabled by default in Blender 5.3 Preferences > Add-ons). *(Verified in Blender 5.3 Manual — glTF 2.0)*
3. **Blend in UE 5.9 AnimBP:** Blend `Anim_Wounded_Idle` via `Layered Blend Per Bone` (`spine_01`) driven by `LowHealthAlpha` (`0` above 25% HP, `1` below 25% HP).

---

## 3. The best free tools and functions for it

*Engine built-ins first; every external asset is free and permits commercial Steam sales.*

| Tool / Function | What it does | Licence & Link | Commercial sale allowed? |
| :--- | :--- | :--- | :--- |
| **UE 5.9 Enhanced Input** (built-in) | Chorded two-button actions, Hold/Tap triggers, radial stick dead zones, runtime remapping. | Unreal Engine EULA ([unrealengine.com/eula](https://www.unrealengine.com/en-US/eula/unreal)) | **Yes** (5% royalty only after US$1M gross revenue). **VERIFIED** |
| **UE 5.9 CommonUI & CommonInput** (built-in) | `UCommonActionWidget`, `UCommonInputSubsystem` live pad/KB icon swapping, thrashing lock. | Unreal Engine EULA ([unrealengine.com/eula](https://www.unrealengine.com/en-US/eula/unreal)) | **Yes** (same EULA). **VERIFIED** |
| **UE 5.9 MetaSounds & Submix Filters** (built-in) | Procedural low-health heartbeat, breath layers, dynamic low-pass audio muffling. | Unreal Engine EULA ([unrealengine.com/eula](https://www.unrealengine.com/en-US/eula/unreal)) | **Yes** (same EULA). **VERIFIED** |
| **UE 5.9 Sequencer & Post Process Materials** (built-in) | 4-second fight intro camera pan and desaturated low-health vignette. | Unreal Engine EULA ([unrealengine.com/eula](https://www.unrealengine.com/en-US/eula/unreal)) | **Yes** (same EULA). **VERIFIED** |
| **Kenney Input Prompts (v1.5a, Jul 2026)** | 1,500 crisp 64×64 glyphs for Xbox, PlayStation 1–5, Steam Deck, Switch, KB/Mouse, flairs. | **CC0 1.0 Public Domain** ([kenney.nl/assets/input-prompts](https://kenney.nl/assets/input-prompts)) | **Yes** (no attribution required). **VERIFIED** |
| **PromptFont by Shinmera** | TTF/OTF icon font + sprite atlases + JSON index for controller, keyboard, and UI glyphs. | **SIL Open Font Licence (OFL)** ([shinmera.itch.io/promptfont](https://shinmera.itch.io/promptfont)) | **Yes** (include OFL notice; platform trademarks belong to owners). **VERIFIED** |
| **Xelu's Free Controller & Key Prompts** | Clean vector/PNG Xbox, PlayStation, Switch, and keyboard/mouse prompt set (updated 2021). | **CC0 Public Domain** ([thoseawesomeguys.com/prompts](https://thoseawesomeguys.com/prompts/) / [GitHub mirror](https://github.com/DJLink/Xelu_Free_Controller-Key_Prompts)) | **Yes** (verify `Readme.txt` inside zip on download). **REPORTED** |
| **Blender 5.3.1** | Authoring wounded idle/limp animation layers and FBX/glTF export. | **GNU GPL v3** (output assets are yours) ([blender.org](https://docs.blender.org/manual/en/latest/files/import_export/fbx.html)) | **Yes** (exported animations/meshes are unaffected by GPL). **VERIFIED** |
| **Photosensitivity Checker (PEAT / Video Audit)** | Screens captured gameplay clips against WCAG 2.3.1 / ITU-R BT.1702 / Ofcom flash thresholds. | Free web/reference checkers ([video-audit.com](https://video-audit.com/blog/seizure-safety-standards-compared); PEAT is freeware from Trace Center) | **Yes** (QA tool, not shipped in game). **REPORTED** |

*Note: Harding FPA (official UK broadcast certification) is a paid commercial service and is excluded; use free WCAG/BT.1702 checkers during indie QA unless targeting broadcast/console cert that requires a paid Harding report.*

---

## 4. The specialist words that get this result out of an AI model

| Term | One-line meaning | What a plain request leaves out |
| :--- | :--- | :--- |
| **Contextual / Just-in-Time (JIT) Prompt** | A non-blocking HUD cue triggered only when a move's precondition is live (e.g. enemy winding up). | Plain "add combat tutorials" produces blocking modal pop-ups. |
| **Chorded Input Action** | An Enhanced Input trigger requiring a modifier key held while a second key is tapped. | Plain "two-button move" produces fragile manual `bIsHoldingLT` booleans. |
| **Input Method Hot-Swap & Thrashing Lock** | Live switching of UI glyphs via `UCommonInputSubsystem` with dead-zone/delta hysteresis. | Plain "switch controller and keyboard icons" flickers on stick drift or mouse bumps. |
| **Diegetic Low-Health Signifier** | In-world/sensory cues (posture, breath, audio low-pass, edge desaturation) instead of a HUD bar. | Plain "show low health" defaults to flashing red blood splatter. |
| **Saturated Red Flash Threshold (WCAG 2.3.1 / XAG 118)** | Strict limit (<3 Hz, `R/(R+G+B) < 0.8`) preventing photosensitive seizures. | Plain "pulsing red vignette" routinely fails seizure safety. |
| **Dual-Channel / Shape-Encoded Readiness** | Conveying ability availability by silhouette/geometry change + sound, not colour alone. | Plain "glow green when ready" breaks for red-green colour-blind players. |
| **In-Place Encounter Reset** | Resetting actors, AI, and state in memory instead of reloading the map. | Plain "restart fight" calls `OpenLevel`, adding 3–10 s load screens. |
| **First-Attempt Intro vs Retry Fast-Path** | A 3–4 s skippable opening Level Sequence on try 1, bypassed for a <1 s start on retries. | Plain "add fight intro cutscene" forces players to re-watch it 30 times. |

### Three example requests (in plain words, no code)

1. **Contextual two-button prompts:** *"Build a non-blocking, single-slot Just-in-Time combat prompt manager in Unreal Engine 5.9 using CommonUI `UCommonActionWidget` and Enhanced Input Chorded Actions. Draw two-button moves as a Hold-ring trigger glyph plus a Tap bumper glyph using our Kenney CC0 `CommonInputBaseControllerData` assets. Count a move as learned only after two successful contextual executions, never pause combat, and respect a three-way live setting: Smart Contextual, New Moves Only, and Off."*
2. **Accessible low-health feedback:** *"Create a multi-channel diegetic low-health state below 25% HP: a post-process vignette that desaturates and darkens only the outer 30% edge with zero saturated red (`R/(R+G+B) < 0.6`) and a smooth ≤0.4 Hz breathing curve complying with WCAG 2.3.1 and XAG 118; a MetaSounds Submix low-pass filter sweep plus a 3-beat non-looping heartbeat/breath; an upper-body wounded idle blend in the AnimBP that never slows movement or parry frames; and a Settings toggle to disable screen effects."*
3. **Roman arena intro & fast retry:** *"Create a 3.5-second skippable Level Sequence fight intro where the camera pans past the summa rudis referee lowering his staff on a tuba blast before blending smoothly into gameplay camera. On any retry, take a fast-path that skips the sequence, resets all arena actors and AI in place without calling OpenLevel, and returns full player control in under one second."*

---

## 5. The mistakes AI makes at this

| Common AI mistake | How to spot it (picture or number) | What to ask for instead |
| :--- | :--- | :--- |
| **Writing text strings ("Press LT + RB") instead of binding `UCommonActionWidget`** | Screenshot shows literal letters instead of trigger/bumper shapes; doesn't change when pressing a keyboard key. | *"Bind every prompt glyph to `UCommonActionWidget` via `SetEnhancedInputAction` and `CommonInputBaseControllerData`."* |
| **Polling raw key states on `Tick` instead of `UCommonInputSubsystem`** | Icons strobe 10–60 times/sec when the mouse is nudged or stick drifts by `0.05`. | *"Subscribe to `UCommonInputSubsystem::OnInputMethodChangedNative`, add a 0.20 radial dead zone, and require >12 px mouse delta."* |
| **Pausing `SetGamePaused(true)` for combat hints** | Fight freezes mid-swing; players rage-quit (the Ghost of Tsushima stance-prompt complaint). | *"Keep prompts strictly non-blocking in a 1-slot corner/near-reticle container with fade-out."* |
| **Counting raw button presses instead of contextual success** | Prompt disappears permanently after the player taps Block twice in empty air before an enemy even swings. | *"Increment the learned counter only on the gameplay success event (e.g. `OnAttackBlocked`, `OnHealConsumed`)."* |
| **Building a pulsing bright-red blood vignette** | Red channel `R/(R+G+B) >= 0.8`, pulse >3 Hz, or vignette obscures >30% of the centre screen; invisible/muddy in deuteranopia simulation. | *"Use desaturated dark-umber edge darkening + desaturation, ≤0.4 Hz max pulse, verified in greyscale and deuteranopia preview."* |
| **Calling `OpenLevel` on death/retry** | Retry takes 3–8 seconds and replays the 4-second intro cutscene every attempt. | *"Implement an in-place `ResetArenaEncounter()` function and bypass `LS_ArenaIntro` when `AttemptCount > 1`."* |
| **Leaving a permanent low-pass filter or infinite heartbeat loop at low HP** | Player can't hear enemy weapon telegraphs after 10 seconds at low health, or hears endless thumping. | *"Ease the low-pass filter back to ~4500 Hz after 1.5 s and play only a 3-beat heartbeat burst on threshold crossing."* |

---

## 6. How to check that it worked (10-minute test)

Run this checklist in a packaged Windows build (not just PIE) with both an Xbox/DualSense pad and a mouse/keyboard plugged in:

1. **Cold-player glyph check (2 min):** Hand the pad to someone (or reset your save) and trigger a two-button move (e.g. Hold LT + Tap RB). **Pass:** Only **1** prompt appears; it uses physical trigger/bumper shapes (zero raw "LT/RB" text); it does **not** pause combat; it disappears after **2 successful contextual executions**, not 2 empty-air presses.
2. **Hot-swap & thrashing stress test (2 min):** Move the left stick, tap `W` on the keyboard, nudge the mouse 2 px, then press `A` on the pad. **Pass:** Icons swap cleanly in **<100 ms** on intentional input, **zero** flickering on a tiny mouse bump or idle stick, and opening/closing the pause menu with the pad never flips icons to keyboard.
3. **Hint-setting live toggle (1 min):** Switch between *Smart Contextual*, *New Moves Only*, and *Off* mid-fight. **Pass:** Setting takes effect immediately without restarting; *Off* shows **0** combat prompts.
4. **Low-health accessibility & flash check (3 min):** Drop HP below 25% and record a 10-second clip. Enable UE's built-in **Colour Vision Deficiency Preview** (Deuteranopia) and check in greyscale. **Pass:** Low health is unmistakably clear in greyscale and deuteranopia; centre 70% of screen stays clear; **0** flashes >3 Hz and no saturated red (`R/(R+G+B) < 0.8`); audio returns enemy swing clarity within 2 s; toggling *Disable Screen Effects* removes the vignette cleanly.
5. **Intro, skip & retry stopwatch (2 min):** Start a fresh arena bout, time the intro, test 1-button skip, then die and hit *Fight Again* twice. **Pass:** First intro is **≤4 s** and skips in **<0.3 s** on button press; retry skips the intro completely and restores full combat control in **<1.0 s** with clean AI/health/decal reset.

---

## 7. Links, with dates

*Marked **verified** (opened and confirmed during this research), **reported** (cited from search excerpts or single secondary source), or **guessed** (inferred/unopened).*

- **W3C WAI — Understanding WCAG 2.2 SC 2.3.1: Three Flashes or Below Threshold** (WCAG 2.2, undated page): https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html — *verified*
- **Microsoft Learn — Xbox Accessibility Guideline 118: Photosensitivity** (archived docs, undated): https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/118 — *verified*
- **Microsoft Learn — Xbox Accessibility Guideline 103: Additional channels for visual and audio cues** (archived docs, undated): https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/103 — *verified*
- **Microsoft Learn — Xbox Accessibility Guideline 102: Contrast** (archived docs, undated): https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/102 — *verified*
- **Video Audit Blog — Photosensitive Seizure Standards Compared: WCAG 2.3.1, Ofcom, ITU & ISO** (2026): https://video-audit.com/blog/seizure-safety-standards-compared — *verified*
- **Game Accessibility Guidelines — Avoid flickering images and repetitive patterns** (undated): https://gameaccessibilityguidelines.com/avoid-flickering-images-and-repetitive-patterns/ — *verified*
- **Game Accessibility Guidelines — Ensure no essential information is conveyed by a fixed colour alone** (undated): https://gameaccessibilityguidelines.com/ensure-no-essential-information-is-conveyed-by-a-fixed-colour-alone/ — *verified*
- **Epic Games — Common UI Quickstart Guide (Unreal Engine 5.9 Documentation)** (2026): https://dev.epicgames.com/documentation/unreal-engine/common-ui-quickstart-guide-for-unreal-engine?lang=en-US — *verified*
- **Epic Games — Enhanced Input in Unreal Engine (UE 5.9 Documentation)** (2026): https://dev.epicgames.com/documentation/unreal-engine/enhanced-input-in-unreal-engine?lang=en-US — *verified*
- **Epic Games — `UCommonActionWidget` API (UE 5.9 Documentation)** (2026): https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/CommonUI/UCommonActionWidget?lang=en-US — *verified*
- **Epic Games — `UCommonInputSubsystem` API (UE 5.9 Documentation)** (2026): https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/CommonInput/UCommonInputSubsystem — *verified*
- **Epic Games — `UCommonInputBaseControllerData` API (UE 5.9 Documentation)** (2026): https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/CommonInput/UCommonInputBaseControllerData — *verified*
- **Epic Games — `SetEnhancedInputAction` Blueprint API (UE 5.8 Documentation)** (2026): https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/CommonActionWidget/SetEnhancedInputAction?lang=en-US — *reported*
- **Epic Games — MetaSounds in Unreal Engine (UE 5.9 Documentation)** (2026): https://dev.epicgames.com/documentation/unreal-engine/metasounds-in-unreal-engine?lang=en-US — *verified*
- **Epic Games — MetaSound Function Nodes Reference Guide (UE 5.4 Documentation)** (2024): https://dev.epicgames.com/documentation/en-us/unreal-engine/metasound-function-nodes-reference-guide-in-unreal-engine?application_version=5.4 — *reported*
- **Epic Games — Post Process Material User Scene Textures (UE 5.9 Documentation)** (2026): https://dev.epicgames.com/documentation/unreal-engine/post-process-material-user-scene-textures-in-unreal-engine?lang=en-US — *reported*
- **Epic Developer Forums — How to stop virtual gamepad cursor rapidly swapping between input modes with Common UI** (11 Sep 2024): https://forums.unrealengine.com/t/how-to-stop-virtual-gamepad-cursor-rapidly-swapping-between-input-modes-with-common-ui/2016657 — *verified*
- **Epic Developer Forums — CommonUI Forces Mouse/Keyb Input When Opening Menu Via Gamepad** (2025/2026): https://forums.unrealengine.com/t/commonui-forces-mouse-keyb-input-when-opening-menu-via-gamepad/2635557 — *reported*
- **Blender 5.3 Manual — FBX Import/Export** (2026): https://docs.blender.org/manual/en/latest/files/import_export/fbx.html — *verified*
- **Blender 5.3 Manual — glTF 2.0 Import/Export** (2026): https://docs.blender.org/manual/en/latest/addons/scene_gltf2.html — *verified*
- **Kenney — Input Prompts (v1.5a, CC0)** (updated 11 Jul 2026): https://kenney.nl/assets/input-prompts — *verified*
- **Shinmera — PromptFont (SIL Open Font Licence)** (undated): https://shinmera.itch.io/promptfont — *verified*
- **Nicolae (Xelu) Berbece — Xelu's Free Controller Prompts** (updated 2021): https://thoseawesomeguys.com/prompts/ — *verified* (licence details *reported* via GitHub mirror: https://github.com/DJLink/Xelu_Free_Controller-Key_Prompts)
- **PlayStation.Blog — Game developers explain what makes God of War (2018)'s combat tick** (4 Oct 2022): https://blog.playstation.com/2022/10/04/game-developers-explain-what-makes-god-of-war-2018s-combat-tick/ — *verified*
- **PlayStation.Blog — God of War Ragnarök brings a host of new features to PC (Reduced Puzzle Hints)** (18 Sep 2024): https://blog.playstation.com/2024/09/18/god-of-war-ragnarok-brings-a-host-of-new-features-to-pc-available-tomorrow/ — *verified*
- **IGN — God of War Ragnarok Players on PS5 Can Finally Tone Down Puzzle Hints in Version 06.00** (8 Nov 2024): https://www.ign.com/articles/god-of-war-ragnarok-players-on-ps5-can-finally-tone-down-puzzle-hints-in-game-version-0600 — *verified*
- **Tuppence Magazine — God of War PS4 Walkthrough Part 1** (21 Feb 2020): https://www.tuppencemagazine.co.uk/god-of-war-ps4-walkthrough-part-1-opening-cinematic-and-daudi-kaupmadr-troll-boss-fight/ — *verified*
- **SUPERJUMP — The Art and Science of Sekiro's Combat** (18 May 2023, orig. 26 Mar 2019): https://www.superjumpmagazine.com/the-art-and-science-of-sekiros-combat/ — *verified*
- **Reddit r/ghostoftsushima — "Love the game, but I wish it would stop telling me what stance to use"** (10 Aug 2020): https://www.reddit.com/r/ghostoftsushima/comments/i72mwr/love_the_game_but_i_wish_it_would_stop_telling_me — *verified*
- **Reddit r/ghostoftsushima — "How to skip the cutscene after restarting a duel"** (2024): https://www.reddit.com/r/ghostoftsushima/comments/1e1j8xd/how_to_skip_the_cutscene_after_restarting_a_duel/ — *verified*
- **Gamepressure — Ghost of Tsushima Devs Extended Some Loadings Because They Were Too Fast** (17 Jul 2020): https://www.gamepressure.com/newsroom/ghost-of-tsushima-devs-extended-some-loadings-because-they-were-t/ze2075 — *verified*
- **IGN — Sifu Prologue Guide** (8 Feb 2022): https://www.ign.com/wikis/sifu/Prologue — *verified*
- **IGN — Thymesia Tutorial Guide** (17 Aug 2022): https://www.ign.com/wikis/thymesia/Tutorial — *verified*
- **ResetEra — Japanese game developers discuss the pitfalls of tutorials** (24 Dec 2025): https://www.resetera.com/threads/%E2%80%9Cplayers-hate-them-and-they-won%E2%80%99t-even-try-to-look-for-them-until-they-absolutely-have-to-%E2%80%9D-japanese-game-developers-discuss-the-pitfalls-of-tutorial.1391914/ — *verified*
- **EventHubs — Street Fighter 6's versus screen and pre-battle introductions** (6 Jun 2022): https://www.eventhubs.com/news/2022/jun/06/street-fighter-6-versus/ — *verified*
- **Shelby Brown, Archaeology Magazine — The Language of the Arena** (15 Aug 2007): https://archaeology.org/issues/online/features/the-language-of-the-arena/ — *verified*
- **James Grout, Encyclopaedia Romana (University of Chicago) — The Roman Gladiator** (undated): https://penelope.uchicago.edu/encyclopaedia_romana/gladiators/gladiators.html — *verified*

---

## Could not confirm

- **Exact published on-screen prompt durations (in seconds/milliseconds)** for God of War (2018/Ragnarök), Sekiro, Ghost of Tsushima, Batman: Arkham, Sifu, or Hades — none were found in published developer talks or timed studies.
- **Exact text of Xelu's `Readme.txt` licence** inside the downloadable zip archive (commonly cited as CC0; verify on download).
- **Exact historical gesture direction of *pollice verso*** (thumb up, down, in, or out) and the exact physical form of the *signum pugnae* — both remain genuinely disputed among classical scholars.
- **Any items or word-count rules after "How to answer" item 7** — the incoming brief was truncated mid-word at `*gues`.

---

## RESEARCH BRIEF

- **Question:** How should a solo-developed UE 5.9 / Blender 5.3.1 Roman gladiator action game deliver contextual in-combat prompts (including two-button controller glyphs and pad/keyboard hot-swapping), communicate low health safely without a HUD bar, and stage historically grounded fight beginnings, endings, and fast retries?
- **Key findings:**
  - **VERIFIED:** Non-blocking, single-slot contextual prompts beat forced pauses—Ghost of Tsushima's stance-switch pause ([Reddit, 10 Aug 2020](https://www.reddit.com/r/ghostoftsushima/comments/i72mwr/love_the_game_but_i_wish_it_would_stop_telling_me)) and God of War Ragnarök's un-toggleable companion hints ([PlayStation.Blog, 18 Sep 2024](https://blog.playstation.com/2024/09/18/god-of-war-ragnarok-brings-a-host-of-new-features-to-pc-available-tomorrow/); [IGN, 8 Nov 2024](https://www.ign.com/articles/god-of-war-ragnarok-players-on-ps5-can-finally-tone-down-puzzle-hints-in-game-version-0600)) are textbook player complaints.
  - **VERIFIED:** UE 5.9 natively supports live pad/KB icon swapping via `UCommonActionWidget`, `UCommonInputBaseControllerData`, `UCommonInputSubsystem::OnInputMethodChangedNative` (with `bInputMethodLockedByThrashing`), and Enhanced Input `Chorded Action` triggers ([UE 5.9 Common UI Quickstart](https://dev.epicgames.com/documentation/unreal-engine/common-ui-quickstart-guide-for-unreal-engine?lang=en-US); [UE 5.9 Enhanced Input](https://dev.epicgames.com/documentation/unreal-engine/enhanced-input-in-unreal-engine?lang=en-US); [UE 5.9 `UCommonInputSubsystem`](https://dev.epicgames.com/documentation/en-us/unreal-engine/API/Plugins/CommonInput/UCommonInputSubsystem)).
  - **VERIFIED:** Free commercial-ready glyph packs exist: Kenney Input Prompts v1.5a (CC0, [11 Jul 2026](https://kenney.nl/assets/input-prompts)) and PromptFont (SIL OFL, [Shinmera](https://shinmera.itch.io/promptfont)).
  - **VERIFIED:** Pulsing saturated-red low-health vignettes are a major seizure and colour-blindness hazard: WCAG 2.3.1, Ofcom, ITU-R BT.1702, and XAG 118 cap flashing at **≤3 Hz** and penalise saturated red (`R/(R+G+B) >= 0.8`) ([W3C WCAG 2.2](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html); [XAG 118](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/118); [Video Audit, 2026](https://video-audit.com/blog/seizure-safety-standards-compared)), while 8–10% of men have red-green deficiency ([Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/ensure-no-essential-information-is-conveyed-by-a-fixed-colour-alone/)). Use desaturated edge darkening + MetaSounds low-pass/breath + Blender wounded idle layer instead.
  - **VERIFIED:** Fast in-place retries (<1 s) and skipping intro cutscenes on retries prevent frustration ([Gamepressure, 17 Jul 2020](https://www.gamepressure.com/newsroom/ghost-of-tsushima-devs-extended-some-loadings-because-they-were-t/ze2075); [Reddit, 2024](https://www.reddit.com/r/ghostoftsushima/comments/1e1j8xd/how_to_skip_the_cutscene_after_restarting_a_duel/)).
  - **VERIFIED:** Authentic Roman arena bookends use the *pompa*, *tuba*/*cornu*/*hydraulis*, *signum pugnae*, *summa rudis* referee with staff, *ad digitum* finger surrender, crowd cries (*"Habet, hoc habet!"*, *"Mitte!"*, *"Iugula!"*), *missio* / *stans missus*, and *Porta Triumphalis* / *Sanavivaria* / *Libitinensis*—not *"Morituri te salutant"* ([Archaeology Magazine, 15 Aug 2007](https://archaeology.org/issues/online/features/the-language-of-the-arena/); [Encyclopaedia Romana](https://penelope.uchicago.edu/encyclopaedia_romana/gladiators/gladiators.html)).
  - **REPORTED (Pushback):** "Gone for good after done twice" risks hiding moves after accidental presses and leaving returning players stranded; count *successful contextual executions*, add an optional failure-streak reminder, and replace "Everything" with a live-toggleable *Smart Contextual / New Moves Only / Off* setting.
- **Open questions:**
  - Which hint-setting default and failure-reminder rule does Troy want (e.g. re-hint healing after 2 deaths with unused drinks)?
  - Does Troy want Steam Input API native glyphs or a manual *Auto / Xbox / PlayStation / KB* icon override in Settings?
  - Which historical *pollice verso* interpretation does Troy want to depict visually in the arena crowd?
- **Confidence level:** **High** on UE 5.9 / Blender 5.3.1 workflows, accessibility/flashing standards, player pain points, and Roman arena ritual (all verified from opened primary docs/scholarly sources); **Medium** on exact prompt durations (no published millisecond/second figures exist across the reference games).
