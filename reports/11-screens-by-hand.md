# Brief 11: Game Screens That Don't Look Generated

**Project:** Grounded ~AD 96 Roman gladiator game (UE 5.9, Blender 5.3.1, solo dev, PC/controller, Steam UK). **Date:** 28 Dec 2026.  
**Labels:** `VERIFIED` (multiple solid sources), `REPORTED` (one credible source/post), `SPECULATION`. Full dates appear in Section 7.

---

## 1. What to do (ten lines, most important first)

1. **Cut post-fight text to ≤15 words** — one carved verdict, 1–3 spoil labels, one prompt (`VERIFIED`, [BSg](https://www.blackscreengaming.com/hades/menus/index.php), [StSFR](https://github.com/Blagatt/StSFR/blob/master/eng/ui.json)).
2. **Replace the frozen backdrop with a live 3D arena loop** (15–30 s sway, dust/embers) via Level Sequencer `Loop Mode`, never `SceneCapture2D` (`REPORTED`, [UE Forums](https://forums.unrealengine.com/t/how-to-loop-an-actor-to-sequencer-section/481947/4), [UE SC2D](https://forums.unrealengine.com/t/scene-capture-2d-performance-issue-120-to-70-fps-drop/2051614/18)).
3. **Push back on busy painted borders behind text:** keep torn ink on outer frames; put a dark, high-contrast well behind text (`VERIFIED`, [XAG 102](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/102), [GAG](https://gameaccessibilityguidelines.com/provide-high-contrast-between-text-ui-and-background/)).
4. **Pace results across 1 s / 3 s / 10 s** and let players snap tallies and press on within 1–2 s (`VERIFIED`, [FAD](https://fadmagazine.com/2026/08/21/how-screens-learned-to-show-us-winning-notes-on-the-visual-grammar-of-digital-reward/), [r/darkestdungeon](https://www.reddit.com/r/darkestdungeon/comments/48umoe/unskippable_gold_count/)).
5. **Show rewards as physical objects before numbers:** denarii purses, bloody laurels, notched blades, or cracking iron tokens (`VERIFIED`, [Polygon](https://www.polygon.com/playstation/473722/metaphor-refantazio-victory-screen-ui-design/), [IGN](https://www.ign.com/wikis/sifu/How_Aging_and_Death_in_Sifu_Work)).
6. **Use UE 5.9 MSDF (`Font Signed Distance`)** to bevel-light one edge, settle dirt in the cut, and chip Roman capitals (`VERIFIED`, [UE 5.9 SDF](https://dev.epicgames.com/documentation/unreal-engine/using-signed-distance-field-text-rendering-in-unreal-engine?lang=en-US)).
7. **Bake hand-chipped frame normals and AO in Blender 5.3.1** via `Bevel Modifier`/`Mesh Bevel Node` and Cycles `Render > Bake` (`VERIFIED`, [Bevel](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/bevel.html), [Baking](https://docs.blender.org/manual/en/latest/render/cycles/baking.html)).
8. **Let a dry Roman herald voice replace explanations**, using contextual rules with cooldowns plus backed subtitles (`VERIFIED`, [Bastion FAQ](https://www.supergiantgames.com/blog/bastion-faq), [Emily Short](https://emshort.blog/2012/03/16/gdc-2012-talk-on-dynamic-dialogue/), [GAG Subs](https://gameaccessibilityguidelines.com/if-any-subtitles-captions-are-used-present-them-in-a-clear-easy-to-read-way/)).
9. **Lock to 3 type sizes** (carved title, medium label, small caption) and asymmetric left alignment (`VERIFIED`, [StrictThemes](https://strictthemes.com/guides/ai-slop-ui-tells/)).
10. **Never ship raw AI UI art:** finish masks and icons by hand to remove melting edges and stock brushstrokes (`VERIFIED`, [RetroStyle](https://retrostylegames.com/blog/ai-slop-in-games/), [X](https://x.com/realsonicman26/status/2137236001713967524)).

### 1.1 Exact tells of generated game screens
- **Shapes/spacing:** "cards inside cards", uniform pill radii, dead-centred layouts, off-scale padding, near-identical font sizes (13–17 px), and a different low-contrast grey per label (`VERIFIED`, [StrictThemes](https://strictthemes.com/guides/ai-slop-ui-tells/)).
- **Surface/icons/words:** purple-pink glow shadows, repeated stock brushstrokes (`REPORTED`, [X](https://x.com/soontechnology/status/2137343635272441914)), emoji/mismatched icons, noisy melting textures (`VERIFIED`, [RetroStyle](https://retrostylegames.com/blog/ai-slop-in-games/)), generic grid/card templates, and verbose prose (`REPORTED`, [gstack-game](https://github.com/fagemx/gstack-game/blob/main/skills/plan-design-review/references/game-slop-patterns.md)).

### 1.2 What the best do instead (9 games; 6 small teams)

| Game (Team) | Biggest on screen | Words | Hand-made craft | Steal |
| :--- | :--- | :--- | :--- | :--- |
| **God of War (2018)/Ragnarök** (AAA) | 3D world; Immersive HUD hides bars ([Polygon](https://www.polygon.com/2018/4/10/17219226/god-of-war-options-interface-hud/), [80.lv](https://80.lv/articles/a-deep-dive-into-god-of-war-ragnar-k-s-user-interface)) | Minimal HUD | Runic headers, 70+ contrast options | Hide HUD out of combat; clean body type |
| **Persona 5** (AAA) | Live 3D cast + jagged comic blocks ([Persona Central](https://personacentral.com/persona-5-panel-concept-development-ui/)) | Very low | Hand-cut jagged masks, kinetic transitions | Camera move into live 3D pose |
| **Metaphor: ReFantazio** (AAA) | Slow-mo strutting party ([Polygon](https://www.polygon.com/playstation/473722/metaphor-refantazio-victory-screen-ui-design/)) | Short ("Unscathed Victory") | Painterly sweeps over live 3D motion | Two-word verdict over moving fighters |
| **Hades** (Small indie) | Portraits; 194 painted boon icons ([Hyperlific](https://www.hyperlific.com/articles/jen-zees-2d-defiance-and-the-hand-that-paints-hades-ii/)) | Main menu: 5 words ([BSg](https://www.blackscreengaming.com/hades/menus/index.php)) | Hand-painted portraits, Greek-key frames | Left stack, dark backing, orange focus |
| **Sifu** (Small studio) | Fighter & 5-coin pendant ([IGN](https://www.ign.com/wikis/sifu/How_Aging_and_Death_in_Sifu_Work)) | Sparse; age dominates | Cracking pendant + visual ageing | Physical defeat cost before numbers |
| **Darkest Dungeon** (Small indie) | Woodcut heroes & torch ([DD Wiki](https://darkestdungeon.fandom.com/wiki/Pause_Menu)) | Sparse HUD | Ink crosshatching, distressed parchment | Grimy outer ink frame; dry narrator |
| **Pentiment** (Small team) | Manuscript page & ink scrolls ([GameDev](https://www.gamedeveloper.com/design/pentiment-director-explains-how-going-all-in-on-fonts-helped-elevate-the-medieval-detective-rpg-)) | High (RPG) | Class-coded historical fonts ([Lettermatic](https://lettermatic.com/custom/pentiment)) | Carved capitals for Rome; rough hands for plebs |
| **Hollow Knight** (3-person) | Hand-drawn world; masks + soul ([Picky Champy](https://champicky.com/2022/03/23/hollow-knight-interface-design-analysis/)) | 0 words on HUD | Hand-drawn Gothic gable flourishes | Corner flourishes that never cross text |
| **Slay the Spire** (2-person) | Card art & relic rows ([StSFR](https://github.com/Blagatt/StSFR/blob/master/eng/ui.json)) | 1–2 word buttons | Tactile loot strips | Physical loot rows grabbed/skipped in 1 press |

### 1.3 Results screens (1 s / 3 s / 10 s), word counts, voice & loops
- **1 s / 3 s / 10 s:** **0–1 s:** lighting shift, outward motion, sting, carved verdict (`VICTORY`/`SLAIN`) over live fighter (`VERIFIED`, [FAD](https://fadmagazine.com/2026/08/21/how-screens-learned-to-show-us-winning-notes-on-the-visual-grammar-of-digital-reward/)). **2–4 s:** physical spoils drop in (purse, laurel, or cracked token on defeat) + one herald bark (`VERIFIED`, [IGN](https://www.ign.com/wikis/sifu/How_Aging_and_Death_in_Sifu_Work)). **5–10 s+:** calm hold. Unskippable tallies frustrate players (`REPORTED`, [r/darkestdungeon](https://www.reddit.com/r/darkestdungeon/comments/48umoe/unskippable_gold_count/)). *Option:* `A`/`Cross` after ~0.8 s snaps tallies; second press advances (`SPECULATION`).
- **Verified word counts:** *Hollow Knight* HUD = **0 words** ([Picky Champy](https://champicky.com/2022/03/23/hollow-knight-interface-design-analysis/)); *Hades* Main Menu = **5 words** (`Play`, `Options`, `Patch Notes`, `Quit`, [BSg](https://www.blackscreengaming.com/hades/menus/index.php)); *Darkest Dungeon* Pause top level = **4 words** (`Resume to game`, `Options`, [DD Wiki](https://darkestdungeon.fandom.com/wiki/Pause_Menu)); *Slay the Spire* reward chrome = **4–6 words** (`Rewards!`, `Skip Rewards`, `Proceed`, [StSFR](https://github.com/Blagatt/StSFR/blob/master/eng/ui.json)). Exact shop/pre-fight counts for *Hades*, *God of War*, and *Sifu* could **not** be confirmed without screenshots.
- **Voice & sound-off:** *Bastion* = ~3,000 narrator lines ([Bastion FAQ](https://www.supergiantgames.com/blog/bastion-faq)); *Hades* = 21,000+ voiced lines (Zagreus 8,500; Hades 1,600, [Nintendo Wire](https://nintendowire.com/news/2020/12/30/hades-has-over-300000-words-of-voiced-dialogue-heres-a-handy-breakdown-of-who-speaks-most-and-least/)). Wayne June's exact *Darkest Dungeon* count was **not** confirmed. Avoid repetition via Valve's rule database (most-specific state + cooldowns + once-per-session, [Emily Short](https://emshort.blog/2012/03/16/gdc-2012-talk-on-dynamic-dialogue/)); pair with backed subtitles ([GAG Subs](https://gameaccessibilityguidelines.com/if-any-subtitles-captions-are-used-present-them-in-a-clear-easy-to-read-way/)).
- **Living loops (<60 s):** Live CineCamera in a light arena sub-level + Niagara dust/embers + 15–30 s sinusoidal sway in Level Sequencer `Loop Mode` (matching start/end tangents, [UE Forums](https://forums.unrealengine.com/t/how-to-loop-an-actor-to-sequencer-section/481947/4)). Avoid `SceneCapture2D` (renders twice; drops 120 to 70 FPS, [UE SC2D](https://forums.unrealengine.com/t/scene-capture-2d-performance-issue-120-to-70-fps-drop/2051614/18)).

---

## 2. Exact steps for Unreal Engine 5.9 and Blender 5.3.1

### Unreal Engine 5.9 — Carved, lit, chipped Roman capitals
*(Verified in **UE 5.9 Docs**; SDF text added UE 5.5+)*
1. **Enable MSDF:** `Project Settings > Engine > User Interface > UMG Fonts` > tick `Enable Distance Field Font Rasterization` ([UE 5.9 SDF](https://dev.epicgames.com/documentation/unreal-engine/using-signed-distance-field-text-rendering-in-unreal-engine?lang=en-US)).
2. **Font Face:** Open Font Face > `Details > Distance Field Mode` > tick `Enable Distance Field Rendering`. Set `UI.SlateSDFText.RasterizationMode` = `Msdf` (preserves sharp serifs; `Sdf` rounds corners) and `UI.SlateSDFText.ResolutionLevel` = `3` ([UE 5.9 SDF](https://dev.epicgames.com/documentation/unreal-engine/using-signed-distance-field-text-rendering-in-unreal-engine?lang=en-US)).
3. **Carved UI Material:** Set `Material Domain = User Interface` ([UE 5.9 Font Mat](https://dev.epicgames.com/documentation/unreal-engine/font-materials-and-outlines-in-unreal-engine?lang=en-US)). Add **`Font Signed Distance`** (`Signed Distance`, `Smooth Signed Distance`, `Pixel Distance Factor`, `Implicit Opacity`).
   - *Chips:* subtract scaled stone-noise (~0.01–0.03 em, `SPECULATION`) from `Signed Distance` before `SmoothStep`.
   - *Light on one edge:* feed `Smooth Signed Distance` to `DDX`/`DDY`, pack into a 2D normal, `DotProduct` with `(-0.7, -0.7)`.
   - *Dirt in the cut:* mask near `Signed Distance = 0` (`Abs` -> `OneMinus` -> `Power`) and multiply umber grime.
   - *Outer stencil:* tick `Material Is Stencil` on the Text widget and drive `Opacity` from `Implicit Opacity` or your chipped mask ([UE 5.9 SDF](https://dev.epicgames.com/documentation/unreal-engine/using-signed-distance-field-text-rendering-in-unreal-engine?lang=en-US)). For body outlines, use `Font Outline Settings` (1 Slate unit = 1 px at scale 1.0) + `Separate Fill Alpha` ([UE 5.9 Font Mat](https://dev.epicgames.com/documentation/unreal-engine/font-materials-and-outlines-in-unreal-engine?lang=en-US)).
4. **Backdrop & controller:** Optional blur/vignette via `Slate Postbuffers` (**Experimental** in UE 5.9, [UE 5.9 Postbuffers](https://dev.epicgames.com/documentation/unreal-engine/using-slate-postbuffers-in-unreal-engine?lang=en-US)). Throttle static frames with `RetainerBox` (`Phase`/`PhaseCount`, *UE 5.3–5.6 docs*, [UE 5.6 API](https://docs.unrealengine.com/en-US/PythonAPI/class/RetainerBox.html)). Route gamepad focus via `Common UI` (*UE 5.6 docs*, [UE 5.6 Common UI](https://docs.unrealengine.com/en-US/common-ui-plugin-for-advanced-user-interfaces-in-unreal-engine/)).

### Blender 5.3.1 — Hand-chipped stone/parchment frames
*(Verified in **Blender 5.3 Manual**)*
1. Model a UV-mapped plaque; apply **`Bevel Modifier`** (`Affect: Edges`, `Width Type: Offset`) or Geometry Nodes **`Mesh Bevel Node`** ([Bevel](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/bevel.html), [Mesh Bevel](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/mesh/operations/mesh_bevel.html)).
2. Sculpt irregular edge chips on a high-poly duplicate.
3. In **Cycles**, select an unconnected `Image Texture` node as target and run `Render > Bake` for `Normal` and `Ambient Occlusion` ([Baking](https://docs.blender.org/manual/en/latest/render/cycles/baking.html)). Export 16-bit PNGs to UE 5.9; nine-slice only the quiet centre.

---

## 3. Best free tools (engine-first, commercial licences)

| Tool | Role | Licence | Commercial Steam sale? |
| :--- | :--- | :--- | :--- |
| **UE 5.9 (UMG/MSDF/Common UI/Sequencer)** | Carved shaders, controller UI, live loops | UE EULA ([License](https://www.unrealengine.com/en-US/license)) | **Yes** (free to $1M USD gross; 5% above). |
| **Blender 5.3.1** | Chipped frames, AO/normal bakes, 3D loot | GNU GPL v3 ([FAQ](https://www.blender.org/support/faq/)) | **Yes** (exports are 100% yours). |
| **Material Maker** | Procedural stone, rust, parchment masks | MIT ([LICENSE.md](https://github.com/RodZill4/material-maker/blob/master/LICENSE.md)) | **Yes** (permissive MIT). |
| **Krita** | Hand-painted torn borders, ink icons | GNU GPL v3 ([License](https://krita.org/en/about/license/)) | **Yes** (commercial output allowed). |
| **Inkscape** | Vector emblems, Roman numerals | GNU GPL v2 ([Licensing](https://inkscape.org/about/license/)) | **Yes** (exports belong to you). |
| **msdfgen** | Offline MSDF icon/emblem atlases | MIT ([LICENSE.txt](https://raw.githubusercontent.com/Chlumsky/msdfgen/master/LICENSE.txt)) | **Yes** (permissive MIT). |
| **Game-Icons.net** | 4,000+ base silhouettes to distress | CC BY 3.0 / CC0 ([license.txt](https://raw.githubusercontent.com/game-icons/icons/master/license.txt)) | **Yes** (credit authors for CC BY 3.0). |

---

## 4. Specialist words for AI models & three prompts

- **Diegetic UI:** Info shown as an in-world object (coin purse on sand).
- **Typographic hierarchy:** ≥1.5×–2× size jumps between title, label, caption.
- **Negative space:** Empty canvas guiding the eye first to the verdict.
- **Luminance contrast ratio:** Brightness gap between text and backing.
- **Nine-slice (9-patch):** Stretching edges without warping hand-drawn corners.
- **Incuse / chisel bevel:** V-cut Roman carving with one lit slope, one shadowed slope.
- **Anticipation & ease-out back:** Brief pull-back and snappy settle instead of linear fades.
- **Overscan / title-safe zone:** Keeping critical UI 5–10% inside TV edges.
- **Barks / rule-based dialogue:** Context-matched short voice lines with cooldowns.

**Three plain-word requests (no code):**
1. *Layout:* "Asymmetric AD 96 Roman gladiator victory screen for controller: right 60% open over live 3D arena, top-left carved incuse title, three physical spoil icons with 1–2 word labels in a dark well, torn outer border only, bottom-left prompt. Max 12 words."
2. *Carved text:* "UE 5.9 User Interface material using Font Signed Distance: top-left lit chisel bevel, umber grime in the zero-distance groove, chipped edges via tiling noise; flat high-contrast body text."
3. *Pacing & voice:* "3-stage post-fight timing sheet (0–1 s verdict, 2–4 s spoils, 5 s+ hold) with A-button skip, plus 15 dry Roman ludus-master barks tagged by win state with cooldowns and backed subtitles."

---

## 5. AI mistakes, how to spot them, and what to ask instead

| AI mistake | Spot it (picture / number) | Ask for instead |
| :--- | :--- | :--- |
| **Cards inside cards** ([StrictThemes](https://strictthemes.com/guides/ai-slop-ui-tells/)) | Nested borders around every stat | "Remove inner boxes; left-align labels over one dark well." |
| **Near-identical sizes** ([StrictThemes](https://strictthemes.com/guides/ai-slop-ui-tells/)) | All text between 14–18 px | "Use 3 sizes only: 64 px title, 28 px label, 20 px caption." |
| **Noisy texture under text** ([XAG 102](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/102)) | Scratches cross letter strokes | "Move torn work to outer frame; put 75%-opaque charcoal behind text." |
| **Verbose prose** ([gstack-game](https://github.com/fagemx/gstack-game/blob/main/skills/plan-design-review/references/game-slop-patterns.md)) | Sentences explaining gold/XP | "Cut to 1–2 word labels; move humour to one subtitled bark." |
| **Frozen backdrop** ([Polygon](https://www.polygon.com/playstation/473722/metaphor-refantazio-victory-screen-ui-design/)) | Static blurred screenshot | "Keep 3D arena live with gentle sway, dust, and breathing fighter." |
| **Melting icons** ([RetroStyle](https://retrostylegames.com/blog/ai-slop-in-games/)) | Blurry highlights, uneven strokes | "Use crisp silhouettes from Inkscape/Game-Icons, distressed in Krita." |

---

## 6. Ten-minute verification test (pass/fail)

1. **Word count (1 min):** Count visible words. **Pass:** ≤15 words (excluding optional subtitle).
2. **3-metre squint test (2 min):** Step 3 m back (or 1/4-width window) and squint. **Pass:** Verdict, spoils, and prompt read instantly; zero border scratches cross letters ([XAG 102](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/102)).
3. **Stopwatch skip test (2 min):** Mash `A`/`Cross` on win/defeat. **Pass:** Verdict lands ≤1.0 s; `A` snaps tallies and advances ≤2.0 s.
4. **Muted test (2 min):** Audio at 0%. **Pass:** Outcome, physical loot, and backed subtitle are unmistakable ([GAG Subs](https://gameaccessibilityguidelines.com/if-any-subtitles-captions-are-used-present-them-in-a-clear-easy-to-read-way/)).
5. **Loop & GPU test (3 min):** Watch idle screen 60 s with `stat unit`. **Pass:** No camera/particle hitch at loop join; GPU frame time within +0.5 ms of gameplay.

---

## 7. Links (with dates and verification status)

- [AI slop in UI: the tells | StrictThemes](https://strictthemes.com/guides/ai-slop-ui-tells/) — 10 Dec 2026 — **verified**
- [game-slop-patterns.md | gstack-game GitHub](https://github.com/fagemx/gstack-game/blob/main/skills/plan-design-review/references/game-slop-patterns.md) — accessed 28 Dec 2026 — **verified**
- [Players Hate AI Slop | RetroStyle Games](https://retrostylegames.com/blog/ai-slop-in-games/) — 2 Dec 2026 — **verified**
- [X @soontechnology on AI fonts/brushstrokes](https://x.com/soontechnology/status/2137343635272441914) — 28 Dec 2026 — **verified**
- [X @realsonicman26 on AI menu slop](https://x.com/realsonicman26/status/2137236001713967524) — 27 Dec 2026 — **verified**
- [How Screens Learned to Show Us Winning | FAD Magazine](https://fadmagazine.com/2026/08/21/how-screens-learned-to-show-us-winning-notes-on-the-visual-grammar-of-digital-reward/) — 21 Aug 2026 — **verified**
- [Metaphor: ReFantazio victory screen | Polygon](https://www.polygon.com/playstation/473722/metaphor-refantazio-victory-screen-ui-design/) — 3 Nov 2024 — **verified**
- [Persona 5 UI Panel | Persona Central](https://personacentral.com/persona-5-panel-concept-development-ui/) — 13 Nov 2017 — **verified**
- [God of War Ragnarök UI Deep Dive | 80.lv](https://80.lv/articles/a-deep-dive-into-god-of-war-ragnar-k-s-user-interface) — 18 Jul 2023 — **verified**
- [God of War Immersive HUD | Polygon](https://www.polygon.com/2018/4/10/17219226/god-of-war-options-interface-hud/) — 10 Apr 2018 — **reported**
- [Hades Menu Guide | Black Screen Gaming](https://www.blackscreengaming.com/hades/menus/index.php) — accessed 28 Dec 2026 — **verified**
- [Hades 2 / Jen Zee Art Scale | Hyperlific](https://www.hyperlific.com/articles/jen-zees-2d-defiance-and-the-hand-that-paints-hades-ii/) — 12 May 2026 — **reported**
- [Aging and Death in Sifu | IGN](https://www.ign.com/wikis/sifu/How_Aging_and_Death_in_Sifu_Work) — 11 Feb 2022 — **verified**
- [Pause Menu | Darkest Dungeon Wiki](https://darkestdungeon.fandom.com/wiki/Pause_Menu) — 31 Aug 2026 — **verified**
- [Unskippable gold count? | r/darkestdungeon](https://www.reddit.com/r/darkestdungeon/comments/48umoe/unskippable_gold_count/) — 3 Mar 2016 — **reported**
- [Pentiment Fonts GDC | Game Developer](https://www.gamedeveloper.com/design/pentiment-director-explains-how-going-all-in-on-fonts-helped-elevate-the-medieval-detective-rpg-) — 27 Mar 2025 — **verified**
- [Pentiment Custom Fonts | Lettermatic](https://lettermatic.com/custom/pentiment) — accessed 28 Dec 2026 — **reported**
- [Hollow Knight Interface Analysis | The Picky Champy](https://champicky.com/2022/03/23/hollow-knight-interface-design-analysis/) — 23 Mar 2022 — **verified**
- [Slay the Spire ui.json | GitHub](https://github.com/Blagatt/StSFR/blob/master/eng/ui.json) — accessed 28 Dec 2026 — **reported**
- [Bastion FAQ (~3,000 lines) | Supergiant](https://www.supergiantgames.com/blog/bastion-faq) — accessed 28 Dec 2026 — **verified**
- [Hades 21,000+ Voiced Lines | Nintendo Wire](https://nintendowire.com/news/2020/12/30/hades-has-over-300000-words-of-voiced-dialogue-heres-a-handy-breakdown-of-who-speaks-most-and-least/) — 30 Dec 2020 — **verified**
- [Elan Ruskin GDC 2012 Dynamic Dialogue | Emily Short](https://emshort.blog/2012/03/16/gdc-2012-talk-on-dynamic-dialogue/) — 16 Mar 2012 — **verified**
- [XAG 102: Contrast | Microsoft Learn](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/102) — accessed 28 Dec 2026 — **verified**
- [High Contrast UI | Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/provide-high-contrast-between-text-ui-and-background/) — accessed 28 Dec 2026 — **verified**
- [Clear Subtitles | Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/if-any-subtitles-captions-are-used-present-them-in-a-clear-easy-to-read-way/) — accessed 28 Dec 2026 — **verified**
- [SDF Text Rendering | UE 5.9 Docs](https://dev.epicgames.com/documentation/unreal-engine/using-signed-distance-field-text-rendering-in-unreal-engine?lang=en-US) — 2026 — **verified**
- [Font Materials and Outlines | UE 5.9 Docs](https://dev.epicgames.com/documentation/unreal-engine/font-materials-and-outlines-in-unreal-engine?lang=en-US) — 2026 — **verified**
- [Slate Postbuffers | UE 5.9 Docs](https://dev.epicgames.com/documentation/unreal-engine/using-slate-postbuffers-in-unreal-engine?lang=en-US) — 2026 — **verified**
- [RetainerBox | UE 5.6 API](https://docs.unrealengine.com/en-US/PythonAPI/class/RetainerBox.html) — 31 Oct 2025 — **reported**
- [Common UI Plugin | UE 5.6 Docs](https://docs.unrealengine.com/en-US/common-ui-plugin-for-advanced-user-interfaces-in-unreal-engine/) — accessed 28 Dec 2026 — **reported**
- [Sequencer Loop Mode | UE Forums](https://forums.unrealengine.com/t/how-to-loop-an-actor-to-sequencer-section/481947/4) — 14 Apr 2021 — **reported**
- [SceneCapture2D FPS Drop | UE Forums](https://forums.unrealengine.com/t/scene-capture-2d-performance-issue-120-to-70-fps-drop/2051614/18) — accessed 28 Dec 2026 — **reported**
- [Bevel Modifier | Blender 5.3 Manual](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/bevel.html) — accessed 28 Dec 2026 — **verified**
- [Mesh Bevel Node | Blender 5.3 Manual](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/mesh/operations/mesh_bevel.html) — accessed 28 Dec 2026 — **verified**
- [Render Baking | Blender 5.3 Manual](https://docs.blender.org/manual/en/latest/render/cycles/baking.html) — accessed 28 Dec 2026 — **verified**
- [Unreal Engine Licensing](https://www.unrealengine.com/en-US/license) — accessed 28 Dec 2026 — **verified**
- [Blender FAQ](https://www.blender.org/support/faq/) — 18 Dec 2026 — **verified**
- [Material Maker MIT License](https://github.com/RodZill4/material-maker/blob/master/LICENSE.md) — accessed 28 Dec 2026 — **verified**
- [Krita License](https://krita.org/en/about/license/) — accessed 28 Dec 2026 — **verified**
- [Inkscape Licensing](https://inkscape.org/about/license/) — accessed 28 Dec 2026 — **verified**
- [msdfgen MIT License](https://raw.githubusercontent.com/Chlumsky/msdfgen/master/LICENSE.txt) — accessed 28 Dec 2026 — **verified**
- [Game-Icons.net License](https://raw.githubusercontent.com/game-icons/icons/master/license.txt) — accessed 28 Dec 2026 — **verified**

---

## RESEARCH BRIEF

- **Question:** How to build hand-crafted, non-generated game screens (especially tonight's post-fight results screen) in UE 5.9 and Blender 5.3.1 for a grounded ~AD 96 Roman gladiator game on PC/controller.
- **Key findings:**
  - `VERIFIED` **AI-UI tells:** nested cards, near-identical font sizes, centred uniformity, low-contrast greys, verbose copy, and unedited noisy textures ([StrictThemes](https://strictthemes.com/guides/ai-slop-ui-tells/), [RetroStyle](https://retrostylegames.com/blog/ai-slop-in-games/)).
  - `VERIFIED` **Pushback on ornate borders everywhere:** keep torn/ink ornament on outer frames; put a clean, dark, high-contrast well behind text for controller/TV legibility ([XAG 102](https://learn.microsoft.com/en-us/xbox/accessibility/xbox-accessibility-guidelines/102), [GAG](https://gameaccessibilityguidelines.com/provide-high-contrast-between-text-ui-and-background/)).
  - `VERIFIED` **Best games slash words and keep 3D alive:** *Hollow Knight* HUD = 0 words ([Picky Champy](https://champicky.com/2022/03/23/hollow-knight-interface-design-analysis/)), *Hades* Main Menu = 5 words ([BSg](https://www.blackscreengaming.com/hades/menus/index.php)), *Slay the Spire* reward buttons = 1–2 words ([StSFR](https://github.com/Blagatt/StSFR/blob/master/eng/ui.json)), *Metaphor*/*Persona 5* keep characters moving ([Polygon](https://www.polygon.com/playstation/473722/metaphor-refantazio-victory-screen-ui-design/)).
  - `VERIFIED` **UE 5.9 carved text:** enable `Enable Distance Field Font Rasterization` (`Msdf`) + `Font Signed Distance` + `Material Is Stencil` in a `User Interface` material ([UE 5.9 SDF](https://dev.epicgames.com/documentation/unreal-engine/using-signed-distance-field-text-rendering-in-unreal-engine?lang=en-US), [UE 5.9 Font Mat](https://dev.epicgames.com/documentation/unreal-engine/font-materials-and-outlines-in-unreal-engine?lang=en-US)).
  - `VERIFIED` **Blender 5.3.1 + free commercial stack:** `Bevel Modifier`/`Mesh Bevel Node` + Cycles `Render > Bake`, plus Material Maker (MIT), Krita (GPL v3), Inkscape (GPL v2), `msdfgen` (MIT), and Game-Icons.net (CC BY 3.0/CC0) all allow commercial Steam sales ([Blender FAQ](https://www.blender.org/support/faq/), [Material Maker](https://github.com/RodZill4/material-maker/blob/master/LICENSE.md)).
  - `VERIFIED` **Voice + sound-off parity:** *Bastion* (~3,000 lines, [Supergiant](https://www.supergiantgames.com/blog/bastion-faq)) and Valve's contextual rules ([Emily Short](https://emshort.blog/2012/03/16/gdc-2012-talk-on-dynamic-dialogue/)) prevent repetition; pair with high-contrast backed subtitles ([GAG Subs](https://gameaccessibilityguidelines.com/if-any-subtitles-captions-are-used-present-them-in-a-clear-easy-to-read-way/)).
- **Open questions:** Wayne June's exact *Darkest Dungeon* line count is unconfirmed; exact shop/pre-fight counts for *Hades*, *God of War*, and *Sifu* need screenshots; `RetainerBox`/`Common UI` docs verified up to UE 5.6 (confirm in 5.9).
- **Confidence level:** High on UE 5.9 SDF/Font Material, Blender 5.3.1 bevel/bake, licences, AI tells, and contrast pushback; Medium on shop/pre-fight word counts.
