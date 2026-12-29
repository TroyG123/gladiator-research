# 23 – Best new posts of the day, 29 December 2026

Window: 22–29 December 2026 (GMT). A fairly quiet week: much of X was advertising or showcases without methods. No cited post is independently corroborated.

## What should change

- Check agent work with numerical tests and the visible in-game result: [1](https://forums.unrealengine.com/t/day-10-of-my-first-game-i-burned-a-pile-of-tokens-on-characters-before-finding-this-limbs-bending-like-a-hose/2888352) (26 Dec), [2](https://secondchancegame.com/devlog/2026-12-27-take-four) (27 Dec) and [X2](https://x.com/sergitosergito/status/2135747064575193113) (23 Dec) separately describe tests or checks catching faults that vague visual feedback or logs missed — **VERIFIED** as a shared account.
- Consider repeatable combat replays before judging changes to hit weight, going by [X3](https://x.com/WagsCap/status/2137247754305102100) (27 Dec) — **SPECULATION**.

## Posts

All links below are *verified*: opened and matched to the text. Attached videos were not watched.

**X1. Characters —** Noobosauras, 24 Dec; Unreal version not stated. [Post](https://x.com/Chanderbalaji00/status/2136118974589088240) *verified*. **REPORTED.** AI agents helped simulate a 6 m saree. Built-in cloth and several simpler meshes failed, including coarse cloth that shattered; a trained model wasted over 40 GPU hours. Fix: custom live GPU cloth that reorders overlapping layers each frame. Evidence: attached video, no performance figures.

**X2. Animation —** Sergito, 23 Dec; version not stated. [Post](https://x.com/sergitosergito/status/2135747064575193113) *verified*. **REPORTED.** A Devin agent converted 99 Cascadeur animations for three skeletons. It fixed mixed 24/30 fps clips and an outdated regression test. Evidence: 54-test suite; 98/99 clips passed, the exception being a stair climb. A film team's pipeline, not a game; the author is in Devin's startup programme.

**X3. Combat —** David Goldstein, 27 Dec; UE 5.9. [Post](https://x.com/WagsCap/status/2137247754305102100) *verified*. **REPORTED.** Agents ran 56,816 offline simulations to tune hits, balance and foot placement, baked into curves. No specific failure stated; he kept only 13 of 26 generated motion studies. Evidence: video and deterministic replays; no fairness tests. Promotes his free game; large simulation count is unsubstantiated.

**1. Characters —** SmilingTile7359 (Salt_dev), 26 Dec; version not stated. [Post](https://forums.unrealengine.com/t/day-10-of-my-first-game-i-burned-a-pile-of-tokens-on-characters-before-finding-this-limbs-bending-like-a-hose/2888352) *verified*. **REPORTED.** Claude Code drives Blender and Unreal. Auto-weighted limbs bent like hoses; repeated visual corrections wasted tokens. Fix: transferred weights from a well-weighted body, and clothes from the body beneath. Evidence: measured elbow transition fell from 17–20 cm to 8.5–11 cm. No images; author says the metric misses forearm twist.

**2. Animation and effects —** Second Chance devlog, solo developer unnamed, 27 Dec; UE 5.8. [Post](https://secondchancegame.com/devlog/2026-12-27-take-four) *verified*. **REPORTED.** Claude agents built scenes, using Kimodo for some movement. A MetaHuman stood up because clips played on a hidden mesh; a heat-haze test passed despite dots appearing after upscaling. Fix: play clips on the visible body; compute view rays differently. Evidence: drivers shown seated, but the hospital bed remained unfixed. The haze test now checks for dots.

**3. Effects —** same developer, 26 Dec; UE 5.8. [Post](https://secondchancegame.com/devlog/2026-12-26-very-large-bubbles) *verified*. **REPORTED.** Agents lit an airport interior with emissive strips, which lit almost nothing; exposure was also set for outdoors. Fix: real lights and indoor exposure. The first attempt was too bright in one area. Evidence: brightness readings at six spots passed.

## Not found

No strong post on making fights fair and readable, on blood, dust or blade effects, or on menus and combat HUDs that described a failure and a fix. I could not open Reddit through the available fetch tools.

## RESEARCH BRIEF

**Question:** What were the best posts from 22–29 December 2026 by developers using AI agents and Unreal, on characters, animation, combat, effects and screens?

**Key findings:**
- **VERIFIED** (separate accounts, not the same test): agents missed visual faults; measurable or in-game checks caught them. [26 Dec](https://forums.unrealengine.com/t/day-10-of-my-first-game-i-burned-a-pile-of-tokens-on-characters-before-finding-this-limbs-bending-like-a-hose/2888352), [27 Dec](https://secondchancegame.com/devlog/2026-12-27-take-four).
- **REPORTED:** custom GPU cloth solved a layered garment after built-in cloth failed ([24 Dec](https://x.com/Chanderbalaji00/status/2136118974589088240)).
- **REPORTED:** an automated animation pipeline fixed mixed frame rates and tested 99 clips ([23 Dec](https://x.com/sergitosergito/status/2135747064575193113)).
- **REPORTED:** baked simulations and replays were used for combat weight ([27 Dec](https://x.com/WagsCap/status/2137247754305102100)).

**Open questions:** How are these developers testing combat fairness and HUD readability? Do the UE 5.8 fixes carry over to 5.9?

**Confidence:** Medium for character, animation and effects examples; low for combat; none for screens.
