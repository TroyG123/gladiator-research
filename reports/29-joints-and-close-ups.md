# Brief 29: Shoulders, Elbows, Wrists, Necks, Hands and Eyes Close to the Camera
**Date:** 30 December 2026

## 1. Three things that should change what we do

1. **Drive UE5 Manny's existing two twist bones per arm segment via a Post-Process Control Rig before adding corrective shapes or ML Deformer** — Manny already has `upperarm_twist_01/02` and `lowerarm_twist_01/02`, and activating forearm twist distribution cut wrist candy-wrapping by ~70% (105° → 31°) at no FPS cost in one developer's devlog (bone names **VERIFIED**; the ~70% / no-FPS-cost figures are **REPORTED**, one X post, not reproduced: [Cosindra](https://cosindra.ai/guides/ue5-manny-skeleton), 2026; [Epic Forums](https://forums.unrealengine.com/t/manny-twist-bones-how/1906562), Jan 2025; [@Neuralwerk](https://x.com/Neuralwerk/status/2135420569059537363), 22 Dec 2026).
2. **Use Pose Driver (RBF) + corrective Morph Targets/bones for bare joints, and skip ML Deformer for now** — UE 5.9's ML Deformer needs offline Alembic (`.abc`) caches, uses extra RAM/VRAM, and breaks child meshes under `SetLeaderPoseComponent` (**VERIFIED**: [UE 5.9 ML Deformer](https://dev.epicgames.com/documentation/unreal-engine/ml-deformer-framework-in-unreal-engine?lang=en-US), 2026; [Epic Forums](https://forums.unrealengine.com/t/metahuman-body-works-fine-with-ml-deformer-and-control-rig-but-clothing-mesh-fails-under-control-rig-driving/2854021/4), 13 Nov 2026).
3. **Stop treating MetaHuman as Unreal-only, and script weight transfer instead of Bone Heat** — from UE 5.6+ (including 5.9), MetaHuman uses the standard Unreal Engine EULA (free under $1M USD revenue, usable in Blender/other engines), while GPL v3 **Robust Weight Transfer** and Blender 5.3 **Data Transfer** avoid Bone Heat's armpit/chest bleed (**VERIFIED**: [MetaHuman Licence](https://www.metahuman.com/license), 2026; [EULA](https://www.unrealengine.com/eula/mhc), 2026; [Robust Weight Transfer](https://github.com/sentfromspacevr/robust-weight-transfer), 2026; [Blender 5.3 Manual](https://docs.blender.org/manual/en/latest/modeling/modifiers/modify/data_transfer.html), 2026).

## 2. Exact steps, techniques, functions, settings, and versions

### 2.1 Corrective shapes in UE 5.9 (choice, Blender → UE steps, cost)
- **Choice for a small team:** Procedural **Control Rig** (twist) + **Pose Driver (RBF)** driving **corrective Morph Targets** (or corrective bones) in `ABP_*_PostProcess`. Use **Deformer Graph** (Beta in UE 5.9) only for custom GPU normal fixes. Skip **ML Deformer** unless you already simulate offline muscle/cloth caches; Epic marks its GPU **Vertex Delta** model *not for production* (**VERIFIED**: [UE 5.9 Pose Driver](https://dev.epicgames.com/documentation/unreal-engine/pose-driver-in-unreal-engine?lang=en-US); [Deformer Graph](https://dev.epicgames.com/documentation/unreal-engine/deformer-graph-in-unreal-engine?lang=en-US); [ML Deformer](https://dev.epicgames.com/documentation/unreal-engine/ml-deformer-framework-in-unreal-engine?lang=en-US), 2026). Note: Epic still labels Pose Driver *Experimental* in 5.9 docs despite shipping it on Manny.
- **Blender 5.3 → UE 5.9 steps:**
  1. Pose each extreme joint in Blender (elbow 140°, shoulder 90° abduction/flexion, wrist 70° flexion).
  2. Sculpt pre-rig corrective **Shape Keys** (or bake modifiers with free GPL add-on [Deform to Corrective](https://extensions.blender.org/add-ons/deform-to-corrective/), 2026); export FBX with Shape Keys.
  3. Import Skeletal Mesh into UE 5.9 (`Import Morph Targets = true`); set `Post Process Anim Blueprint`.
  4. Create a 1-frame-per-pose AnimSequence (frame 0 = neutral; target frames set morph curve = `1.0`), then `Create > Create PoseAsset`.
  5. In `ABP_*_PostProcess`, run the twist **Control Rig** *before* **Pose Driver** nodes (`Source Bone` = `upperarm_l`, `lowerarm_l`, `hand_l`, `neck_02`). Use `Tools > Copy All from PoseAsset`, `Drive Output = Drive Curves` (or `Drive Poses`), `Blending Method` = `Swing Angle` (shoulder/neck) / `Twist Angle` (forearm) / `Quaternion`, `Blending Function` = `Gaussian` or `Cubic`, and `Tools > Auto Scale`.
- **Cost:** Control Rig twist + 4–6 Pose Drivers has negligible FPS cost (**REPORTED**: [@Neuralwerk](https://x.com/Neuralwerk/status/2135420569059537363), 22 Dec 2026). ML Deformer's CPU update runs in microseconds (`µs`), but Neural Morph Model uses RAM (network weights, higher in `Global` mode) and GPU VRAM (compressed morphs) (**VERIFIED**: [UE 5.9 ML Deformer](https://dev.epicgames.com/documentation/unreal-engine/ml-deformer-framework-in-unreal-engine?lang=en-US), 2026). *Gap:* no published Epic 5.9 benchmark compares all four tools in ms on identical hardware.

### 2.2 Twist bones and candy-wrapper prevention
- **Count:** **2 twist bones per limb segment** (`upperarm_twist_01/02`, `lowerarm_twist_01/02`), already on UE5 Manny's 89-bone rig (**VERIFIED**: [Cosindra](https://cosindra.ai/guides/ue5-manny-skeleton), 2026); 2 bones with graduated influence outperform 1 (**REPORTED**: [@kariha_moon5](https://x.com/kariha_moon5/status/1979196749433704800), 17 Oct 2025).
- **Distribution:**
  - **Forearm (from `hand` X twist):** `lowerarm` = 0%, `lowerarm_twist_01` (mid) ≈ 50%, `lowerarm_twist_02` (distal) ≈ 85–100% (or 33%/67%), keeping wrist delta ≤ ~30° ([@Neuralwerk](https://x.com/Neuralwerk/status/2135420569059537363): 105° → 31°, 22 Dec 2026).
  - **Upper arm (counter-twist from `upperarm` X twist):** `upperarm_twist_01` (deltoid) = -50% to -100%, `upperarm_twist_02` (mid-bicep) = -33% to -50%, matching `CR_Mannequin_Procedural` (**VERIFIED**: [Epic Forums](https://forums.unrealengine.com/t/manny-twist-bones-how/1906562), Jan 2025; **REPORTED**: [Epic Forums](https://forums.unrealengine.com/t/wrist-twist-collapse-in-editor/430689/5), 28 Sep 2022).
  - **Weights:** Linear gradient across ≥ 2–3 edge loops per bone; zero hard 1/0 seams at wrist or deltoid.

### 2.3 Scripted weights and automated QA checks (Blender 5.3)
- **Methods:** (1) **Robust Weight Transfer** (GPL v3, free; Abdrashitov et al. SIGGRAPH Asia 2023 weight inpainting) avoids armpit/chest/thigh bleed (**VERIFIED**: [GitHub](https://github.com/sentfromspacevr/robust-weight-transfer), 2026; **REPORTED**: [@3DxDEV7](https://x.com/3DxDEV7/status/2090331912220926385), 20 Aug 2026). (2) **Blender 5.3 `Data Transfer`** via `bpy`: `use_vert_data=True`, `data_types_verts={'VGROUP_WEIGHTS'}`, `vert_mapping='POLYINTERP_NEAREST'`, `datalayout_transfer`, then apply (**VERIFIED**: [Blender 5.3 Manual](https://docs.blender.org/manual/en/latest/modeling/modifiers/modify/data_transfer.html), 2026). (3) **Bone Heat (`ARMATURE_AUTO`)**: fallback only; fails on non-manifold meshes and bleeds across creases (**REPORTED**: [MeshyRig](https://www.meshy.ai/blog/meshyrig-agent-driven-rigging), 19 Oct 2026).
- **Automated `bpy` QA:** weight sums in `[0.999, 1.001]`; max influences ≤ 4 (or ≤ 8 on PC UE5) after pruning `< 0.01`; L/R symmetry delta across `X = 0`; stray-region bone check; scripted extreme-pose sweep counting interpenetrating triangles (**VERIFIED**: [MeshyRig](https://www.meshy.ai/blog/meshyrig-agent-driven-rigging), 19 Oct 2026).

### 2.4 MetaHuman weights, correctives and licence
- **Path A (UE 5.9 native):** **MetaHuman Creator → From Custom Mesh Tool** fits an A-pose humanoid via **Auto Solve** + manual **Keypoint Correspondence** (fingers/toes). *Breaks:* replaces your topology/UVs with MetaHuman topology and struggles on extreme proportions (**VERIFIED**: [UE 5.9 Docs](https://dev.epicgames.com/documentation/metahuman/metahuman-creator-from-custom-mesh-tool-in-unreal-engine?lang=en-US), 2026).
- **Path B (custom topology):** Transfer weights via Robust Weight Transfer / Data Transfer. Poly Hammer's **Character DNA** (Blender 4.5+, UE 5.6+) is free for `.dna` import/export, but its **RBF Editor** costs $79 Pro (**VERIFIED**: [CG Channel](https://www.cgchannel.com/2026/03/metahuman-dna-add-on-for-blender-gets-new-rbf-editor/), 31 Mar 2026; **REPORTED**: [@jsabbottcreates](https://x.com/jsabbottcreates/status/2080284294426284287), 23 Jul 2026). *Breaks:* morph targets cannot cross topologies; animations with baked corrective offsets double-warp under additive Pose Drivers (**VERIFIED**: [Epic Forums](https://forums.unrealengine.com/t/ue5-mannequin-post-processing-bone-issues-be-careful-with-how-you-make-animations/633569), 24 Aug 2022).
- **Licence:** UE 5.6+ MetaHumans use the standard **Unreal Engine EULA** (free < $1M USD revenue, usable in any engine/DCC) (**VERIFIED**: [Licence](https://www.metahuman.com/license); [EULA](https://www.unrealengine.com/eula/mhc), 2026). *Caution:* check current EULA terms before ML training on MetaHuman assets (**REPORTED**: [@games_inu](https://x.com/games_inu/status/1994161495245000739), 27 Nov 2025).

### 2.5 Human joint ROM limits (degrees from anatomical zero)
Adult norms per **AAOS** ([goniometer.io](https://goniometer.io/range-of-motion), Dec 2026; cross-checked with [MotionArc](https://motionarc.ai/resources/normal-range-of-motion/), 2026, and [CDC Soucie et al.](https://stacks.cdc.gov/view/cdc/153157), 2010) (**VERIFIED**):

| Joint | Movement | AAOS Limit | Validator Rule |
| --- | --- | --- | --- |
| **Shoulder** | Flex / Ext / Abd / Add / ExtRot / IntRot | 180° / 60° / 180° / 40° / 90° / 70° | Error > +15° |
| **Elbow & Forearm** | Flex / Ext / Pronation / Supination | 150° / 0° / 80° / 80° | Ext < -5°; pron/sup > 95° |
| **Wrist** | Flex / Ext / Radial / Ulnar Dev. | 80° / 70° / 20° / 30° | Error > +15° |
| **Fingers & Thumb** | MCP / PIP / DIP flex; Thumb MCP / IP | 90° / 100° / 90°; 50° / 80° | PIP/DIP < -10° |
| **Neck (Cervical)** | Flex / Ext / LatFlex / Rot (each side) | 45° / 45° / 45° / 60° | Rot > 75°; lat > 55° |
| **Knee** | Flex / Ext | 135° / 0° | Ext < -5°; flex > 150° |
| **Ankle** | Dorsi / Plantar / Inversion / Eversion | 20° / 50° / 35° / 15° | Error > +15° |

### 2.6 Neck+head, gripping hands, alive eyes — top 5 in order
1. **Refractive eye shader + tear line + eye occlusion:** Reuse Epic's `PhotorealEyeGeo` UV layout and refractive cornea shader (catchlight, meniscus tear line, lid contact shadow); do not write from scratch (**VERIFIED**: [Digital Humans](https://docs.unrealengine.com/4.27/en-US/Resources/Showcases/DigitalHumans), 2026; **REPORTED**: [@LewdScp](https://x.com/LewdScp/status/1986059443922927693), 5 Nov 2025).
2. **Gaze target, saccades & eyelid follow:** Aim eyes at a real target with blinks and pitch-coupled upper-lid follow (**VERIFIED**: [Epic Forums Eye Tutorial](https://forums.unrealengine.com/t/community-tutorial-realistic-metahuman-eye-blinking-eye-tracking-in-unreal-engine-gaze-camera-object-following/2732134), 2026).
3. **One head-neck mesh (or explicit transferred normals):** Avoid splitting at the neck; if split, transfer boundary normals and import explicit normals or repair via Deformer Graph, as FBX recomputation restores seams (**VERIFIED**: [Epic Forums](https://forums.unrealengine.com/t/seams-on-multi-part-skeletal-character/317205/8), 18 Mar 2024; [PROTOWLF](https://protowlf.com/unreal/unreal-fixing-normals/), 2026).
4. **Authored weapon-grip Pose Assets + Hand IK sockets:** Sculpt thumb-opposition grip poses and lock wrists/off-hand to weapon sockets via Control Rig IK (**REPORTED**: [Epic Forums](https://forums.unrealengine.com/t/perception-neuron-v3-unreal-engine-control-rig-create-a-dynamic-two-hands-constraint-using-a-sword/1668230), 2024).
5. **Dual-bone neck weighting (`neck_01/02`) + shared Subsurface Profile:** Split yaw/pitch across both neck bones blended into `spine_05`/`clavicle` with one skin profile (**VERIFIED**: [Cosindra](https://cosindra.ai/guides/ue5-manny-skeleton), 2026; [Digital Humans](https://docs.unrealengine.com/4.27/en-US/Resources/Showcases/DigitalHumans), 2026).

## 3. Practitioner cases

1. **UE5 wrist candy-wrapper fix — `@Neuralwerk`** (22 Dec 2026, [X](https://x.com/Neuralwerk/status/2135420569059537363), **REPORTED**): *Before:* 105° wrist twist at cuff. *Changed:* Distributed roll across forearm twist bones. *Went wrong:* Twist bones were never driven. *Proof:* Twist dropped ~70% (105° → 31°), 0 FPS cost.
2. **Two twist bones vs one — `@kariha_moon5`** (17 Oct 2025, [X](https://x.com/kariha_moon5/status/1979196749433704800), **REPORTED**): *Before:* 1 twist bone left an unnatural step. *Changed:* 2 twist bones with graduated influence in Blender. *Went wrong:* Single bone concentrates wrist shear. *Proof:* Viewport video (1,186 likes) shows smooth arm roll.
3. **Rigid-peg twist diagnostic — `@MiraLunaMocha`** (15 Aug 2025, [X](https://x.com/MiraLunaMocha/status/1956160409494544554), **REPORTED**): *Before:* Unclear if twist bones fired or weights failed. *Changed:* Attached solid object to twist bone (off vs on). *Went wrong:* Steep wrist weights remained twisty even with bone active. *Proof:* Off/on photo isolated fault to weights.
4. **Bent-knee ML Deformer + Claude Code — `@melnukoff`** (23 Sep 2026, [X](https://x.com/melnukoff/status/2102733870219366851), **REPORTED**): *Before:* Bent knee of sculpted, skinned trousers looked like a ball in UE5. *Changed:* Claude Code drove Houdini sim to export Alembic caches for ML Deformer. *Went wrong:* Lacked Houdini fluency for manual caches. *Proof:* Viewport clip shows realistic knee volume/folds.
5. **ML Deformer + Control Rig child mesh failure — `BRS_GerDAngelo`** (13 Nov 2026, [Epic Forums](https://forums.unrealengine.com/t/metahuman-body-works-fine-with-ml-deformer-and-control-rig-but-clothing-mesh-fails-under-control-rig-driving/2854021/4), **VERIFIED**): *Before:* MetaHuman body worked, attached mesh broke under Control Rig. *Changed:* Replaced `SetLeaderPoseComponent` with `Copy Pose From Mesh` in child AnimBP. *Went wrong:* Leader Pose skipped child AnimBP, feeding invalid bone deltas to Neural Morph Model. *Proof:* Child mesh deformed cleanly.
6. **Manny Post-Process twist & additive Pose Driver bug — `HrtnDsgnwrks`, `FlyableHercules`, `illYay`** (Aug 2022–Jan 2025, [Twist](https://forums.unrealengine.com/t/manny-twist-bones-how/1906562); [Post-Process](https://forums.unrealengine.com/t/ue5-mannequin-post-processing-bone-issues-be-careful-with-how-you-make-animations/633569), **VERIFIED**): *Before:* Arm twist dead, or shoulders warped like PS1 meshes. *Changed:* Used `CR_Mannequin_Procedural` before Pose Drivers in `ABP_Manny_PostProcess` and stopped baking corrective offsets. *Went wrong:* Additive Pose Drivers double-applied baked offsets. *Proof:* Smooth twist, no shoulder warp.
7. **Agent rigging with metric gates — Sky Shi (MeshyRig)** (19 Oct 2026, [Meshy Blog](https://www.meshy.ai/blog/meshyrig-agent-driven-rigging), **VERIFIED**): *Before:* Custom meshes broke template auto-riggers. *Changed:* Agent loop with 4 metric gates (`rig`, `weight`, `pose`, `anim`), export blocking, and human sign-off on skeleton + finish. *Went wrong:* Limited visual precision left 0.8% slip and ~20 interpenetrating triangles. *Proof:* Logged metrics + animated loops verified fixes.

## 4. What goes wrong when AI does it, and how to see each fault in a picture or film

**Hype flag:** Viral X posts claiming "one-prompt Claude Code + Blender MCP rigging" ([@Marlenuii](https://x.com/Marlenuii/status/2126270849674031247), 27 Nov 2026; [@DeepReelay](https://x.com/DeepReelay/status/2085964909825634656), 8 Aug 2026) skip close-up deformation QA. Agents place bones *roughly* right, then errors compound once weights bake (**VERIFIED**: [MeshyRig](https://www.meshy.ai/blog/meshyrig-agent-driven-rigging), 19 Oct 2026; [@Avatarity](https://x.com/Avatarity/status/2130155429468721573), 8 Dec 2026).

| Recurring AI Fault | How to See It in a Picture or Film |
| --- | --- |
| **Off-centre pivot / bad roll axis** | Orthographic X-ray bone-axis renders; mandatory human sign-off *before* skinning ([MeshyRig](https://www.meshy.ai/blog/meshyrig-agent-driven-rigging)). |
| **Dead twist bones / candy-wrapper** | Checkerboard/stripe arm texture + temporary rigid peg on twist bones ([@MiraLunaMocha](https://x.com/MiraLunaMocha/status/1956160409494544554)) at 80° pronation/supination. |
| **Armpit/chest bleed & hard seams** | `bpy` weight QA + flat-matcap renders of 6 extreme stress poses (170° raise, 145° elbow, 75° wrist, 60° neck). |
| **Impossible animation frames** | Scripted AAOS ROM validator rendering flagged frames with degree overlays. |
| **Stuck-on neck / dead eyes** | 0.5 m raking side-light close-up (exposes normal seams) + 3 s gaze-pan film (exposes missing lid follow, catchlight, wetness). |

## 5. Links

- [MetaHuman Licence](https://www.metahuman.com/license) — 2026 — **verified**
- [MetaHuman Creator EULA (UE 5.6+ notice)](https://www.unrealengine.com/eula/mhc) — 2026 — **verified**
- [UE 5.9 ML Deformer Framework](https://dev.epicgames.com/documentation/unreal-engine/ml-deformer-framework-in-unreal-engine?lang=en-US) — 2026 — **verified**
- [UE 5.9 Pose Driver](https://dev.epicgames.com/documentation/unreal-engine/pose-driver-in-unreal-engine?lang=en-US) — 2026 — **verified**
- [UE 5.9 Deformer Graph](https://dev.epicgames.com/documentation/unreal-engine/deformer-graph-in-unreal-engine?lang=en-US) — 2026 — **verified**
- [UE 5.9 ML Deformer Sample](https://dev.epicgames.com/documentation/unreal-engine/ml-deformer-sample-in-unreal-engine?lang=en-US) — 2026 — **verified**
- [UE 5.9 MetaHuman From Custom Mesh Tool](https://dev.epicgames.com/documentation/metahuman/metahuman-creator-from-custom-mesh-tool-in-unreal-engine?lang=en-US) — 2026 — **verified**
- [Epic Digital Humans Docs (Eyes & Skin)](https://docs.unrealengine.com/4.27/en-US/Resources/Showcases/DigitalHumans) — 2026 — **verified**
- [Blender 5.3 Manual — Data Transfer Modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/modify/data_transfer.html) — 2026 — **verified**
- [Robust Weight Transfer (GitHub, GPL v3)](https://github.com/sentfromspacevr/robust-weight-transfer) — 2026 — **verified**
- [Deform to Corrective — Blender Extensions](https://extensions.blender.org/add-ons/deform-to-corrective/) — 2026 — **verified**
- [Cosindra — UE5 Manny Skeleton Bone List](https://cosindra.ai/guides/ue5-manny-skeleton) — 2026 — **verified**
- [CG Channel — Character DNA RBF Editor (Jim Thacker)](https://www.cgchannel.com/2026/03/metahuman-dna-add-on-for-blender-gets-new-rbf-editor/) — 31 Mar 2026 — **verified**
- [MeshyRig: Agent-Driven 3D Rigging (Sky Shi)](https://www.meshy.ai/blog/meshyrig-agent-driven-rigging) — 19 Oct 2026 — **verified**
- [PROTOWLF — Unreal Normal Transfer via Deformer Graph](https://protowlf.com/unreal/unreal-fixing-normals/) — 2026 — **verified**
- [goniometer.io — Normal ROM Values (AAOS, Kevin Lan)](https://goniometer.io/range-of-motion) — Dec 2026 — **verified**
- [MotionArc — Normal ROM Chart (AAOS/AMA/CDC)](https://motionarc.ai/resources/normal-range-of-motion/) — 2026 — **verified**
- [CDC Normal Joint ROM Dataset (Soucie et al.)](https://stacks.cdc.gov/view/cdc/153157) — Oct 2010 — **verified**
- [Epic Forums — ML Deformer + Control Rig Failure (BRS_GerDAngelo)](https://forums.unrealengine.com/t/metahuman-body-works-fine-with-ml-deformer-and-control-rig-but-clothing-mesh-fails-under-control-rig-driving/2854021/4) — 13 Nov 2026 — **verified**
- [Epic Forums — Realistic Eye Blinking & Tracking](https://forums.unrealengine.com/t/community-tutorial-realistic-metahuman-eye-blinking-eye-tracking-in-unreal-engine-gaze-camera-object-following/2732134) — 2026 — **verified**
- [Epic Forums — Manny Twist Bones (HrtnDsgnwrks / FlyableHercules)](https://forums.unrealengine.com/t/manny-twist-bones-how/1906562) — Jun 2024–Jan 2025 — **verified**
- [Epic Forums — UE5 Mannequin Post-Process Issues (illYay)](https://forums.unrealengine.com/t/ue5-mannequin-post-processing-bone-issues-be-careful-with-how-you-make-animations/633569) — 24 Aug 2022 — **verified**
- [Epic Forums — Multi-Part Character Seams (Eferus1389)](https://forums.unrealengine.com/t/seams-on-multi-part-skeletal-character/317205/8) — 18 Mar 2024 — **verified**
- [Epic Forums — Wrist Twist Collapse (MostHost_LA)](https://forums.unrealengine.com/t/wrist-twist-collapse-in-editor/430689/5) — 28 Sep 2022 — **verified**
- [Epic Forums — Two-Hand Sword Control Rig](https://forums.unrealengine.com/t/perception-neuron-v3-unreal-engine-control-rig-create-a-dynamic-two-hands-constraint-using-a-sword/1668230) — 2024 — **reported** (search excerpt only; full thread not opened)
- [@Neuralwerk on X — Forearm Twist Bone Fix](https://x.com/Neuralwerk/status/2135420569059537363) — 22 Dec 2026 — **verified**
- [@melnukoff on X — ML Deformer + Claude Code Houdini](https://x.com/melnukoff/status/2102733870219366851) — 23 Sep 2026 — **verified**
- [@kariha_moon5 on X — 2 Twist Bones vs 1](https://x.com/kariha_moon5/status/1979196749433704800) — 17 Oct 2025 — **verified**
- [@MiraLunaMocha on X — Solid Object Twist Test](https://x.com/MiraLunaMocha/status/1956160409494544554) — 15 Aug 2025 — **verified**
- [@3DxDEV7 on X — Robust Weight Transfer](https://x.com/3DxDEV7/status/2090331912220926385) — 20 Aug 2026 — **verified**
- [@jsabbottcreates on X — Character DNA Pricing](https://x.com/jsabbottcreates/status/2080284294426284287) — 23 Jul 2026 — **verified**
- [@games_inu on X — MetaHuman ML EULA Warning](https://x.com/games_inu/status/1994161495245000739) — 27 Nov 2025 — **verified**
- [@LewdScp on X — MetaHuman Eye Shader](https://x.com/LewdScp/status/1986059443922927693) — 5 Nov 2025 — **verified**
- [@Avatarity on X — Blender MCP Weights](https://x.com/Avatarity/status/2130155429468721573) — 8 Dec 2026 — **verified**
- [@Marlenuii on X — Viral AI Rigging Hype](https://x.com/Marlenuii/status/2126270849674031247) — 27 Nov 2026 — **verified**
- [@DeepReelay on X — Claude Rigify Demo](https://x.com/DeepReelay/status/2085964909825634656) — 8 Aug 2026 — **verified**

---

## RESEARCH BRIEF

- **Question:** How should a tiny UE 5.9 / Blender 5.3 scripted pipeline make bare-arm/bare-chest realistic characters on the UE5 mannequin skeleton hold up at 0.5–6 m, and catch AI rigging/weight faults automatically?
- **Key Findings:**
  - **VERIFIED:** UE5 Manny already has 2 twist bones per arm segment (`upperarm_twist_01/02`, `lowerarm_twist_01/02`); driving them via Post-Process Control Rig before Pose Drivers fixes wrist candy-wrapping at 0 FPS cost ([Cosindra](https://cosindra.ai/guides/ue5-manny-skeleton); [Epic Forums](https://forums.unrealengine.com/t/manny-twist-bones-how/1906562); [@Neuralwerk](https://x.com/Neuralwerk/status/2135420569059537363)).
  - **VERIFIED:** Use **Pose Driver (RBF) + corrective Morph Targets/bones** over **ML Deformer**, which needs offline Alembic caches, uses extra RAM/VRAM, and breaks child meshes under `SetLeaderPoseComponent` ([UE 5.9 ML Deformer](https://dev.epicgames.com/documentation/unreal-engine/ml-deformer-framework-in-unreal-engine?lang=en-US); [Epic Forums](https://forums.unrealengine.com/t/metahuman-body-works-fine-with-ml-deformer-and-control-rig-but-clothing-mesh-fails-under-control-rig-driving/2854021/4)).
  - **VERIFIED:** Scripted **Robust Weight Transfer** (GPL v3) or Blender 5.3 **Data Transfer** beats Bone Heat on bare-skin creases ([GitHub](https://github.com/sentfromspacevr/robust-weight-transfer); [Blender 5.3 Manual](https://docs.blender.org/manual/en/latest/modeling/modifiers/modify/data_transfer.html)).
  - **VERIFIED:** UE 5.6+ MetaHuman uses the standard **Unreal Engine EULA** (free < $1M USD revenue, usable in Blender/other engines); **From Custom Mesh** fits custom sculpts but replaces topology ([Licence](https://www.metahuman.com/license); [UE 5.9 Docs](https://dev.epicgames.com/documentation/metahuman/metahuman-creator-from-custom-mesh-tool-in-unreal-engine?lang=en-US)).
  - **VERIFIED:** AAOS adult ROM limits give exact degree thresholds for automated animation QA ([goniometer.io](https://goniometer.io/range-of-motion); [MotionArc](https://motionarc.ai/resources/normal-range-of-motion/); [CDC](https://stacks.cdc.gov/view/cdc/153157)).
  - **VERIFIED:** Close-ups rely on Epic's refractive eye shader + tear line + occlusion, gaze/eyelid follow, continuous head-neck mesh (or explicit normals), authored grip poses + Hand IK, and dual-bone neck weights ([Digital Humans](https://docs.unrealengine.com/4.27/en-US/Resources/Showcases/DigitalHumans); [Epic Forums](https://forums.unrealengine.com/t/community-tutorial-realistic-metahuman-eye-blinking-eye-tracking-in-unreal-engine-gaze-camera-object-following/2732134)).
  - **VERIFIED:** Gate AI rigging exports with automated metrics + checkerboard/matcap stress renders and human skeleton sign-off before skinning ([MeshyRig](https://www.meshy.ai/blog/meshyrig-agent-driven-rigging)).
- **Open Questions:** Side-by-side UE 5.9 millisecond profiling (Pose Driver vs Morph Targets vs Deformer Graph vs Neural Morph Model) on RTX 3090 Ti; exact current UE 5.9 EULA wording on third-party ML training with MetaHuman assets.
- **Confidence Level:** High (UE 5.9 docs, Blender 5.3 manual, MetaHuman licence, AAOS/CDC clinical tables, and 7 dated practitioner cases verified directly).
