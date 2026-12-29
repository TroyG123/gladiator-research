# 25 – Best new posts of the day, 29 December 2026, noon

Searched 29 Dec 2026, 11:38–11:55 GMT. Part A covers posts since report 23 (about 01:30 GMT). Part B goes back to 1 July 2026. *Verified* links were opened and checked. Videos not watched; Reddit not searched.

## What should change

1. **Check which way MetaHuman bodies face before trusting agent-built walking.** A crowd walked 90° off its path because the body faces +Y and the actor faces +X. After the fix, walking direction measured from the feet was within 4° ([A2](https://secondchancegame.com/devlog/2026-12-28-walking-on-the-spot), 28 Dec). **REPORTED**
2. **A wounded walk can be a small layer on top of the healthy walk.** One worked example gives exact pelvis offsets, 0.5 s fades and one failure: feet sink without Leg IK ([B2a](https://dtf.ru/gamedev/5222994-sozdanie-animacii-ranenogo-personazha-v-unreal-engine), 4 Aug). **REPORTED**: a tutorial, with no player feedback.
3. **For the shoulder camera, posts deal with what blocks the view, not with moving the camera sideways.** No post gives a sideways offset or player reactions to one. **SPECULATION**: this questions the brief's assumption.

## Posts

**A1. Effects, AI agent.** BigdreamVFX, 28 Dec 12:57 GMT; UE5 (minor version not stated); Claude Opus 5.6. [Post](https://x.com/BigdreamVFX/status/2137533278014066696) *verified*. **REPORTED.**
- Posted before report 23 but not in it.
- What they did: turned a Kling 4.5 effect video into Gaussian splats, about 9,500 per frame and 810,000 in total, then baked the hits and explosions to flipbooks played in Niagara.
- What went wrong: live splats cost too much.
- How it was measured: translucency fell from 2.2 to 0.5 ms on average and from 6.8 to 1.7 ms at peak (1080p, RTX 4070, four targets).
- Still wrong: the 480p source looks soft.
- **Hype flag:** stylised, and the numbers are the author's own.

**A2. Animation, AI agent.** Second Chance devlog, 28 Dec; UE 5.8; Claude Code Opus 5.6 plans and Sonnet 5.6 does the work. [Post](https://secondchancegame.com/devlog/2026-12-28-walking-on-the-spot) *verified*. **REPORTED.**
- What went wrong: the crowd seemed to be "walking on the spot". Bodies were turned 90° from the direction of travel.
- How they fixed it: the body is rotated under the actor once, when it spawns.
- How it was checked: walking direction measured from the planted feet was within 4°.

**B1. Blood, sand and dust.** Nothing met the bar.
- Closest: delaigrodela, 11 Aug, UE5. [Post](https://x.com/delaigrodela/status/2087189141414891672) *verified*. **REPORTED.** Niagara impact dust with a Masked blend mode, with Distance To Nearest Surface driving the opacity mask. It describes no failure and gives no sizes.

**B2a. Wounded walk.** Andrey Baronov on DTF, "4 Aug" (no year shown, 2026 assumed); UE version not stated; uses Motion Matching. [Article](https://dtf.ru/gamedev/5222994-sozdanie-animacii-ranenogo-personazha-v-unreal-engine) *verified*. **REPORTED.**
- Arms and shoulders come from a wounded clip, layered from both clavicles (blend depth 1).
- The pelvis is lowered by 9.
- On right-foot contact (marker within 0.4 s), the pelvis moves X −15 and rotates 5° on Y and 5° on Z.
- On left-foot contact, it moves Z −6 and rotates 5° on X, −7° on Y and −5° on Z.
- Each offset fades in and out over 0.5 s. Dead Blending smooths the switch between walks.
- What went wrong: without Leg IK the character sinks into the floor.
- It does not say how much is too much.

**B2b. Wounded pose, AI agent.** Second Chance, 31 Oct devlog (on X 6 Nov); UE 5.8. [Devlog](https://secondchancegame.com/devlog/2026-10-31-residents-only) *verified*, [X](https://x.com/SecondChanceGme/status/2118640321655435771) *verified*. **REPORTED.**
- What went wrong: an injured clip was assigned, but the body stood in its reference pose. Its tick was off, and the pose was applied 1.3 s before the body spawned.
- How they fixed it: re-apply the pose when the body arrives, and switch the tick back on.
- Result: the body lies down with the pelvis 14 cm off the road. This is a lying pose, not a walk.

**B3a. Close-quarters camera.** fly_sandal, 13 Dec, UE5. [Post](https://x.com/fly_sandal/status/2132082435760574840) *verified*. **REPORTED.**
- What went wrong: the camera snapped in tight spaces.
- How they fixed it: camera collision off, plus an occlusion mask on walls, only when enemies are close.
- No values or player feedback given.

**B3b. Shoulder camera.** Prayers from the Abyss (frenzytimes), itch.io, 3 Sep. [Devlog](https://itch.io/t/6890841/testing-3rd-person-over-the-shoulder-camera-mercenaries-wave-mode) *verified*. **REPORTED.**
- What went wrong: a mix of fixed and shoulder cameras "didn't feel smooth or consistent".
- What they chose: a tight shoulder camera, which felt "more reactive and tense".
- A shooter. It gives no offsets and has no player replies.

## Couldn't find or confirm

- Sideways camera offsets, whether they apply during blows or all the time, and player reactions (dizziness, hero leaving the frame).
- Blood or dust that reads at about 5 m on ground of the same colour, with values.
- Where a limp starts to look drunk.
- The DTF article's year.

## RESEARCH BRIEF

**Question:** What is new since report 23 from AI-agent and Unreal developers? And over the last six months: readable blood and dust on hits, wounded walking, and close shoulder cameras.

**Key findings:**
- REPORTED: MetaHuman bodies face +Y and actors face +X. An agent-built crowd walked 90° off until bodies were rotated at spawn; walking direction then checked to within 4° ([28 Dec](https://secondchancegame.com/devlog/2026-12-28-walking-on-the-spot)).
- REPORTED: splat effects baked to flipbooks cut translucency cost from 2.2 to 0.5 ms on average and from 6.8 to 1.7 ms at peak on an RTX 4070. The effect is stylised ([28 Dec](https://x.com/BigdreamVFX/status/2137533278014066696)).
- REPORTED: a wounded walk built as a layer, with set pelvis offsets and 0.5 s fades; Leg IK is needed ([4 Aug](https://dtf.ru/gamedev/5222994-sozdanie-animacii-ranenogo-personazha-v-unreal-engine)).
- REPORTED: an injured pose failed because its tick was off and the pose was applied before the body spawned ([31 Oct](https://secondchancegame.com/devlog/2026-10-31-residents-only)).
- REPORTED: an occlusion mask instead of camera collision stopped snapping in tight fights ([13 Dec](https://x.com/fly_sandal/status/2132082435760574840)).
- SPECULATION: hiding what blocks the view may matter more than a sideways offset. No offset evidence was found.

**Open questions:** Dust and blood values that read at 5 m. Shoulder offset amounts and how players react. Where wounded movement looks drunk.

**Confidence:** Medium for A2 and B2a. Low for B1 and B3.
