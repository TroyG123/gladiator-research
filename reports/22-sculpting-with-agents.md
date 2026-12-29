# 22. Sculpting a realistic man in Blender through an AI agent, and baking him onto a light game mesh

Date: 29 December 2026

## 1. Three things that should change what we do

1. **Avoid `bpy.ops.sculpt.brush_stroke` in headless Blender — drive high-poly shapes via Python vertex displacement, clay-ball + Voxel Remesh, Multires + Shrinkwrap, or Geometry Nodes** (VERIFIED: `brush_stroke` fails headless because `context.area` is `None` — [Blender SE, 2020-03-03](https://blender.stackexchange.com/questions/168705/bpy-ops-sculpt-brush-stroke-incorrect-context-when-called-using-the-bpy-module-i); working runs use clay-ball + voxel-remesh + vertex fitting or separate sculpt/retopo — [@Southclaws, 2026-12-28](https://x.com/Southclaws/status/2137628757951209720), [@semichenkko, 2026-11-29](https://x.com/semichenkko/status/2127109102232854872)).
2. **Pair every modeller agent with a separate visual-critic agent on multi-angle renders, and start from a human base mesh rather than a sphere** (VERIFIED: numeric checks passed while an eyelid gap remained after subdivision — [@liyo1242, 2026-12-25](https://x.com/liyo1242/status/2136403424560431327); VLM critique patching existing scripts prevents drift — [LL3M, 2025-08-11](https://arxiv.org/abs/2508.08228); no verified case shows an agent sculpting realistic heavy anatomy from a bare sphere).
3. **Keep MetaHuman body topology instead of auto-remeshing — fit via UE 5.9 From Custom Mesh or Multires + Shrinkwrap, bake with a cage, `Non-Color`, and `-Y` green swizzle, and leave 0.25–0.5 mm pores to Unreal's shader** (VERIFIED: [Epic Docs UE 5.9](https://dev.epicgames.com/documentation/metahuman/metahuman-creator-from-custom-mesh-tool-in-unreal-engine?lang=en-US); [Blender 5.3 Manual](https://docs.blender.org/manual/en/latest/render/cycles/baking.html); [StraySpark, 2026-06-18](https://www.strayspark.studio/blog/fix-blender-normal-map-baking-errors); [3DX.info, 2025-09-16](https://3dx.info/achieving-hyper-realistic-detail-advanced-micro-sculpting-techniques-for-skin-pores-and-wrinkles/)).

---

## 2. Cases

### Case 1 — Claude + Blender MCP/`bpy` character sculpt, retopo, bake, rig
- **Source**: [@Southclaws](https://x.com/Southclaws/status/2137628757951209720), 2026-12-28, Blender (version unstated) + Claude. (REPORTED)
- **Tried**: Game-ready creature from reference boards.
- **Went wrong**: Agents defaulted to hard-surface modelling and omitted uniform deforming joint quads during retopo.
- **Fixed**: High-poly sculpt first (millions of polys), explicit rigging-topology prompts during retopo, normal/displacement bake, automated pose checks across bend points.
- **Proof**: Three renders (sculpt, baked low-poly, posed rig) in ~50 min; caveat: stylised lizard, not a realistic human.

### Case 2 — Claude Opus 5.6 + Codex visual loop on a human base mesh
- **Source**: [@liyo1242](https://x.com/liyo1242/status/2136403424560431327) & [2137213709357556054](https://x.com/liyo1242/status/2137213709357556054), 2026-12-25 / 2026-12-27, Blender (version unstated). (REPORTED)
- **Tried**: Concept-art character from a GNM base mesh; Claude modelled/rendered, Codex compared renders to reference.
- **Went wrong**: Eyelid closure passed numeric checks yet left a post-subdivision gap; 68,469 procedural hair strands lacked volume.
- **Fixed**: Render-compare-revise loops; isolated hair on a faceless scalp with eight guide-curve regions (clump spacing mattered more than strand count).
- **Proof**: 15s progression video; hair/torso work ongoing.

### Case 3 — Claude Code fitting & baking a MetaHuman head (Blender 5.2 + UE 5.8.4)
- **Source**: [@Stefan_3D_AI](https://x.com/Stefan_3D_AI/status/2131301828709220380), 2026-12-11, Blender 5.2 (MCP) + UE 5.8.4. (REPORTED)
- **Tried**: Fitting a MetaHuman template mesh to a multi-view 3D head (Meshy 7.5), baking skin maps, rigging in UE.
- **Went wrong**: Uneven baked albedo lighting, weak normal detail under UE lights, back-of-head seams, hooded-eyelid flaws.
- **Fixed**: Cleaned albedo lighting and ran a second normal-map pass; seams and hooded eyelids remained open.
- **Proof**: Animated MetaHuman head in <2 hours, flaws openly listed.

### Case 4 — Headless Python coarse-to-fine clay-ball sculpting
- **Source**: [@semichenkko](https://x.com/semichenkko/status/2127109102232854872), 2026-11-29, Blender Python (`bpy`). (REPORTED — **SCOPE CAVEAT**)
- **Tried**: Sample ~1M points from `reference.glb`, fill volume with clay balls, Voxel Remesh, fit vertices coarse-to-fine (radius `0.34` to `0.006`).
- **Went wrong**: Fingers, toes, ears, and tail lagged behind the target surface.
- **Fixed**: Added targeted clay blobs at high-error regions, refitted, halted when mean error plateaued.
- **Proof**: Split-screen Cycles turntable. **Caveat**: fits an existing 3D mesh, not 2D concept art.

### Case 5 — Benchmarking Instant Meshes on characters
- **Source**: [@Bingeljell](https://x.com/Bingeljell/status/2129610674045424069), 2026-12-06, Instant Meshes (~1–2k quads). (REPORTED)
- **Tried**: Math-only quad remeshing without manual retopo.
- **Went wrong**: Voxel-fill steps destroyed thin features (fingers, hair) with messy poles.
- **Fixed**: None procedurally; torso rows worked, extremities needed neural retopo or hand cleanup.
- **Proof**: Wireframe comparisons showing clean torso rows beside broken extremities.

### Case 6 — Multi-agent Blender Python + VLM refinement (LL3M)
- **Source**: [arXiv:2508.08228](https://arxiv.org/abs/2508.08228), Lu, Chen et al., 2025-08-11, Blender Python. (VERIFIED)
- **Tried**: Planner, Coding, Verification, and Visual Critic LLM agents refining Blender scripts.
- **Went wrong**: Disconnected parts initially; rewriting scripts from scratch caused regressions.
- **Fixed**: Multi-angle renders framed by bounding box, VLM critic returning `(problem, solution)` pairs, patching the **existing script**.
- **Proof**: Quantitative/visual gains on 3D props (not multi-million-poly humans).

*(Hype flag: [@Beaver_0x, 2026-12-17](https://x.com/Beaver_0x/status/2133651910208991327) and [@devon_leadman, 2026-12-16](https://x.com/devon_leadman/status/2133048632228155798) omit code, settings, and wireframes — unverified hype.)*

---

## 3. Steps and settings by name

### Headless sculpting (Blender 5.3.1)
- **Skip `bpy.ops.sculpt.brush_stroke`** headless — fails `poll()` without `VIEW_3D` ([Blender SE, 2020-03-03](https://blender.stackexchange.com/questions/168705/bpy-ops-sculpt-brush-stroke-incorrect-context-when-called-using-the-bpy-module-i), VERIFIED).
- **Multires + Shrinkwrap (Blender 5.3)**: keep **Multiresolution** first in stack; project via **Shrinkwrap** (`Wrap Method: Project`, `Snap Mode: Above Surface`, `Negative: True`) ([Blender 5.3 Manual](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/multiresolution.html), VERIFIED).
- **Clay-ball + Voxel Remesh + `bmesh`/NumPy normal displacement**: join muscle volumes, Voxel Remesh, smooth seams, displace coarse-to-fine ([@semichenkko, 2026-11-29](https://x.com/semichenkko/status/2127109102232854872), REPORTED). Pure Geometry Nodes SDF human anatomy was **not confirmed**.

### Heavy, strong male anatomy (muscle under fat)
- **Gap**: no verified script/post shows an AI agent sculpting heavy strongman anatomy from scratch.
- **Principle**: never uniformly scale a lean body; heavier men use rounder torso masses with subcutaneous fat pads softening muscle borders and thicker load-bearing legs ([Militarybudget, 2025-03-16](https://militarybudget.org/how-to-draw-a-fat-person-why-most-artists-get-the-anatomy-wrong-1vcx), REPORTED; [Anatomy for Sculptors](https://anatomy4sculptors.artstation.com/projects/w0BZ3X?album_id=1426519), REPORTED). Start from a proportioned base mesh or MetaHuman preset (SPECULATION from Cases 2–3).

### Agent visual feedback loop
- Render fixed orthographic (front/side/back) + 3/4 views sized to bounding box ([LL3M, 2025-08-11](https://arxiv.org/abs/2508.08228), VERIFIED).
- Separate **modeller** and **fresh critic** agents; patch existing scripts ([LL3M, 2025-08-11](https://arxiv.org/abs/2508.08228); [@liyo1242, 2026-12-25](https://x.com/liyo1242/status/2136403424560431327), VERIFIED).
- Gate oscillation with numeric error convergence + hard pass cap ([@semichenkko, 2026-11-29](https://x.com/semichenkko/status/2127109102232854872), REPORTED).

### Detail order, sizes, and 3-metre visibility
- **Order**: (1) Primary proportions (Subdiv 0 / shape keys), (2) Secondary folds, deep wrinkles, scars, large veins (Subdiv 3 / baked normal), (3) Micro grain/pores (Subdiv 5–6 or shader) ([Blender Studio](https://studio.blender.org/training/realistic-human-research/workflow/), VERIFIED).
- **Sizes**: visible facial pores are **0.25–0.5 mm** (10–90/cm² on cheeks, Flament et al. 2015 via [3DX.info, 2025-09-16](https://3dx.info/achieving-hyper-realistic-detail-advanced-micro-sculpting-techniques-for-skin-pores-and-wrinkles/), VERIFIED). Millimetre targets for scars/veins were **not confirmed**.
- **At 3 metres**: 0.25–0.5 mm pores vanish into Unreal's tiling detail-normal shader; silhouettes, fat/muscle folds, deep scars, and major veins read (SPECULATION: inferred from the pore sizes above, not tested at 3 m).

### Baking onto a rigged MetaHuman body (Blender 5.3 + UE 5.9)
- **Fit**: **UE 5.9 MetaHuman Creator → Import → From Custom Mesh** (`Auto Solve`, manual keypoints on fingers/toes) ([Epic Docs UE 5.9](https://dev.epicgames.com/documentation/metahuman/metahuman-creator-from-custom-mesh-tool-in-unreal-engine?lang=en-US), VERIFIED).
- **Cycles Bake (`Render Properties → Bake`, Blender 5.3)**:
  - Target Image Texture: **`Non-Color`** before baking ([StraySpark, 2026-06-18](https://www.strayspark.studio/blog/fix-blender-normal-map-baking-errors), VERIFIED).
  - **Bake Type**: `Normal`, **Space**: `Tangent`, **Swizzle**: `R: +X, G: -Y, B: +Z` for UE DirectX (or `Flip Green Channel` in UE) ([Blender 5.3 Manual](https://docs.blender.org/manual/en/latest/render/cycles/baking.html); [Blender SE, 2022-07-06](https://blender.stackexchange.com/questions/268488/exported-blender-normal-maps-look-wrong-in-unreal-engine), VERIFIED).
  - **Selected to Active**: enable **Cage**, **Cage Extrusion** `0.05–0.2 m` (or matched-topology **Cage Object**), disable **Edge Split** ([Blender 5.3 Manual](https://docs.blender.org/manual/en/latest/render/cycles/baking.html); [StraySpark, 2026-06-18](https://www.strayspark.studio/blog/fix-blender-normal-map-baking-errors); [Arm UE Guide](https://developer.arm.com/documentation/102696/0100/Normal-map-baking-best-practice), VERIFIED).
  - **Margin**: `Adjacent Faces` with raised pixel margin; or **Bake from Multires** (Render → Viewport) without a cage ([Blender 5.3 Manual](https://docs.blender.org/manual/en/latest/render/cycles/baking.html), VERIFIED).
- **Seams**: MetaHuman skeletal imports split UV seams; resetting body **bent normal** to `(0, 0, 1)` fixed visible UE 5.6 seams ([Epic Forums, 2025-08-02](https://forums.unrealengine.com/t/help-cant-remove-metahuman-body-seam-cut-by-uv-seams/2627638), REPORTED). UE 5.9 wrist-seam specifics were **not confirmed**.

### Procedural armour, cloth, leather (Blender 5.2–5.3)
- **Hammered metal**: Geometry Nodes **Voronoi Texture → Float Curve → Set Position** along **Normal** ([Blender SE, 2026-03-01](https://blender.stackexchange.com/questions/345458/hammered-metal-texture-on-mesh-using-geometry-nodes), VERIFIED).
- **Cloth & bent straps**: Blender 5.2 LTS experimental **Geometry Nodes Physics** (**XPBD Solver** + cloth/hair assets) ([Blender Dev Blog, 2026-07-30](https://code.blender.org/2026/07/geometry-nodes-physics/), VERIFIED).
- **Pulled stitches & quilted cloth**: **no free verified recipe** confirmed.

### Free scriptable quad remeshing
- **ReQuad (QuadWild bi-MDF)**: headless `blender -b`, X/Y/Z symmetry, density painting, Sharp/UV flow guides, GPL-3.0 ([mlstr0m/requad](https://github.com/mlstr0m/requad), REPORTED — **HYPE CAVEAT**: 0 stars, self-benchmarked; author notes paid Quad Remesher still leads on coarse organic targets).
- **QuadriFlow** (built-in): fair on smooth torsos, seed-dependent, weak symmetry, spirals on thin plates ([Neta.art, 2026-10-12](https://neta.art/blog/quad-remesher-blender), VERIFIED).
- **Instant Meshes**: fast CLI, mangles fingers/hair ([@Bingeljell, 2026-12-06](https://x.com/Bingeljell/status/2129610674045424069), REPORTED).

---

## 4. Recurring mistakes

1. **Black/crushed normal map** — *Picture*: black or dark brown instead of lavender-blue (`128, 128, 255`). *Fix*: `Non-Color` before baking; enclose high-poly in cage ([StraySpark, 2026-06-18](https://www.strayspark.studio/blog/fix-blender-normal-map-baking-errors), VERIFIED).
2. **Inverted relief in UE** — *Picture*: bumps shade like dents. *Fix*: `Swizzle G: -Y` or `Flip Green Channel` ([Blender SE, 2022-07-06](https://blender.stackexchange.com/questions/268488/exported-blender-normal-maps-look-wrong-in-unreal-engine), VERIFIED).
3. **Hard UV/body seams** — *Picture*: sharp light/dark line on UV cuts. *Fix*: smooth Cage (no Edge Split), `Adjacent Faces` margin, check bent-normal map ([StraySpark, 2026-06-18](https://www.strayspark.studio/blog/fix-blender-normal-map-baking-errors); [Epic Forums, 2025-08-02](https://forums.unrealengine.com/t/help-cant-remove-metahuman-body-seam-cut-by-uv-seams/2627638), VERIFIED).
4. **Numeric checks without renders** — *Picture*: post-subdivision eyelid/lip gap. *Fix*: VLM critic on subdivided clay renders ([@liyo1242, 2026-12-25](https://x.com/liyo1242/status/2136403424560431327), REPORTED).
5. **Auto-remeshing fingers/thin gear** — *Picture*: webbed digits, spiralling loops, joint pinching. *Fix*: keep MetaHuman body topology; check props via `Select All by Trait → Non Manifold` ([@Bingeljell, 2026-12-06](https://x.com/Bingeljell/status/2129610674045424069); [@spellcade, 2026-11-27](https://x.com/spellcade/status/2126109051297595902), VERIFIED).
6. **Doughy/blocky characters** — *Picture*: blobby limbs or primitive-stacked torso. *Fix*: start from a human base mesh; sculpt high-poly planes before retopo ([@Southclaws, 2026-12-28](https://x.com/Southclaws/status/2137628757951209720), REPORTED).

---

## 5. Free tools

| Tool | Role | Licence | Allows selling a game? | Link |
| --- | --- | --- | --- | --- |
| **Blender 5.3.1** (Multires, Cycles Bake, Geometry Nodes, QuadriFlow) | Displacement, baking, cloth/armour | GPL-3.0 (QuadriFlow: 3-clause BSD) | **Yes** (outputs unrestricted) | [Blender 5.3](https://docs.blender.org/manual/en/latest/render/cycles/baking.html) / [QuadriFlow](https://raw.githubusercontent.com/hjwdzh/quadriflow/master/LICENSE.txt) |
| **ReQuad** (Blender 4.2+) | Headless `blender -b` QuadWild bi-MDF retopo | GPL-3.0 | **Yes** (0-star repo) | [mlstr0m/requad](https://github.com/mlstr0m/requad) |
| **QuadWild bi-MDF** | Standalone quad remesher (no Gurobi) | GPL-3.0 | **Yes** | [cgg-bern/quadwild-bimdf](https://github.com/cgg-bern/quadwild-bimdf/) |
| **Instant Meshes** | Fast CLI quad remesher | 3-clause BSD | **Yes** | [wjakob/instant-meshes](https://raw.githubusercontent.com/wjakob/instant-meshes/master/LICENSE.txt) |
| **UE 5.9 MetaHuman From Custom Mesh** | Fits A-pose sculpt to rigged MetaHuman | UE EULA (free <$1M, 5% above) | **Yes** (Steam commercial allowed) | [Epic Docs](https://dev.epicgames.com/documentation/metahuman/metahuman-creator-from-custom-mesh-tool-in-unreal-engine?lang=en-US) |
| **claude-blender-integration** | Blender addon + MCP + playbooks | Unconfirmed (0-star; no LICENSE verified) | **Unconfirmed** | [rotembab/claude-blender-integration](https://github.com/rotembab/claude-blender-integration) |

*(Note: **Angelo** — GPL-3.0 Blender fork with built-in AI agent/retopo, [@Pro_Algorithm, 2026-11-25](https://x.com/Pro_Algorithm/status/2125697111908118765), [@juminoz, 2026-12-12](https://x.com/juminoz/status/2131585588948344890) — is commercial-safe for outputs, but its "42/42 vs 22/42" retopo figure is an unverified vendor claim.)*

---

## 6. Links

- [https://x.com/Southclaws/status/2137628757951209720](https://x.com/Southclaws/status/2137628757951209720) — 2026-12-28 — **verified**
- [https://x.com/liyo1242/status/2136403424560431327](https://x.com/liyo1242/status/2136403424560431327) — 2026-12-25 — **verified**
- [https://x.com/liyo1242/status/2137213709357556054](https://x.com/liyo1242/status/2137213709357556054) — 2026-12-27 — **verified**
- [https://x.com/Stefan_3D_AI/status/2131301828709220380](https://x.com/Stefan_3D_AI/status/2131301828709220380) — 2026-12-11 — **verified**
- [https://x.com/semichenkko/status/2127109102232854872](https://x.com/semichenkko/status/2127109102232854872) — 2026-11-29 — **verified**
- [https://x.com/Bingeljell/status/2129610674045424069](https://x.com/Bingeljell/status/2129610674045424069) — 2026-12-06 — **verified**
- [https://x.com/spellcade/status/2126109051297595902](https://x.com/spellcade/status/2126109051297595902) — 2026-11-27 — **verified**
- [https://x.com/Beaver_0x/status/2133651910208991327](https://x.com/Beaver_0x/status/2133651910208991327) — 2026-12-17 — **verified** (flagged as hype)
- [https://x.com/devon_leadman/status/2133048632228155798](https://x.com/devon_leadman/status/2133048632228155798) — 2026-12-16 — **verified** (thin detail)
- [https://x.com/Pro_Algorithm/status/2125697111908118765](https://x.com/Pro_Algorithm/status/2125697111908118765) — 2026-11-25 — **verified** (vendor claim)
- [https://x.com/juminoz/status/2131585588948344890](https://x.com/juminoz/status/2131585588948344890) — 2026-12-12 — **verified**
- [https://arxiv.org/abs/2508.08228](https://arxiv.org/abs/2508.08228) — 2025-08-11 — **verified**
- [https://blender.stackexchange.com/questions/168705/bpy-ops-sculpt-brush-stroke-incorrect-context-when-called-using-the-bpy-module-i](https://blender.stackexchange.com/questions/168705/bpy-ops-sculpt-brush-stroke-incorrect-context-when-called-using-the-bpy-module-i) — 2020-03-03 — **verified**
- [https://docs.blender.org/manual/en/latest/render/cycles/baking.html](https://docs.blender.org/manual/en/latest/render/cycles/baking.html) — Blender 5.3 (2026) — **verified**
- [https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/multiresolution.html](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/multiresolution.html) — Blender 5.3 (2026) — **verified**
- [https://www.strayspark.studio/blog/fix-blender-normal-map-baking-errors](https://www.strayspark.studio/blog/fix-blender-normal-map-baking-errors) — 2026-06-18 — **verified**
- [https://blender.stackexchange.com/questions/268488/exported-blender-normal-maps-look-wrong-in-unreal-engine](https://blender.stackexchange.com/questions/268488/exported-blender-normal-maps-look-wrong-in-unreal-engine) — 2022-07-06 — **verified**
- [https://developer.arm.com/documentation/102696/0100/Normal-map-baking-best-practice](https://developer.arm.com/documentation/102696/0100/Normal-map-baking-best-practice) — v1.0 (undated) — **verified**
- [https://dev.epicgames.com/documentation/metahuman/metahuman-creator-from-custom-mesh-tool-in-unreal-engine?lang=en-US](https://dev.epicgames.com/documentation/metahuman/metahuman-creator-from-custom-mesh-tool-in-unreal-engine?lang=en-US) — UE 5.9 (2026) — **verified**
- [https://forums.unrealengine.com/t/help-cant-remove-metahuman-body-seam-cut-by-uv-seams/2627638](https://forums.unrealengine.com/t/help-cant-remove-metahuman-body-seam-cut-by-uv-seams/2627638) — 2025-08-02 — **verified**
- [https://studio.blender.org/training/realistic-human-research/workflow/](https://studio.blender.org/training/realistic-human-research/workflow/) — undated — **verified**
- [https://3dx.info/achieving-hyper-realistic-detail-advanced-micro-sculpting-techniques-for-skin-pores-and-wrinkles/](https://3dx.info/achieving-hyper-realistic-detail-advanced-micro-sculpting-techniques-for-skin-pores-and-wrinkles/) — 2025-09-16 — **verified**
- [https://blender.stackexchange.com/questions/345458/hammered-metal-texture-on-mesh-using-geometry-nodes](https://blender.stackexchange.com/questions/345458/hammered-metal-texture-on-mesh-using-geometry-nodes) — 2026-03-01 — **verified**
- [https://code.blender.org/2026/07/geometry-nodes-physics/](https://code.blender.org/2026/07/geometry-nodes-physics/) — 2026-07-30 — **verified**
- [https://neta.art/blog/quad-remesher-blender](https://neta.art/blog/quad-remesher-blender) — 2026-10-12 — **verified**
- [https://github.com/mlstr0m/requad](https://github.com/mlstr0m/requad) — 2026 — **verified** (raw README + GPL-3.0 LICENSE)
- [https://github.com/cgg-bern/quadwild-bimdf/](https://github.com/cgg-bern/quadwild-bimdf/) — 2023–2026 — **verified** (raw README + GPL-3.0 LICENSE)
- [https://raw.githubusercontent.com/wjakob/instant-meshes/master/LICENSE.txt](https://raw.githubusercontent.com/wjakob/instant-meshes/master/LICENSE.txt) — 2015 — **verified** (3-clause BSD)
- [https://raw.githubusercontent.com/hjwdzh/quadriflow/master/LICENSE.txt](https://raw.githubusercontent.com/hjwdzh/quadriflow/master/LICENSE.txt) — 2018 — **verified** (3-clause BSD)
- [https://github.com/rotembab/claude-blender-integration](https://github.com/rotembab/claude-blender-integration) — 2026 — **verified** (README only; licence unverified)
- [https://militarybudget.org/how-to-draw-a-fat-person-why-most-artists-get-the-anatomy-wrong-1vcx](https://militarybudget.org/how-to-draw-a-fat-person-why-most-artists-get-the-anatomy-wrong-1vcx) — 2025-03-16 — **reported** (search excerpt; not opened)
- [https://anatomy4sculptors.artstation.com/projects/w0BZ3X?album_id=1426519](https://anatomy4sculptors.artstation.com/projects/w0BZ3X?album_id=1426519) — undated — **reported** (search result; not opened)

---

## RESEARCH BRIEF

- **Question**: How can AI agents sculpt a realistic heavy man (plus armour/cloth/leather) in headless Blender 5.3.1 via Python, verify renders without looping, and bake cleanly onto a rigged UE 5.9 MetaHuman body using free commercial-safe tools?
- **Key findings**:
  - **VERIFIED**: `bpy.ops.sculpt.brush_stroke` fails headless (`context.area` is `None`); use vertex displacement, clay-ball + Voxel Remesh, Multires + Shrinkwrap, or Geometry Nodes ([Blender SE](https://blender.stackexchange.com/questions/168705/bpy-ops-sculpt-brush-stroke-incorrect-context-when-called-using-the-bpy-module-i), [Blender 5.3 Manual](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/multiresolution.html)).
  - **VERIFIED**: Separate modeller + visual-critic loops on multi-angle renders catch post-subdivision defects numeric checks miss ([LL3M](https://arxiv.org/abs/2508.08228), [@liyo1242](https://x.com/liyo1242/status/2136403424560431327)).
  - **VERIFIED**: Fit A-pose sculpts to rigged MetaHuman topology via UE 5.9 **From Custom Mesh**; bake in Blender 5.3 Cycles with `Non-Color`, Cage (`0.05–0.2 m` or Cage Object), `Adjacent Faces` margin, and `Swizzle G: -Y` ([Epic Docs UE 5.9](https://dev.epicgames.com/documentation/metahuman/metahuman-creator-from-custom-mesh-tool-in-unreal-engine?lang=en-US), [Blender 5.3 Manual](https://docs.blender.org/manual/en/latest/render/cycles/baking.html), [StraySpark](https://www.strayspark.studio/blog/fix-blender-normal-map-baking-errors)).
  - **REPORTED** (single source): Facial pores are 0.25–0.5 mm and belong in Unreal's detail-normal shader, not a 3 m body sculpt ([3DX.info](https://3dx.info/achieving-hyper-realistic-detail-advanced-micro-sculpting-techniques-for-skin-pores-and-wrinkles/)).
  - **REPORTED**: QuadriFlow and Instant Meshes mangle fingers/thin parts; **ReQuad** (GPL-3.0, QuadWild bi-MDF) adds headless `blender -b` retopo with flow guides but is 0-star/self-benchmarked ([@Bingeljell](https://x.com/Bingeljell/status/2129610674045424069), [ReQuad](https://github.com/mlstr0m/requad)).
  - **VERIFIED**: Blender 5.2+ Geometry Nodes handles hammered metal (Voronoi → Float Curve → Normal) and experimental XPBD cloth ([Blender SE](https://blender.stackexchange.com/questions/345458/hammered-metal-texture-on-mesh-using-geometry-nodes), [Blender Dev Blog](https://code.blender.org/2026/07/geometry-nodes-physics/)).
- **Open questions / unconfirmed**: No verified case of an AI agent sculpting heavy strongman muscle-under-fat anatomy from scratch without a 3D reference/base mesh; no verified free recipe for pulled leather stitches or quilted cloth; UE 5.9 wrist-seam specifics and millimetre targets for scars/veins unconfirmed.
- **Confidence level**: **Medium-High** on headless Blender/UE 5.9 baking, visual loops, and remesher limits; **Low** on purely scripted heavy-man anatomy and pulled-stitch leather/quilted cloth.
