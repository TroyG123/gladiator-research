# Brief 6: ten different people, without a face artist

27 Dec 2026. **VERIFIED** = Epic docs/source (non-engine: several solid sources); **REPORTED** = one source; **GUESS** = inference.

## Version check

- **VERIFIED:** Unreal Engine 5.9 is real and is the current release. It came out on 10 Dec 2026. [S1][S2]
- **VERIFIED, 5.6:** Creator moved into the editor, the parametric body arrived, and the licence moved to the Unreal Engine EULA (any engine). Internet still needed for auto-rigging and textures. [S5][S7]
- **VERIFIED, 5.7 (12 Nov 2025):** Python and Blueprint scripting for almost all Creator editing and assembly. [S8]
- **VERIFIED, 5.8 (11 Jun 2026):** Mesh to MetaHuman now conforms bodies; Collections (crowds) arrived as Experimental; the Python body-conform functions were renamed. [S9][S10]
- **VERIFIED, 5.9:** The Creator changes are bug fixes only, plus Experimental RigLogic on UAF and live agent editing of Collections. [S3]
- **Where 5.9 differs from 5.6–5.8:** for Creator authoring, I found no functional difference. The Python page says "5.8 or later". [S10]

## Pushback / corrections to the brief

1. **"Offline" is only partly true.** Body, face and skin editing runs locally, and Epic says the body mesh is processed "entirely on your device". [S13] But Epic also says MetaHuman "requires an internet connection" for autorigging and texture synthesis. [S14]
2. **The licence is wider than the brief says, with one caveat.** Since 5.6, MetaHumans "can be used with any engine or creative software". They may not be used to train or test AI models. [S7] The old MetaHuman Creator EULA now covers only 5.5 and earlier. [S16]
3. **"Core Data" is a download.** Creator needs the "MetaHuman Creator Core Data" install option (presets, grooms, texture models); if unticked, it is a launcher download. [S17]
4. **Stola:** one source says the stola fell out of use at the start of the 2nd century AD and was by then worn only by elite women. A stola in AD 93–96 is doubtful. [S40]
5. **"Mid-range card":** no Epic figure found for faces per frame at 60 fps.

## Do this (options; Troy decides)

| Area | Candidate setting / function | Label |
|---|---|---|
| Bodies | `get_body_constraints` → `is_active=True`, `target_measurement` → `set_body_constraints` → `commit_body_state`. Globals: Masculine/Feminine, Muscularity, Fat, Height | VERIFIED [S10][S18] |
| Heads | `get_face_model_coefficients` / `set_face_model_coefficients` → `commit_face_state` | VERIFIED [S10] |
| Skin tone | `skin.u` / `skin.v`, then `commit_skin_settings` | VERIFIED [S12][S19] |
| Age | `face_texture_index`, `body_texture_index`; grey hair: groom `Whiteness` | VERIFIED [S19][S20] |
| Hair/beards | Slots Hair, Eyebrows, Eyelashes, Mustache, Beard, Peachfuzz; `try_add_item_from_wardrobe_item` | VERIFIED [S10][S21] |
| Cloud steps | `request_auto_rigging`, `request_texture_sources`: Epic sign-in needed | VERIFIED [S10] |
| Assembly | `build_meta_human`, `OPTIMIZED`, `MEDIUM`/`LOW`; needs rig + downloaded textures | VERIFIED [S10][S22] |
| Head on Manny body | Face mesh as child of body; `Face_AnimBP` `Copy Pose From Mesh` matches bone names | REPORTED [S27] |
| Face cost | Neck correctives off; lower `Facial Animation LOD Threshold`; Min LOD 1 = hair cards | VERIFIED [S25][S26] |
| Blink | 50 ms close, 100–300 ms hold, 100 ms open; 1–8 s gap; ~15% double | REPORTED [S31] |
| Tunic folds | Model big folds, bake small ones; cloth only on heroes, if at all | GUESS |

## Steps

### Q1. How far 5.9 Creator goes by script and offline

- **Bodies (VERIFIED):** the parametric system gives "a near infinite range of plausible body shapes". [S5] The sliders are linked: changing Muscularity also changes Fat unless Fat is pinned. [S18] Women, old men and heavy men are reachable by measurements. **GUESS:** age is not a body slider. Show it through posture, skin texture and grey hair.
- **Heads (VERIFIED):** the Blend tool mixes up to three presets. [S24] By script, face identity is a float vector that can be interpolated between characters. [S10] I found no Python function for the Blend tool itself.
- **Skin and age (VERIFIED):** Skin Tone uses U/V; Face and Body Texture Index control wrinkle density. [S19] High-res sources download at 2K, 4K or 8K. [S28]
- **Hair (VERIFIED):** the wardrobe starts with grooms "shipped with MetaHuman Creator" in Core Data. [S21] Fab grooms are extra downloads, some paid. [S29]
- **Offline vs sign-in vs download (VERIFIED):**
  - Local: body constraints, face coefficients and landmarks, skin, eyes and makeup, wardrobe. [S10][S13]
  - Sign-in and internet: "The editor must be signed in to an Epic account… the first `request_auto_rigging` call… triggers the sign-in flow." [S10]
  - Assembly: "a character must be rigged and the high-resolution textures downloaded." [S22]
  - **GUESS:** a rigged face cannot be produced fully offline, and without the rig there are no blendshapes for blinks.

### Q2. A face rig on a Manny-skeleton body

- **REPORTED (forum, 2023):** `Face_AnimBP` drives the head with one `Copy Pose From Mesh` node, which copies bones with matching names from the parent component. A body with the MetaHuman/UE mannequin bone structure works "without having to edit the Face_AnimBP at all". With a different skeleton, retargeting did not match "close enough". [S27] **GUESS:** a Manny-fitted body should match by name; test in 5.9.
- **Neck (REPORTED):** in 5.6, a custom body template pushed `neck_01` up and stretched the neck. Users suggested turning off alignment and "Adapt Neck", which one said seemed missing in 5.7. [S30] Epic warns that "large differences between head and body proportions produce a poor neck seam". [S32]
- **Cost (REPORTED, vendor):** a stock MetaHuman's animation cost 0.81 ms (LOD0), 0.63 ms (LOD1) and 0.47 ms (LOD2) per character. GPU cost was 0.27 ms at LOD0. Test: UE 5.9, RTX 3090, i9-13900K. [S34] Vendor selling an alternative rig; figures are for whole MetaHumans.
- **Epic guidance (VERIFIED):** neck correctives have "minimal" visual effect, and turning them off has "the biggest impact" on performance. [S25] Min LOD 1 switches hair to cards. [S26] The LOD0 face has 669 blendshapes and 713 joints. [S35]
- **How many at 60 fps:** not found. **GUESS:** ten full MetaHumans at about 0.8 ms each is about 8 ms of a 16.7 ms frame.

### Q3. Faces that act without speech

- **Blink rate (VERIFIED, research):** about 14 a minute looking straight ahead, highest in conversation. [S36]
- **Blink duration (VERIFIED, research):** a whole blink lasts 250–450 ms; the down phase lasts 50–130 ms. [S37] Listener blinks averaged 208 ms (short) and 607 ms (long); speakers gave shorter answers after long ones. [S38]
- **Eyes and head (VERIFIED, research):** saccade duration grows by about 1.5–3 ms per degree. For unexpected targets, the eyes start 25–40 ms before the head. [S39]
- **Breathing (VERIFIED):** 12–20 breaths a minute at rest. [S41]
- **Procedural example (REPORTED, open-source code):** TalkingHead uses 50 ms close, 100–300 ms hold, 100 ms open (85% single blinks); eye shifts of 200 ms with 2–5 s fixations; breathing 1,200 ms in, 500 ms hold, 1,000 ms out. [S31]
- **Who showed a believable listening face:** no named studio breakdown with timings found.

### Q4. Ten people who look like ten people

- **Silhouette first (REPORTED, Unity vendor blog, 17 Dec 2026):** "Start with the silhouette." To vary a shared model: change the silhouette (hat, cape), the proportions, and the walk or idle. [S42]
- **Pentiment (REPORTED):** about 13 developers, 157 rigged characters; first passes came from "a short bio explaining their age and build… and… personality". [S43]
- **Banishers (REPORTED):** body sizes S/M/L/XL per gender. Clothing was reused "with changes in color and material". Status was shown by "sculpting folds with accuracy". [S44] Paid tools were used.
- **Hades (REPORTED):** characters start from a Thanatos or Megaera template; faces are shown through portraits. [S45]
- **GUESS:** vary height, build, posture, hairline and beard, belt height and wear before tunic colour.

### Q5. Tunics that don't look like T-shirts

- **Cut (REPORTED, citing museums):** two rectangles sewn at shoulders and sides with a head slit, or woven to shape; wider than the shoulders; no added sleeves in the early Empire. [S47] The V&A says one piece was "folded over the shoulders and sewn together down the sides", and a belt "hold[s] the folds… in place". [S48] The Met tunic 33.10.48 is 4th–7th century, so surviving finds are later than AD 93–96. [S49]
- **Belting (REPORTED):** Quintilian says a man's tunic falls "a little below the knees in front"; lower is for women, higher for centurions; unbelted looked careless. [S47]
- **Clavi (REPORTED):** broad purple stripes for senators, narrow for equestrians, usually two from the shoulders. [S47]
- **Women (REPORTED):** tunics ankle-length or longer; the palla was a shawl up to 11 × 5 ft. [S50]
- **Slaves, soldiers, cloaks (REPORTED):** there was "no standard costume for slaves". Soldiers wore belted, knee-length tunics and the *sagum*. [S50] The *paenula* was a thick travelling cloak. [S51]
- **UE 5.9 cloth (VERIFIED):** the Clothing Tool paints cloth onto a skeletal mesh. [S52] The Panel Cloth / Cloth Asset uses the same Chaos solver and renders separately, at "a slightly higher rendering cost". [S53] ML Cloth assumes clothing is "quasi-static" and is "best suited for tight-fitting clothing… not loose garments like dresses or capes". [S54] **GUESS:** a loose, bloused tunic suits ML Cloth badly.
- **Cloth cost (REPORTED, forum, Jan 2026):** about 0.35 ms per asset at LOD0, under 300 sim vertices, 1 substep. [S55]
- **Modelled vs baked (REPORTED):** put strong folds in the low-poly mesh and bake minor ones. [S56]

## How to tell it worked

- Ten bodies read as different black silhouettes. **GUESS**
- Blinks come about every 3–5 s, and the eyes move before the head turns. [S36][S39]
- No gap or sliding at the neck during head turns. [S27]
- Tunics are wider than the shoulders, blouse over the belt, and end below the knee in front. [S47]
- Frame time stays at or under 16.7 ms with the planned cast on screen (`stat unit`).

## Traps

- Assuming "offline" covers rigging and textures. [S10][S14]
- Changing skin after a texture download makes the textures out of date. [S28]
- `conform_body` was renamed `conform_body_to_target` in 5.8. [S10]
- A DNA coordinate-system mismatch silently breaks the rig in 5.8+. [S57]
- RigLogic LOD-switch spikes came from the "Head Movement IK" node (UE 5.2/5.3). [S58]
- MetaHuman crowd claims ("thousands") are vendor marketing. [S9]

## Could not confirm

Epic cost per face or faces at 60 fps on a mid-range card; whether the Manny-body head attach works unchanged in 5.9, and whether "Adapt Neck" exists in 5.9; a Python function for the Blend tool; the grooms list in Core Data; a studio breakdown of a listening face with timings; what art leads rank first for variety; first-century tunic finds with measurements. The MetaHuman 5.7/5.8 release-note pages did not load (Epic news posts used), and the Epic 5.9 announcement returned 403.

## Sources

- [S1] UE 5.9 Release Notes — https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes/ — updated 10 Dec 2026 — UE 5.9
- [S2] Wikipedia, Unreal Engine 5 — https://en.wikipedia.org/wiki/Unreal_Engine_5 — modified 11 Dec 2026
- [S3] MetaHuman 5.9 Release Notes — https://dev.epicgames.com/documentation/metahuman/metahuman-5-9-release-notes-in-unreal-engine — updated 3 Dec 2026 — UE 5.9
- [S5] MetaHuman leaves Early Access — https://www.metahuman.com/news/metahuman-leaves-early-access-with-a-feature-packed-new-release — 3 Jun 2025 — UE 5.6
- [S7] MetaHuman Licence (incl. FAQ) — https://www.metahuman.com/license — accessed 27 Dec 2026, undated
- [S8] MetaHuman 5.7 is now available — https://www.metahuman.com/releases/metahuman-5-7-is-now-available — 15 Dec 2025 — UE 5.7
- [S9] MetaHuman 5.8 is now available — https://www.metahuman.com/news/metahuman-5-8-is-now-available — 11 Jun 2026 — UE 5.8
- [S10] MetaHuman Creator Python Scripting — https://dev.epicgames.com/documentation/metahuman/metahuman-creator-python-scripting-in-unreal-engine — updated 17 Jun 2026 — UE 5.8+
- [S12] Python API, MetaHumanCharacterSkinProperties — https://dev.epicgames.com/documentation/en-us/unreal-engine/python-api/class/MetaHumanCharacterSkinProperties.html?application_version=5.9 — accessed 27 Dec 2026 — UE 5.9
- [S13] MetaHuman Data Use — https://dev.epicgames.com/documentation/metahuman/metahuman-data-use — accessed 27 Dec 2026
- [S14] MetaHuman: information for AI assistants — https://www.metahuman.com/ai-info — accessed 27 Dec 2026, undated
- [S16] MetaHuman Creator EULA — https://www.unrealengine.com/en-US/eula/mhc — accessed 27 Dec 2026
- [S17] Getting Started with MetaHuman Creator — https://dev.epicgames.com/documentation/metahuman/getting-started-with-metahuman-creator-in-unreal-engine — updated 2 Sep 2026
- [S18] Body Params Tool — https://dev.epicgames.com/documentation/metahuman/metahuman-creator-body-params-tool-in-unreal-engine — updated 17 Jun 2026
- [S19] Skin Material Tools — https://dev.epicgames.com/documentation/metahuman/skin-material-tools — accessed 27 Dec 2026
- [S20] Hair Overrides — https://dev.epicgames.com/documentation/metahuman/hair-overrides — updated 30 Oct 2025
- [S21] Hair and Clothing Tools — https://dev.epicgames.com/documentation/metahuman/hair-and-clothing-tools — updated 2 Sep 2026
- [S22] Assembly — https://dev.epicgames.com/documentation/metahuman/assembly — updated 2 Sep 2026
- [S24] Blend Tool — https://dev.epicgames.com/documentation/metahuman/metahuman-creator-blend-tool-in-unreal-engine — updated 17 Jun 2026
- [S25] MetaHuman Component — https://dev.epicgames.com/documentation/metahuman/the-metahuman-component-for-unreal-engine — updated 6 Nov 2025 — UE 5.5+
- [S26] LODSync Component — https://dev.epicgames.com/documentation/metahuman/lodsync-component-for-unreal-engine — updated 16 Jul 2025 — UE 5.5+
- [S27] Forum: attaching a MetaHuman head to a custom rig body — https://forums.unrealengine.com/t/metahuman-properly-attaching-a-head-to-a-custom-rig-body-no-sockets/1261475 — 15 Aug 2023 / 7 Sep 2023
- [S28] Materials Tools — https://dev.epicgames.com/documentation/metahuman/metahuman-creator-materials-tools — updated 8 Sep 2026
- [S29] Tailoring Your Own Wardrobe Items — https://dev.epicgames.com/documentation/metahuman/tailoring-your-own-wardrobe-items — updated 1 Dec 2025
- [S30] Forum: neck deformation with custom body template — https://forums.unrealengine.com/t/issue-with-neck-deformation-when-using-custom-body-template-in-metahuman-creator-ue5-6 — 15 Aug 2025 to 15 Mar 2026 — UE 5.6/5.7
- [S31] TalkingHead source — https://github.com/met4citizen/TalkingHead/blob/main/modules/talkinghead.mjs — accessed 27 Dec 2026
- [S32] From Custom Mesh Tool — https://dev.epicgames.com/documentation/metahuman/metahuman-creator-from-custom-mesh-tool-in-unreal-engine — updated 17 Jun 2026
- [S34] Nautilus GS, Performance (vendor) — https://docs.nautilusgs.com/metahuman-arkit-assembly/performance/ — updated 13 Dec 2026 — UE 5.9
- [S35] Platform and LOD Specifications — https://dev.epicgames.com/documentation/metahuman/platform-support-and-lod-specifications-for-metahumans — updated 31 Jul 2026
- [S36] Spontaneous blink generator — https://pmc.ncbi.nlm.nih.gov/articles/PMC3156585/ — 3 Aug 2011
- [S37] Perceptual consequences and neurophysiology of eye blinks — https://pmc.ncbi.nlm.nih.gov/articles/PMC10466800/ — 16 Aug 2023
- [S38] Hömke et al., blinks as communicative signals — https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0208030 — 12 Dec 2018
- [S39] Coordination of the eyes and head during visual orienting — https://pmc.ncbi.nlm.nih.gov/articles/PMC2605952/ — 13 Aug 2008
- [S40] Wikipedia, Stola — https://en.wikipedia.org/wiki/Stola — accessed 27 Dec 2026
- [S41] MedlinePlus, Vital signs — https://medlineplus.gov/ency/article/002341.htm — reviewed 1 Jan 2025
- [S42] Unity blog, recognizable characters — https://unity.com/blog/design-recognizable-video-game-characters — 17 Dec 2026
- [S43] Game Developer, art of Pentiment — https://www.gamedeveloper.com/art/deep-dive-the-art-of-pentiment — 25 Jan 2023
- [S44] 80.lv, Banishers character art — https://80.lv/articles/don-t-nod-s-banishers-character-art-workflows-digital-outfits-creation — 24 Jun 2024
- [S45] Rock Paper Shotgun, building a god in Hades — https://www.rockpapershotgun.com/supergiant-artist-goes-behind-the-scenes-on-building-a-god-in-hades — 20 Oct 2020
- [S47] Forum Traiani, Making a Roman Tunic — https://www.forumtraiani.de/en/roman-tunic/ — 10 Dec 2026
- [S48] V&A tunic 291-1891 — https://collections.vam.ac.uk/item/O119593/tunic-unknown/ — accessed 27 Dec 2026
- [S49] Met Museum, tunic 33.10.48 — https://www.metmuseum.org/art/collection/search/475116 — metadata 18 Dec 2025
- [S50] Wikipedia, Clothing in ancient Rome — https://en.wikipedia.org/wiki/Roman_clothing — modified 8 Nov 2026
- [S51] Smith's Dictionary, Paenula — https://penelope.uchicago.edu/Thayer/E/Roman/Texts/secondary/SMIGRA*/Paenula.html — 1875
- [S52] Clothing Tool — https://dev.epicgames.com/documentation/en-us/unreal-engine/clothing-tool-in-unreal-engine — updated 9 Dec 2026 — UE 5.9
- [S53] Panel Cloth Editor Overview — https://dev.epicgames.com/documentation/unreal-engine/panel-cloth-editor-overview — updated 18 Dec 2026 — UE 5.9
- [S54] ML Cloth Simulation Overview — https://dev.epicgames.com/documentation/en-us/unreal-engine/machine-learning-cloth-simulation-overview — updated 11 Jun 2025 — served as 5.9 docs
- [S55] Forum: low budget Chaos Cloth — https://forums.unrealengine.com/t/how-to-setup-low-budget-chaos-cloth-sim/2701370 — 13–22 Jan 2026
- [S56] 80.lv, character art tips from Igor Golovkov — https://80.lv/articles/001agt-004adk-character-art-tips-from-igor-golovkov — 19 Mar 2019
- [S57] Working with DNA on a Customized MetaHuman — https://dev.epicgames.com/documentation/metahuman/working-with-dna-on-a-customized-metahuman-in-unreal-engine — updated 11 Dec 2026 — UE 5.8+
- [S58] Forum: RigLogic LOD spikes — https://forums.unrealengine.com/t/riglogic-causes-spikes-when-switching-lods-metahuman-face — 12 Oct 2023 — UE 5.2/5.3
