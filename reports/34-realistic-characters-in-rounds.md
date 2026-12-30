# Brief 34: how small teams get realistic characters through repeated rounds, and what they compare against

**Written:** 30 December 2026 (Europe/London). **Researched:** 30 Dec 2026, 01:05–01:30 GMT. Searched only with general terms; nothing about the project went into any search.
**Labels:** VERIFIED = I opened it and it says so, or several solid sources agree. REPORTED = one source or one credible post. SPECULATION = my inference, labelled as such.

**Read this first, because it pushes back on the brief.** I found **no** public write-up of a small team taking a *realistic, bare-chested adult male body* through ten or more scripted rounds in Unreal with first and last pictures. The closest documented case (Terry L., 32 rounds) is a **stylised head for low-end phones in Godot**, not a realistic body in UE 5.9. Its *method* transfers; its *visual targets* don't. Much of the "agent makes a realistic character" material on X this week is hype (see section 4).

---

## 1. The three things that should change what we do

1. **Never judge a round from the front alone, and never let a judge check only the last bug.** Terry L. found front views "95% accurate" that broke at 30° and 90°. An independent AI judge scored one round 9.7/10 while missing a misplaced ear and an over-sharp chin, because it checked only the previous fault. *REPORTED:* [terrylinooo, X Article, 27 Dec 2026](https://x.com/terrylinooo/article/2137209931111788833).
2. **Ask judges "which of these two is better?", in both orders, never with a third picture in the set, and don't rely on 1–10 scores.** One paper found that adding a losing image changed the winner in 22–31 points more sets than a control did. In a small study, grades picked the undamaged drawing 51% of the time, against 74% for pairwise answers. *VERIFIED* (two independent sources agree): [Chang et al., arXiv 2611.38264, 27 Nov 2026](https://arxiv.org/abs/2611.38264); [Arun Prakash, 26 Dec 2026](https://arunprakash.ai/posts/2026/which-one-is-better.html). Vision judges can also be pushed into inflated scores by visual manipulations that prompting doesn't fix. [Hwang et al., arXiv 2505.15249v2, 15 Nov 2025](https://arxiv.org/html/2505.15249v2).
3. **"Plastic" skin comes from uniform roughness, missing or weak scattering and flat colour. Epic's own starting points are specific.** The settings are roughness about 0.4 as a constant start, specular 0.35, pores in a tiling detail normal map rather than the main normal map, and a roughness mip chain that gets rougher in the distance. *VERIFIED* (Epic docs, opened): [Creating Human Skin (5.3 page, also published for 5.9)](https://docs.unrealengine.com/5.3/en-US/creating-human-skin-in-unreal-engine/); [Using a Subsurface Profile, UE 5.9 docs](https://dev.epicgames.com/documentation/unreal-engine/using-a-subsurface-profile-in-your-unreal-engine-materials?lang=en-US).

---

## 2. Exact steps seen working (with versions)

**Running the rounds**
- **Fixed views:** 0°, 34° and 90° captures in the engine (Godot 4.7 in Terry's case), plus 400% zoomed side-by-sides, 50/50 overlays, cyan/magenta outline overlays and pixel differences. *REPORTED* ([Terry L., 27 Dec 2026](https://x.com/terrylinooo/article/2137209931111788833)).
- **Grey before colour:** Terry kept the clay-first review from the TimothyVang/blender-character-skill repo. At round 16 he threw away the generator's textures, kept only the untextured geometry and repainted it. *REPORTED* (same source). Repo: [github.com/TimothyVang/blender-character-skill](https://github.com/TimothyVang/blender-character-skill). It had 0 stars and no licence visible when opened on 30 Dec 2026, so treat it as unvetted.
- **Watch for no-change rounds:** a lower-effort agent run changed the render by only 0.002–0.008% while its own script reported "0 mm error". *REPORTED* (same source). SPECULATION: a pixel-difference threshold between rounds would flag this kind of loop automatically.
- **When to start again rather than keep mending:** a Polycount reviewer advised stepping away for "fresh eyes" when features keep getting moved around, and starting a new head now and then. Likeness work is the hardest case ("everyone with fresh eyes can immediately tell that something is wrong, but not necessarily why"). *REPORTED* ([Polycount, Noren to Luny, 4 Feb 2025](https://polycount.com/discussion/236627/struggling-with-head-anatomy-need-feedback-to-break-the-cycle)). I found no source with a numeric "restart after N failed rounds" rule.
- **Match the field of view to the reference** before comparing volumes. The same reviewer flagged it as the likely cause of an over-full brow area. *REPORTED* (same thread).
- **Fixed conditions for any measurement:** keep the camera path, device, resolution and quality settings fixed. For a look change, show the old and new versions to fresh viewers for two seconds and ask where they look first (three viewers per version). *REPORTED* ([Philipp Degasper, X Article, 28 Dec 2026](https://x.com/PhilDegasper/article/2137586486035747095)). This advice comes from environment art.

**Skin in Unreal (UE docs; 5.9 pages opened)**
- Subsurface Profile (screen-space) is Epic's documented skin path. The tutorial example material uses Roughness 0.35 and SubsurfaceAmount 0.5 with a white base colour, but that is a demo statue, not a skin target. Mean Free Path Color sets how far each RGB channel penetrates. Mean Free Path Distance is in cm, and very large values cause rendering errors (the doc shows 50 as broken). *VERIFIED* ([UE 5.9 docs](https://dev.epicgames.com/documentation/unreal-engine/using-a-subsurface-profile-in-your-unreal-engine-materials?lang=en-US)).
- Get the base colour right at distance first, because scattering is hard to see far away. Use an object-mapped (non-tiled) roughness texture so oily and dry areas differ. Check shading at several view distances. *VERIFIED* ([Creating Human Skin](https://docs.unrealengine.com/5.3/en-US/creating-human-skin-in-unreal-engine/)).
- Substrate's Slab BSDF is the newer layered model in 5.9 docs. I did **not** find Epic-published skin values for a Substrate slab in 5.9. *Couldn't confirm.* ([Substrate overview, UE 5.9](https://dev.epicgames.com/documentation/unreal-engine/overview-of-substrate-materials-in-unreal-engine?lang=en-US)).
- Colour variation: redder cheeks, nose and ears, and roughness that varies by area (oilier forehead and nose). *REPORTED* ([NHANCE glossary, 2026, undated page](https://nhance-school.com/tools/glossary/character-skin-looks-plastic)). This comes from a school site, so it's a weak source, though it matches Epic's advice on area-based roughness.

**Hair and beard**
- Hair cards are the stated default for indie games. Strand grooms can cost "several milliseconds per character". Black, mis-sorted or shimmering hair is usually down to the alpha mode, sorting, anisotropic shading or a missing depth pre-pass. *REPORTED* ([StraySpark, 29 Jul 2026](https://www.strayspark.studio/blog/blender-hair-grooming-to-unreal-engine-pipeline-2026)). This is a studio blog with no measured numbers.

**Eyes:** I found no 2025–26 small-team before/after source specific to UE 5.9. The MetaHuman eye structs exist in the 5.9 API ([FMetaHumanCharacterEyeIrisProperties](https://dev.epicgames.com/documentation/unreal-engine/API/Plugins/MetaHumanCharacter/FMetaHumanCharacterEyeIrisProper-?lang=en-US)), but I didn't open a guide with values. *Couldn't confirm.*

---

## 3. Cases

| # | Who / link / date | Before | What they changed | What went wrong | How you can see it worked |
|---|---|---|---|---|---|
| 1 | Terry L., [X Article](https://x.com/terrylinooo/article/2137209931111788833), 27 Dec 2026 | Generic v1 head | 32 rounds. Rounds 1–10 scripted Blender sculpting; round 12 Tripo HD v3.5 base; round 16 clay-only geometry, repainted on a matte shader | Decimated textured heads looked like "greasy plastic" with a muddy jaw; ears too far forward; jaw ran into the nape; bright normal band under the chin; AI judge gave 9.7/10 despite errors | Video of round 0 to 32 (not watched). No final still labelled. **Stylised, under 20k triangles, phones.** REPORTED |
| 2 | @muststopsam, [X](https://x.com/muststopsam/status/2137923757951860984), 29 Dec 2026 | "plastic skin, hands bent the wrong way" | Feet locked first, legs solved from there; real cloth sim; photo skin "with light going through it"; low sun plus camera blur | Hands and skin on the first try | Two videos, same day (not watched). Low sun and blur also *hide* faults, so this is partly lighting flattery. REPORTED, hype risk |
| 3 | Luny on Polycount, [thread](https://polycount.com/discussion/236627/struggling-with-head-anatomy-need-feedback-to-break-the-cycle), 3–5 Feb 2025 | Heads always "wobbly, stiff"; forehead too big | Focused only on blockout and proportions; side-by-side with reference | 6–7 h per blockout; same mistakes repeated; brow mass over-built | Reviewer pointed to specific volume errors against the reference. REPORTED |
| 4 | Aitziber Azkue, [80.lv](https://80.lv/articles/drip-fit-for-a-king-realistic-game-ready-character-made-with-ue5-5), 11 Aug 2025 | Custom heads for MetaHuman in UE 5.5 | About six heads, three used; preserved MetaHuman eye and mouth edge loops; fixed vertex order; "Configure Components from Conformed" | Breaking eye edge flow makes eyes clip the lids | Animatable faces kept her own sculpts. REPORTED (one interview) |
| 5 | Joe Raasch, [site](https://www.joeraasch.com/projects/custom-metahuman-2024), 2024 (older than 18 months) | Mesh to MetaHuman at "95%" | Wrapped to a paid scan; wrinkle and colour maps from 30 expression scans | Morph targets moved the eyes out of the skull; combined lip expressions "got real weird, really fast" | Side-by-side with the Mesh to MetaHuman result. Uses **paid** scans. REPORTED |
| 6 | Begemann & Hutson study, via [Degasper](https://x.com/PhilDegasper/article/2137586486035747095), 28 Dec 2026 | Hand-built tavern, 716 min | AI-assisted rebuild, 238 min | 293,828 → 32,781,505 triangles; chairs didn't fit under the table; decimation opened holes | Side-by-side images. Props, not people. REPORTED (study not opened) |
| 7 | Arun Prakash, [post](https://arunprakash.ai/posts/2026/which-one-is-better.html), 26 Dec 2026 | Model grading its own drawings | Pairwise "which is better" instead of grades | Grades were near coin-toss (51%) | 74% pairwise; a bigger model preferred pair-trained outputs 68% of the time. SVG drawings, not 3D. REPORTED |

**Neck, shoulder and hands:** I found no small-team before/after source specific to these in the period. The only related evidence is Terry's neck-blend normal band and @muststopsam's hands. *Not found.*

---

## 4. What goes wrong when AI does it, and how to see it

- **Looks right from the front, wrong in profile:** ears, jaw and nape. *See it:* 90° capture plus outline overlay. ([Terry, 27 Dec 2026](https://x.com/terrylinooo/article/2137209931111788833)).
- **Judge drift:** the judge checks only the last fix and gives high scores. *See it:* make the judge re-run a fixed checklist every round, not just the last bug (Terry, same source). Use both orders and pairs only ([arXiv 2611.38264](https://arxiv.org/abs/2611.38264)).
- **Agent reports success that the render doesn't show** ("0 mm error" with almost no pixel change). *See it:* pixel diff between rounds (Terry).
- **Triangle blow-up after generators or bakes:** 158,000 triangles from one skill (Terry); 32.8M in the tavern (Degasper). *See it:* a triangle-count check by script. Terry kept "read-only geometry checks" from EL4CTEO/blender-skills ([repo](https://github.com/EL4CTEO/blender-skills), 0 stars, no licence seen).
- **Baking damage:** baking "melted armour rivets" (Terry). *See it:* close-up capture at 0.5 m.
- **Topology that won't deform:** "Claude does not think in edge loops, poles or subdivision-ready topology" ([vfxrendering.com, 18 Dec 2026](https://vfxrendering.com/claude-blender/)). The vendor page [Meshy, 30 Nov 2026](https://www.meshy.ai/topics/ai-3d-basics/ai-agents-organic-character-limits) says the same but **sells a competing generator**. *See it:* pose test at shoulder and elbow extremes.
- **Rigging and animation scores are low even on frontier models:** humanoid rigging 0.85–0.92, combat rig plus animation 0.40–0.52 on a 0.90 pass bar. *REPORTED* ([BlenderBench, Refresh, 22 Sep 2026](https://refresh.dev/blog/blenderbench)). This is a single vendor benchmark, older model versions.
- **Hype to discount:** "my Opus 5.6 makes better characters than half of Steam… 30 minutes and 5 prompts" ([@alucardiox, 28 Dec 2026](https://x.com/alucardiox/status/2137607969303048631)) and "you're spending weeks on one 3d character…" ([@0xKense1, 29 Dec 2026](https://x.com/0xKense1/status/2137904785269436886)). These are viral posts with no method, no failure cases and no in-engine test.

**What to compare against (licences)**
- **Ten24 free full-body male scan:** licensed for commercial projects with credit to Ten24. *VERIFIED from report* ([CG Channel, 30 Mar 2016](https://www.cgchannel.com/2016/03/download-ten24s-free-full-body-scan-of-an-adult-male/)). I didn't check whether it can still be downloaded today.
- **Z-Anatomy:** the repo licence file defers to a separate Z-LICENSE document. A derived repo states CC BY-SA 4.0 ([Z-Anatomy License.txt](https://github.com/Z-Anatomy/Models-of-human-anatomy/raw/master/License.txt); [sphericalwave/anatomy-assets](https://github.com/sphericalwave/anatomy-assets)). Share-alike terms matter if any of it ships. *Not legal advice; couldn't open Z-LICENSE.*
- **Human Scan Repository free samples:** I couldn't open the page, so the licence is unknown.
- **Which comparison method found the most faults:** no source measured this. Terry used all of them; the outline overlay and the 90° view caught what the front view missed. *SPECULATION* beyond his account.

---

## Not found or not confirmed
- Any published 10+ round realistic male body sequence in UE with first and last stills.
- Numbers on how many human judges are enough for 3D look development.
- Epic values for skin on a Substrate slab in 5.9, or eye settings with before/after.
- A source on the best order of work (proportions → forms → joints → skin → eyes → hair) with evidence of what people do too early. Only general anatomy advice and the Polycount thread (blockout mistakes getting fixed late) were found.

---

## Links (opened 30 Dec 2026 unless stated)
- terrylinooo X Article, 27 Dec 2026, https://x.com/terrylinooo/article/2137209931111788833 (verified: opened in browser; video not watched)
- muststopsam, 29 Dec 2026, https://x.com/muststopsam/status/2137923757951860984 (verified text; videos not watched)
- Philipp Degasper X Article, 28 Dec 2026, https://x.com/PhilDegasper/article/2137586486035747095 (verified; underlying study reported, not opened)
- Chang et al., arXiv 2611.38264, 27 Nov 2026, https://arxiv.org/abs/2611.38264 (verified)
- Arun Prakash, 26 Dec 2026, https://arunprakash.ai/posts/2026/which-one-is-better.html (verified)
- Hwang et al., arXiv 2505.15249v2, 15 Nov 2025, https://arxiv.org/html/2505.15249v2 (verified)
- Epic, Using a Subsurface Profile (UE 5.9), https://dev.epicgames.com/documentation/unreal-engine/using-a-subsurface-profile-in-your-unreal-engine-materials?lang=en-US (verified; undated)
- Epic, Creating Human Skin (5.3 page), https://docs.unrealengine.com/5.3/en-US/creating-human-skin-in-unreal-engine/ (verified; undated; 5.9 version listed in search but not opened)
- Epic, Substrate overview (UE 5.9), https://dev.epicgames.com/documentation/unreal-engine/overview-of-substrate-materials-in-unreal-engine?lang=en-US (reported via search excerpt)
- Polycount thread, 3–5 Feb 2025, https://polycount.com/discussion/236627/struggling-with-head-anatomy-need-feedback-to-break-the-cycle (verified)
- 80.lv / Aitziber Azkue, 11 Aug 2025, https://80.lv/articles/drip-fit-for-a-king-realistic-game-ready-character-made-with-ue5-5 (verified)
- Joe Raasch, 2024, https://www.joeraasch.com/projects/custom-metahuman-2024 (verified; exact date not shown)
- StraySpark, 29 Jul 2026, https://www.strayspark.studio/blog/blender-hair-grooming-to-unreal-engine-pipeline-2026 (verified)
- NHANCE glossary, undated, https://nhance-school.com/tools/glossary/character-skin-looks-plastic (verified; weak source)
- vfxrendering.com, 18 Dec 2026, https://vfxrendering.com/claude-blender/ (verified)
- Meshy, 30 Nov 2026, https://www.meshy.ai/topics/ai-3d-basics/ai-agents-organic-character-limits (verified; vendor)
- BlenderBench, 22 Sep 2026, https://refresh.dev/blog/blenderbench (verified; vendor benchmark)
- TimothyVang/blender-character-skill, https://github.com/TimothyVang/blender-character-skill (verified exists; no licence seen)
- EL4CTEO/blender-skills, https://github.com/EL4CTEO/blender-skills (verified exists; no licence seen)
- CG Channel, Ten24 scan, 30 Mar 2016, https://www.cgchannel.com/2016/03/download-ten24s-free-full-body-scan-of-an-adult-male/ (verified)
- Z-Anatomy License.txt, https://github.com/Z-Anatomy/Models-of-human-anatomy/raw/master/License.txt (verified that it defers to Z-LICENSE); sphericalwave/anatomy-assets, https://github.com/sphericalwave/anatomy-assets (reported CC BY-SA 4.0)
- @alucardiox, 28 Dec 2026, https://x.com/alucardiox/status/2137607969303048631 (verified text; hype)
- @0xKense1, 29 Dec 2026, https://x.com/0xKense1/status/2137904785269436886 (verified text; hype)
- Human Scan Repository, https://humanscanrepository.com/free-3d-human-models/ (couldn't open)

---

## RESEARCH BRIEF
**Question:** How do small teams get realistic characters through repeated rounds, and what do they compare against? (Two script-made men, 60–90k triangles, UE 5.9, agent makes each round, fresh agent judges, one person decides.)
**Key findings:**
- REPORTED: The best-documented agent loop (32 rounds, 27 Dec 2026) is a stylised phone head, not a realistic body. Front views lied; 90° profiles, outline overlays and pixel diffs caught the faults. An AI judge gave 9.7/10 to a flawed round because it checked only the last bug. https://x.com/terrylinooo/article/2137209931111788833
- VERIFIED: Multimodal judges are unreliable with scores and with more than two candidates; use pairs in both orders. https://arxiv.org/abs/2611.38264 · https://arunprakash.ai/posts/2026/which-one-is-better.html · https://arxiv.org/html/2505.15249v2
- VERIFIED: Epic skin starting points: roughness about 0.4, specular 0.35, pores in a tiling detail normal, rougher distant mips, Subsurface Profile with a modest Mean Free Path Distance (cm). https://docs.unrealengine.com/5.3/en-US/creating-human-skin-in-unreal-engine/ · https://dev.epicgames.com/documentation/unreal-engine/using-a-subsurface-profile-in-your-unreal-engine-materials?lang=en-US
- REPORTED: Common AI faults: triangle blow-up, bake damage, bad edge flow, "success" reports with almost no visible change. https://x.com/PhilDegasper/article/2137586486035747095 · https://vfxrendering.com/claude-blender/
- REPORTED: Free comparison scan with commercial use and credit (Ten24, 2016); Z-Anatomy is CC BY-SA (share-alike). https://www.cgchannel.com/2016/03/download-ten24s-free-full-body-scan-of-an-adult-male/
**Open questions:** No 10+ round realistic body case found; no Substrate skin values for 5.9; no eye, neck or hand before/after from small teams; no data on how many human judges are enough.
**Confidence:** Medium on judging method and skin starting values; low on body-specific order of work and per-feature fixes.
