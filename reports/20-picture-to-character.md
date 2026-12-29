# Brief 20: from an approved picture to a finished realistic man in Unreal 5.9
29 Dec 2026. **VERIFIED** = I opened the source and it says so (still only that person's account); **REPORTED** = secondary or unconfirmed advice; **SPECULATION** = my proposed test or inference. Troy makes all design decisions.

X yielded few detailed hands-on accounts; most recent results were AI-generated demos or marketing. Forums and artist breakdowns fill the gaps. UE 5.9 shipped on 10 Dec 2026 [1]. **VERIFIED:** its MetaHuman release notes focus on animation and bug fixes; no new body-corrective system is listed [2].

## 1. Three things that should change what we do
- Test the clothed character in combat poses inside Unreal before detailing: several cases looked fine standing or walking and failed in motion. **VERIFIED** [3] [4] [5]
- Judge skin in the actual game lighting, because one uncanny 5.9 MetaHuman improved when its creator added direct lights and changed the LOD setting. **VERIFIED** [6] [7] [8]
- Don't assume a good-looking render proves a game-ready character: one fighter took nine months part-time and was finished with path tracing. **VERIFIED** (hype caveat) [9]

## 2. Cases
1. **[3] AICG Seminar, 28 Dec 2026, 5.9.0, Windows.** Tested a shirt and trousers. Idle showed no clipping; running exposed skin at the sleeves and thighs. The wardrobe item's **Body Hidden Face Map Texture** hides body under black. Expanding black by 80 px on a 4096² mask removed visible skin in 13 poses; 160 px opened clear gaps; an all-black mask restored the whole body. Shown as a measured before/after table. **VERIFIED**
2. **[6] @MrCollison, 25–26 Nov 2026, 5.9.** Male character looked uncanny with broken shadows. Added direct lights and it looked much better [7]. Following LOD Sync advice [10], he said it rendered better and otherwise had aliasing [8]. Another commenter noted no light cast shadows [11]. He later said it still did not feel right [12]. Evidence is his own posts; indoor scene. **VERIFIED**
3. **[5] xfz2008, 24 Dec 2026, 5.6.1.** One resizable wool coat on three MetaHumans. Walking looked fine; raising both hands pinched the inner elbow. Tested 120° and 145°; giving the bend room risked an inflated upper arm. Fitted a second jacket separately to each body. Grid images of all three bodies. Vendor post. **VERIFIED**
4. **[13] @nimlot26, Aug and Nov 2026, UE version not stated.** Custom sweat system crossed UV seams badly and mismatched face and body. Fixed seams and kept stamp size consistent in world space; minor neck-transition issues remained. Later added MetaHuman-based hand correctives [14], editable via Pose Driver Connect according to him [15]. Videos attached; the tool was intended as paid. **VERIFIED**
5. **[16] In Goo Lee, 26 Oct 2026, 5.8.3.** Trimming the face mesh scattered the hair; rebuilding each **Groom Binding** fixed it. Hair, beard and eyebrows then vanished only at mid-distance because assembly had produced no hair cards. Switched every groom group to strands temporarily; LOD2 looked thinner (curve decimation 0.35). Working images at close, middle and far distances. **VERIFIED**
6. **[4] MartinGAMESDEV, 12 Oct 2026, 5.8.3.** Small studio: helmets and bracers followed single bones, but chest, shoulders and boots clipped or gaped during attacks. Cleaned meshes and enabled **Use Mesh Bone Proportions** because garments otherwise flew off. The thread shows no confirmed final fix. ChenDong's reply advised fitting a low-poly cage first, transferring weights and masking the body; whether that reply came from hands-on work is unclear. **VERIFIED** (problem); **REPORTED** (reply)
7. **[17] Lana Makhsudyan, 14 Jul 2026, UE5 (minor version not stated).** Scarred male character from a concept. Sculpted a MetaHuman head and several scar versions; mentor helped choose. Armour sat so tightly over cloth that each piece needed its own deformation: some attached to main joints, others weight-painted. Metal got colour variation, edge highlights, scratches, dirt and varied roughness. Showed an animated character in a rendered environment. **VERIFIED**
8. **[9] Josh Linao, 21 Oct 2026, UE5 (minor version not stated).** Powerful fighter from a concept and a real person's facial structure, starting from MetaHuman. Blocked large forms first and repeatedly returned to Unreal to check materials. Arm equipment still needed manual posing for the final image. Final image was path-traced, so real-time 60 fps performance is not shown. **VERIFIED**
9. **[18] Franco Irizar, 5 Oct 2026, UE version not stated.** Built the body first even though mostly covered. Used about five main materials. Painted worn leather by revealing a lower raw-leather layer, with raised edges. Set up Unreal lighting before finishing textures. A posed portfolio piece with only an idle animation. **VERIFIED**
10. **[19] Andrey Ermakov, 15 Nov 2026, UE version not stated.** Used the same HDRI and tone mapping to compare textures across applications, and saved a camera and lighting setup per angle. Previously faked wraps; now simulates fabric against armour and straps. Other artists wanted more dirt and blood; he limited it to preserve detail. **VERIFIED**

## 3. Steps and settings
- **Order seen:** body and large forms → outfit blockout → sculpt large to small forms → textures in broad colour groups → Unreal checks throughout → hair. Ermakov decides joint-area details early [19]; Irizar develops the body first [18]. Tom Alderton advised getting into Unreal before texturing (UE5, March 2026) [20]. **VERIFIED**
- **Comparison:** Lana rotated her key light and compared environments [17]. Ayrton Diaz kept separate studio and environment levels (Dec 2025, version not stated) [21]. No source described matching the concept's lens or reviewing in grey at every step.
- **Body:** 5.9 docs: **Body Params** starts with **Muscularity**, **Fat**, **Height**, then regional measurements. Muscularity also changes Fat unless pinned; Epic advises working large to small and pinning sparingly. **Unlock Body Ranges** widens proportions [22]. **VERIFIED** (documentation only). @UltimateArsh showed a joint-driven muscle rig in Blender, with corrective smoothing at armpits and groin; Unreal use was still future work [23]. **VERIFIED**
- **Correctives:** MetaHuman defaults are joint-based **RBF** poses in body DNA. Current docs describe retaining existing RBF poses first, then adjusting corrective joints and weights [24]. Since 5.6, experimental **Enable Experimental Workflows** → **Unpack Rig Logic** → **Unpack RBF to PoseAssets** converts them to **PoseDriver** nodes, at a performance cost [25]. Body correctives are active at LOD 0–1 only; body LOD 0–2 allow 8 skin influences [26]. **VERIFIED** (docs). No 5.9 practitioner count was found.
- **Armour:** evidence covers single-bone rigid pieces, weight-transferred clothing [4], and cloth simulated around armour during modelling [19] [17]. No first-hand account of straps visibly pulling into skin was found.
- **Cloth:** January 2026 forum test, version not stated: under 300 simulation vertices, PBD only, no self-collision, capsule collisions, **SubSteps** and iterations 1 → about 0.35 ms per asset at LOD0. Reply: also set **MaxIterations** to 1, or iterations can rise below 60 fps [27]. Backstops suit close-fitting cloth; loose skirts can stop too early [28]. **VERIFIED** report, not a 5.9 measurement. @ItIsNathan3D got a skirt and jacket colliding in Chaos Cloth but gave no settings or version [29]. Hype: @Ubaste_the_cat claimed 60+ fps in 5.8 for a custom single-character solver, without giving frame times [30].
- **Skin:** 5.9 docs: **Materials > Skin** has **Face Texture Index**, **Body Texture Index**, **Roughness**, **Freckles**, **Accents** (always symmetrical) and **Texture Override** (base colour, normal, cavity; no roughness in that list) [31]. Disabling **Bake Materials** exposes local roughness, specular and cavity controls, but Epic warns of runtime GPU cost [32]. In a stylised example, raising global roughness too far made skin too matte [33]. A March 2026 forum post says baked specular and roughness are in **T_Head_SRMF** channels R and G (5.6 forum context) [34]. Lana fed cavity into roughness [17]. No tested cold-light or named sweat/dirt settings were found.
- **Face and hair:** Lana varied scar colour with blue, burgundy and purple, and surrounded thick hair cards with flyaway cards [17]. Epic's guide lists hair strands for LOD 0–1 and cards for LOD 0–4 [26]. **VERIFIED** (docs).

## 4. Recurring mistakes
- **Checking only idle or walking:** skin pokes through or elbows pinch in extreme poses. Use **BodyROM** or the real attacks [3] [5] [4]. **VERIFIED**
- **Edits lost or broken on reassembly:** hair detaches or changes disappear after editing the face or rebuilding. Rebuild bindings and recheck finished assembly [16] [3]. **VERIFIED**
- **Uniform surfaces:** identical scratches, mirrored textures or overall dirt. Vary roughness and place wear by use [17] [18] [9]. **VERIFIED** that artists did this.
- **Overcorrecting skin:** raising global roughness makes it chalky; use local variation [33] [32]. **VERIFIED**
- **Retail-looking or thin armour:** feedback caught flimsy plate thickness before detailing in one case [20]. Show blockouts to someone else early. **VERIFIED**

## 5. Ten-minute test (SPECULATION: proposed by me)
1. 2 min: side-by-side with the concept, same framing and approximate lens, using a fixed camera; first grey, then cold outdoor light.
2. 3 min: with a controller and another fighter, play sword swings, shield blocks, a deep lunge and a hit reaction; step through extreme frames.
3. 2 min: move the camera slowly from close-up to 10 m.
4. 3 min: record a 60-second fight with two fighters using **stat unit** and **stat gpu**, then repeat with cloth disabled.

**Pass:** matching silhouette and recognisable individual face; no visible floating parts, skin penetration or collapsed shoulders, armpits, neck, waist or knees; hair never disappears; skin and metal vary across regions; frame times stay at or below 16.7 ms throughout. A second viewer identifies the character and names what still looks wrong.

## 6. Free tools
- **Unreal Engine and MetaHuman** — Unreal Engine EULA [35] [36]. Selling is allowed; 5% royalty applies above $1 million gross product revenue. **VERIFIED**
- **Blender** — GNU GPL [37]. The GPL covers the application, not artwork made with it, so selling is allowed. **VERIFIED**
- **MetaHuman for Blender** — GPL-3.0-or-later [38], tested on Blender 5.3 according to the source. Includes a corrective Pose Editor. Commercial use of exported MetaHumans remains under Epic's terms; I found no explicit statement on selling games. **REPORTED**
- **Poly Haven** — CC0 [39]. Commercial use allowed. **VERIFIED**

## Not found or not confirmed
No complete solo case ending in a realistic fighting man at 60 fps in 5.9; no 5.9 corrective counts; no specific cold-light skin, sweat or dirt values; no first-hand strap-tension method. Images and videos attached to posts were not independently inspected. Some forum replies read as possibly AI-written. Paid tools used by these artists are mentioned only as context.

## 7. Links

1. Epic: Unreal Engine 5.9 release — 10 Dec 2026 — https://www.unrealengine.com/news/unreal-engine-5-9-is-now-available — verified
2. Epic: MetaHuman 5.9 Release Notes — accessed 29 Dec 2026 — https://dev.epicgames.com/documentation/metahuman/metahuman-5-9-release-notes-in-unreal-engine?lang=en-US — verified
3. AICG Seminar: clothing clipping in 5.9 — 28 Dec 2026 — https://yoshikawastudio.com/ue5-metahuman-clothes-skin-clipping/ — verified
4. MartinGAMESDEV and ChenDong, Epic forum: armour — 12–13 Oct 2026 — https://forums.unrealengine.com/t/fitting-armour-clothing-to-metahumans-in-ue-5-8-3-best-workflow-to-avoid-hours-of-manual-fitting-per-set/2839852 — verified
5. xfz2008, Epic forum: wool coat sleeves — 24 Dec 2026 — https://forums.unrealengine.com/t/testing-coat-sleeves-on-three-metahumans-at-120-and-145/2887101 — verified
6. @MrCollison, X: 5.9 MetaHuman help — 25 Nov 2026 — https://x.com/MrCollison/status/2125728042366697558 — verified
7. @MrCollison, X: added direct lights — 26 Nov 2026 — https://x.com/MrCollison/status/2126004236169236772 — verified
8. @MrCollison, X: LOD fix — 26 Nov 2026 — https://x.com/MrCollison/status/2126006352698823025 — verified
9. Josh Linao, 3D.sk — 21 Oct 2026 — https://blog.3d.sk/2026/10/21/creating-a-realistic-3d-fighter-character-in-zbrush-and-unreal-engine/ — verified
10. @SkipTheCritics, X: LOD Sync — 26 Nov 2026 — https://x.com/SkipTheCritics/status/2125902345842172152 — verified
11. @Partikill_VFX, X: shadows — 26 Nov 2026 — https://x.com/Partikill_VFX/status/2126056820951134496 — verified
12. @MrCollison, X: remaining problem — 26 Nov 2026 — https://x.com/MrCollison/status/2126057733795512657 — verified
13. @nimlot26, X: sweat — 4 Aug 2026 — https://x.com/nimlot26/status/2084693562139013515 — verified
14. @nimlot26, X: hand correctives — 15 Nov 2026 — https://x.com/nimlot26/status/2122656628235186210 — verified
15. @nimlot26, X: Pose Driver Connect — 17 Nov 2026 — https://x.com/nimlot26/status/2122804259221565691 — verified
16. In Goo Lee, DevCol: grooms — 26 Oct 2026 (updated 12 Nov 2026) — https://devcol.net/blog/2026-10-15-pseudo-metahuman-paragon-4-grooms — verified
17. Lana Makhsudyan, 80 Level — 14 Jul 2026 — https://80.lv/articles/sculpting-character-armor-with-human-face-motifs — verified
18. Franco Irizar, Games Artist — 5 Oct 2026 — https://gamesartist.co.uk/batman-tactical-suit/ — verified
19. Andrey Ermakov, Games Artist — 15 Nov 2026 — https://gamesartist.co.uk/last-hunter/ — verified
20. Tom Alderton, The Rookies — 11 Mar 2026 — https://www.therookies.co/blog/breakdowns/real-time-character-art-workflow — verified
21. Ayrton Diaz, Games Artist — 16 Dec 2025 — https://gamesartist.co.uk/the-samurai-guardian/ — verified
22. Epic: Body Params Tool (5.9 docs) — accessed 29 Dec 2026 — https://dev.epicgames.com/documentation/metahuman/metahuman-creator-body-params-tool-in-unreal-engine?lang=en-US — verified
23. @UltimateArsh, X: muscle rig — 28 Dec 2026 — https://x.com/UltimateArsh/status/2137387405841986040 — verified
24. Epic: Body Rig Editing (5.9 docs) — accessed 29 Dec 2026 — https://dev.epicgames.com/documentation/metahuman/metahuman-stylized-character-body-rig-editing?lang=en-US — verified
25. Epic: Body RigLogic Unpacking (5.9 docs) — accessed 29 Dec 2026 — https://dev.epicgames.com/documentation/metahuman/metahuman-body-riglogic-unpacking-in-unreal-engine?lang=en-US — verified
26. Epic: platform and LOD specifications (5.9 docs) — accessed 29 Dec 2026 — https://dev.epicgames.com/documentation/metahuman/platform-support-and-lod-specifications-for-metahumans?lang=en-US — verified
27. Anonymous and Kriss Gossart, Epic forum: cheap cloth — 13 and 21 Jan 2026 — https://forums.unrealengine.com/t/how-to-setup-low-budget-chaos-cloth-sim/2701370 — verified
28. Malachi Duncan, Epic: Chaos Cloth Demystified — 2 Feb 2026 — https://dev.epicgames.com/community/learning/tutorials/MZeq/unreal-engine-fortnite-chaos-cloth-demystified-a-zero-to-hero-guide-to-chaos-cloth — verified
29. @ItIsNathan3D, X: skirt and jacket cloth — 3 Jul 2026 — https://x.com/ItIsNathan3D/status/2073140904404357136 — verified
30. @Ubaste_the_cat, X: custom cloth claim — 10 Dec 2026 — https://x.com/Ubaste_the_cat/status/2131034834369966276 — verified
31. Epic: Skin Material Tools (5.9 docs) — accessed 29 Dec 2026 — https://dev.epicgames.com/documentation/metahuman/skin-material-tools?lang=en-US — verified
32. Epic: unbaked assembly (5.9 docs) — accessed 29 Dec 2026 — https://dev.epicgames.com/documentation/metahuman/metahuman-creator-unbaked-assembly-in-unreal-engine?lang=en-US — verified
33. Epic: stylised texture and material editing (5.9 docs) — accessed 29 Dec 2026 — https://dev.epicgames.com/documentation/metahuman/metahuman-stylized-character-texture-and-material-editing?lang=en-US — verified
34. MattStoneham, Epic forum: T_Head_SRMF — 9 Mar 2026 — https://forums.unrealengine.com/t/5-6-metahuman-character-creator-lacks-roughness-texture-override/2616877 — verified
35. Epic: Unreal Engine licensing — accessed 29 Dec 2026 — https://www.unrealengine.com/license — verified
36. Epic: MetaHuman licence — accessed 29 Dec 2026 — https://www.metahuman.com/license — verified
37. Blender 5.3 manual: licence — 28 Dec 2026 — https://docs.blender.org/manual/en/latest/getting_started/about/license.html — verified
38. Depth Pass: MetaHuman for Blender — 3 Dec 2026 — https://depthpass.com/news/metahuman-for-blender-add-on/ — verified
39. Poly Haven: licence — accessed 29 Dec 2026 — https://polyhaven.com/license — verified

## RESEARCH BRIEF
**Question:** How do solo or very small teams take an approved concept picture to a finished realistic man in Unreal 5.9?

**Key findings:**
- VERIFIED: Clipping appeared during running or attacking despite a clean idle; in 5.9, expanding a hidden-body mask by 80 px fixed one test. (https://yoshikawastudio.com/ue5-metahuman-clothes-skin-clipping/) (https://forums.unrealengine.com/t/fitting-armour-clothing-to-metahumans-in-ue-5-8-3-best-workflow-to-avoid-hours-of-manual-fitting-per-set/2839852)
- VERIFIED: A 5.9 MetaHuman improved with direct lights and a LOD fix, but still seemed slightly wrong to its creator. (https://x.com/MrCollison/status/2126004236169236772) (https://x.com/MrCollison/status/2126006352698823025) (https://x.com/MrCollison/status/2126057733795512657)
- VERIFIED: Artists block large body forms first, check in Unreal early and build wear from several local layers with varied roughness. (https://blog.3d.sk/2026/10/21/creating-a-realistic-3d-fighter-character-in-zbrush-and-unreal-engine/) (https://gamesartist.co.uk/batman-tactical-suit/) (https://80.lv/articles/sculpting-character-armor-with-human-face-motifs)
- VERIFIED: Current docs describe MetaHuman correctives as RBF joint poses; in-engine unpacking to PoseDriver is experimental and costs performance. No standard corrective count found. (https://dev.epicgames.com/documentation/metahuman/metahuman-stylized-character-body-rig-editing?lang=en-US) (https://dev.epicgames.com/documentation/metahuman/metahuman-body-riglogic-unpacking-in-unreal-engine?lang=en-US)
- VERIFIED: One older, unversioned cloth test measured about 0.35 ms per asset with under 300 simulation vertices; no 5.9 combat measurement found. (https://forums.unrealengine.com/t/how-to-setup-low-budget-chaos-cloth-sim/2701370)
- VERIFIED: Hair and beard can vanish at mid-distance if hair-card data is missing. (https://devcol.net/blog/2026-10-15-pseudo-metahuman-paragon-4-grooms)

**Open questions:** How people compare lens and grey passes with the concept; which cold-light, sweat and dirt settings work; how many correctives a heavy body needs; cloth cost in 5.9 combat.

**Confidence:** Medium for workflow, armour hiding, hair and skin controls; low for 5.9-specific body correctives and cloth performance.
