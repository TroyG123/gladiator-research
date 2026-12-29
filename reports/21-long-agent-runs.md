# 21 – Long runs with Claude Code and many agents

**Answer to:** Brief 21 (written 29 Dec 2026, 00:25). **Researched:** 29 Dec 2026, 00:25–01:30 UK time (GMT). **Window:** mainly 25 Sep – 28 Dec 2026.
**Labels:** VERIFIED = several solid sources, or I opened the primary source myself · REPORTED = one person's post or one source · SPECULATION = my inference, not tested.
**Versions seen in this window:** Claude Code 2.1.206 → 2.1.358 (latest in the changelog today); Opus 5.5 / Sonnet 5.5 / Haiku 5.5; Opus 5.6 and Sonnet 5.6 added in 2.1.354; Fable 5.2 (Nov 9).

**Gap first:** no hands-on post found about multi-hour, multi-agent Claude Code on an **Unreal** project. The game cases are WebGPU/browser games or C++ outside UE. Treat everything as "seen elsewhere, not proved in UE 5.9".

---

## 1. Three things that should change what we do

1. **An unattended run with no measurable target gets worse, not better. Runs that worked were tied to a number or a reference picture and cut into phases.** An overnight 3D game run "had actually gotten worse"; the phased rebuild with frame references and separately checked renders worked (BetterOffGaming, 26 Dec). A 12-hour "fix everything" run made 50k+ lines of changes that the next audit contradicted (vineerpasam, 24 Oct). The Ralph-loop success chased one number: 59.8 → 259.7 tokens/s (roeybh, 30 Oct). *REPORTED (three separate first-hand posts that agree).*
2. **Extra agents are the main source of wasted tokens. They also break shared 3D scenes.** Subagents took ~2× the steps and re-read files; usage per 1,000 output tokens went 78K → 296K (r/ClaudeCode via vibelancer, 28 Oct; cf. GitHub #97398). A 3D team cut to **one builder** because "multiple agents editing one scene stomp on each other's scale and coordinates" (BetterOffGaming). Docs: start with 3–5 teammates. *VERIFIED for cost (docs + issue + several posts); REPORTED for the scene clash.*
3. **A fresh reviewer, ideally a different model with a stop rule, finds real faults. "Review it again" with no stop rule makes faults up.** Codex reviewing: ~50 confirmed bugs, 4 false positives on 9 MRs (hagen_hu, 19 Dec). Four "review again" passes: 17 findings, 5 real (quinnod7, 11 Dec). *REPORTED.*

**Pushback on two common beliefs:**
- *"Short CLAUDE.md or it's ignored."* A test burying 8 rules in files of 26–6,400 lines: **160/160 followed**; 1,600 lines cost **~50% more tokens** (nyxienyxie, 7 Dec). Trim for cost, not obedience. *REPORTED (one small test).*
- *"Higher effort = better."* Opus 5.5 medium → max: 54.64% → 54.43% at **7.7×** cost (TeoNexcore, 12 Oct, benchmark). 5.6 models default to **medium** since 2.1.354. *REPORTED + VERIFIED (changelog).*

---

## 2. The cases (newest first)

| # | Who / date | Version | Tried | Went wrong | Fix | How you see it worked |
|---|---|---|---|---|---|---|
| 1 | @BetterOffGaming, 26 Dec | CC 2.1.358, Opus 5.6 xhigh, Blender 5.3.1 + MCP 2.11 | Overnight run to upgrade 3D visuals/animation | Stopped after ~1.5 h; result worse | Restart; **one** Claude lead + subagents on branches; separate QA agent audited screenshots and 1080p60 renders; 118 reference frames from real footage | 48 clips checked against reference contact sheets (own claim) |
| 2 | @hagen_hu, 19 Dec | Claude agents → Codex reviewer | 3 review passes (correctness, security, tests) | Claude reviewers missed blockers | Swapped the reviewer for Codex | ~50 confirmed bugs / 4 false positives on 9 MRs; ~80% fewer Claude tokens on reviews |
| 3 | @sacino, 17 Dec | CC, 4 weeks of logs | Audited subagent cache re-writes | 481 subagent requests re-wrote 108M tokens after idling 5+ min (~$541 at API prices) | Did **not** use subagentPromptCacheTtl 1h (it would have saved $83 of $19,441 and cost more in 2 of 4 weeks); added a rule: keep each bash wait under 4.5 min | Estimated re-write cost $365 → $48 |
| 4 | @qi9098, 15 Dec | CC 2.1.333, Sonnet 5.5 | Measured fixed overhead | A one-character reply cost 38.6K tokens (25 tools, 23 skills, 6 agent types loaded) | claude --tools Read,Edit,Write,Bash,Grep,Glob | Same bug found: 77.5K → 16.2K tokens (−79%). --disable-slash-commands made it **worse** (41.5K) |
| 5 | @meishigJ, 14 Dec | 38-line SKILL.md, CC/Codex | Cold review | Self-check "would have rubber-stamped" bugs | Fixed BASE commit; 3 brand-new reviewer subagents each round, kept apart; check which test assertion would actually fail | Took 8 rounds (24 reviewers) before passing; caught versioning, retry, permission and date bugs |
| 6 | @alongubkin, 13 Dec | Lead agent + one agent per area | Long-horizon parallel work | **Drift:** a "rough target" became a "hard limit" by the time it reached the workers, so they left finished work for the next day | (Post cut off before his fix; not read) | — |
| 7 | @quinnod7, 11 Dec | Claude Code skill | Repeated reviews | 4 passes → 17 findings, 5 real | Ponder (MIT): review list saved on disk; can't stop until every item is checked; stops after quiet passes with no change | Test app with 8 planted bugs + 3 traps (results in repo) |
| 8 | @brianoliveri, 10 Dec / @coldboothq, 4 Oct | /doctor prompt-audit | Audited the rules files | Stale skills; a 216-line CLAUDE.md listed two services that don't exist | Removed 5 skills; a 40-line rule became 6 lines; file 14% shorter | Shorter file; no before/after quality figure given |
| 9 | @nyxienyxie, 7 Dec | CC, Sonnet subagents | Tried to break CLAUDE.md with length | Didn't break; at 6,400 lines one run read 150 lines and then searched for the rules | — | 160/160 rules kept; +50% tokens at 1,600 lines |
| 10 | @chengfu588728, 26 Nov | ~15 parallel CC agents, one repo | Parallel building | 80% of failures were merge conflicts in shared files | (Asking whether task partitioning solves it) | — |
| 11 | @roeybh, 30 Oct | Ralph Loop plugin | Goal: decode 50% faster | Misread a profile by 60%; measurement noise "nearly caused a false claim" | Three rounds, seven accepted changes, each one measured | 59.8 → 259.7 TPS (4.3×) |
| 12 | vibelancer citing r/ClaudeCode, 28 Oct; GitHub #97398, 26 Sep | Opus 5.5 med/high | Same work, two weeks | Subagents ~2× steps; past ~350K context they "keep working after the task is done"; re-reads | None; issue closed as stale | 11.94M output tokens = 100% of the week vs 2.04M = 65% |
| 13 | @vineerpasam, 24 Oct | CC | Overnight: fix 12 major + 20 minor issues | 50k+ lines changed; the re-audit found more issues, some contradicting earlier fixes | (Asked for help; no fix) | — |
| 14 | @Ashyedra, 19 Oct | 5–8 loops with subagents, Unreal/Blender local | Running agents locally next to the engine | RAM chokes (Edge + agents + ~10 GB Unreal/Blender + render) | Capped at ~4 concurrent agents per local GPU | — |
| 15 | @jakozaur, 6 Oct | Opus 5.5, 202 subagents | Research run | 113M tokens (~$72 at list price) | Simulated: **grouping agents made it worse (up to +83%)**; leaner prompts, smaller tool outputs and fewer repeat checks: −30–50% | Simulation only |
| 16 | @brkaydev, 3 Oct | CC | Same bug looping | Arguing in-session | Fresh session with only the error + one file | — |

Hype, not counted: "FPS with 100 agents" (DennisonBertram, no detail); "overnight C++20 game client" (abdiisan, no evidence); "40 hours of 'continue'" (natepac, video only); "49-agent studio" and "97% cheaper advisor" threads (the advisor tool is now **deprecated** in the docs).

---

## 3. Steps and settings by name

- **Team size:** "Start with 3–5 teammates"; agent teams are experimental (CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1) with known resumption limits. *VERIFIED (docs).*
- **Teammate/subagent model:** docs say use Sonnet for teammates. CLAUDE_CODE_SUBAGENT_MODEL, plus CLAUDE_CODE_SUBAGENT_MODEL_FORCE (2.1.257) to override per-agent model fields. *VERIFIED (costs doc + changelog).*
- **Tool trimming:** --tools Read,Edit,Write,Bash,Grep,Glob, seen in 2.1.333. *REPORTED (qi9098); the flag is VERIFIED in the CLI docs.*
- **Cache:** subagentPromptCacheTtl exists (changelog). Its value is disputed: one user found "1h" saved 0.4% and cost more in half the weeks. *REPORTED.*
- **Rules audit:** /doctor CLAUDE.md trim check since 2.1.206; /doctor prompt-audit (also checks saved memories in a later build). *VERIFIED (changelog).*
- **Effort:** /effort, --effort; medium is the default on 5.6 models since 2.1.354. *VERIFIED (changelog).*
- **Usage limits:** "Continue automatically at usage limit" (added 2.1.234 per quotawake; fixed in 2.1.314/2.1.326, capped at three automatic continues). Quotawake (MIT, **Windows only**) resumes closed sessions after the reset. A fixed bug let a resumed worktree subagent edit the main checkout, so keep up to date. *VERIFIED (changelog, README).*
- **Unreal:** Epic's plugin: /plugin install unreal-engine-skills-for-claude-code@claude-plugins-official; needs **ModelContextProtocol + AllToolsets** enabled and the editor running; Windows hook needs **Git Bash or WSL**; one ServerPortNumber per editor (default 8000). A post says UE 5.8+; **no hands-on 5.9 report found.** *VERIFIED (README/setup.md) + REPORTED (version).*

---

## 4. Mistakes that keep coming up

| Mistake | How it shows in a number or picture | Instead (as reported) |
|---|---|---|
| Going in circles | The same file edited again and again; the re-audit contradicts the last fix; the diff grows (50k lines) while the number doesn't move | Kill the session and restart clean with only the error + the file; restart from a fixed BASE commit |
| Agents keep going after the task is done | Context past ~350K; output tokens per 1% of quota collapse (119K → 31K) | Shorter tasks; shut teammates down when finished |
| Too many agents | Merge conflicts make up most failures; RAM saturation; 3D scale/coordinates drift between agents | 3–5 teammates; one owner per file or scene |
| Wasted tokens | 38.6K tokens just to reply with one character; idle subagent cache re-writes | Restrict tools; keep waits under the cache window |
| Review theatre | Most findings false (12 of 17); never says "nothing new" | Different model or fresh context; saved checklist; stop when a pass changes nothing |
| Polishing the wrong thing | Build runs all night and looks worse in the morning | Phase gates, with a person making feel/fun calls at each phase (BetterOffGaming); instructions drift from the lead to the workers, so check what the workers actually received (alongubkin) |

How often to look at the whole: no measured interval found; the docs warn that long unattended team runs waste effort; BetterOffGaming signed off every phase.

---

## 5. A ten-minute test (SPECULATION: built from the cases above, not seen run in UE)

1. Pick one small C++ task that already has an Unreal automation test which fails.
2. Run it once with default settings and once with --tools trimmed and subagents on Sonnet. Note the tokens from /cost (or /usage) for each.
3. Plant one known bug in a second file and ask a fresh-context reviewer (or another model) to review the diff.

**Pass:** the test goes green in both runs; the trimmed run uses clearly fewer tokens; the reviewer names the planted bug, with no more than one false finding; no file outside the task was touched (git diff --stat).

---

## 6. Free tools (all MIT, which allows commercial use; none of them ships inside the game)

- Epic **unreal-engine-skills-for-claude-code-plugin**: MIT (© 2026 Epic Games). *VERIFIED*
- **quotawake**: MIT, Windows only. *VERIFIED*
- **Ponder** (review loop with a stop rule): MIT. *VERIFIED*
- Claude-Code-Game-Studios: MIT, but its README describes building **browser** games. Listed for completeness; the hype is flagged above. *VERIFIED (licence)*

## Could not open or confirm

- Not opened: roeybh's full article; nyxienyxie's result image; the end of alongubkin's post; the original r/ClaudeCode post.
- Item 9: only **one** full end-to-end set-up found (BetterOffGaming); roeybh and the Addy Osmani/Boris Cherny summaries are partial. Not padded.

---

## 7. Links (dates are the post/page dates)

- verified — BetterOffGaming, 26 Dec 2026: https://x.com/BetterOffGaming/status/2136875798502285437 (article: https://x.com/i/article/2136866568370024448)
- verified — hagen_hu, 19 Dec 2026: https://x.com/hagen_hu/status/2134416090662863058
- verified — sacino, 17 Dec 2026: https://x.com/sacino/status/2133416210826170417
- verified — qi9098, 15 Dec 2026: https://x.com/qi9098/status/2132831805602705816
- verified — meishigJ, 14 Dec 2026: https://x.com/meishigJ/status/2132407097253892527
- verified (partial) — alongubkin, 13 Dec 2026: https://x.com/alongubkin/status/2132146991702397102
- verified — quinnod7, 11 Dec 2026: https://x.com/quinnod7/status/2131388548188414277 · repo https://github.com/Quinnod345/ponder
- verified — brianoliveri, 10 Dec 2026: https://x.com/brianoliveri/status/2130858658841911710
- verified — nyxienyxie, 7 Dec 2026: https://x.com/nyxienyxie/status/2129928565890199563
- verified — chengfu588728, 26 Nov 2026: https://x.com/chengfu588728/status/2125987281299496965
- verified — kkurilyak (Code Mode test, 2.1.326), 17 Nov 2026: https://x.com/kkurilyak/status/2122825468336635934
- verified — bonsaixbt (team cost tips), 14 Nov 2026: https://x.com/bonsaixbt/status/2121748900516167999
- verified — ignoreprevlabs (5-hour window as circuit breaker), 3 Nov 2026: https://x.com/ignoreprevlabs/status/2117609672463282378
- verified — roeybh thread, 30 Oct 2026: https://x.com/roeybh/status/2116053061525295587
- reported — vibelancer citing r/ClaudeCode, 28 Oct 2026: https://x.com/vibelancer/status/2115501038296019073
- verified — GitHub issue #97398, 26 Sep 2026: https://github.com/anthropics/claude-code/issues/97398
- verified — vineerpasam, 24 Oct 2026: https://x.com/vineerpasam/status/2113872941146652807
- verified — kvistgaard (quotawake), 21 Oct 2026: https://x.com/kvistgaard/status/2112905144354345441 · https://github.com/kvistgaard/quotawake
- reported — EugenioFierro3 (Epic plugin, UE 5.8), 19 Oct 2026: https://x.com/EugenioFierro3/status/2112277695442657462
- verified — Epic plugin repo (README, setup.md, LICENSE), opened 29 Dec 2026: https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin
- verified — Ashyedra, 19 Oct 2026: https://x.com/Ashyedra/status/2112086207744414190
- reported — TeoNexcore (effort benchmark), 12 Oct 2026: https://x.com/TeoNexcore/status/2109453957214937546
- verified — jakozaur, 6 Oct 2026: https://x.com/jakozaur/status/2107408951289524646
- verified — coldboothq, 4 Oct 2026: https://x.com/coldboothq/status/2106783909140992376
- verified — brkaydev, 3 Oct 2026: https://x.com/brkaydev/status/2106266253337690462
- verified — Agent teams docs, opened 29 Dec 2026: https://code.claude.com/docs/en/agent-teams
- verified — Costs docs, opened 29 Dec 2026: https://code.claude.com/docs/en/costs
- verified — Advisor tool (marked deprecated), opened 29 Dec 2026: https://code.claude.com/docs/en/advisor
- verified — Claude Code CHANGELOG (2.1.206–2.1.358), opened 29 Dec 2026: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md
- verified — Claude-Code-Game-Studios repo (MIT), opened 29 Dec 2026: https://github.com/Donchitos/Claude-Code-Game-Studios
- hype, not counted — DennisonBertram, 7 Nov 2026: https://x.com/DennisonBertram/status/2119191899458158767 · abdiisan, 29 Sep 2026: https://x.com/abdiisan/status/2104736784332771447 · natepac, 27 Oct 2026: https://x.com/natepac/status/2115082225750290629

---

## RESEARCH BRIEF

**Question:** What do people who ran Claude Code for hours or days with several agents (last ~3 months) report about loops, token waste, model roles, agent count, checks, focus, rules files and usage limits, and what applies to a small UE 5.9 team?

**Key findings:**
- Overnight runs with no measurable target went backwards; phased runs with reference images/numbers and a separate checker worked. REPORTED: https://x.com/BetterOffGaming/status/2136875798502285437 · https://x.com/vineerpasam/status/2113872941146652807 · https://x.com/roeybh/status/2116053061525295587
- Subagents/teams are the biggest token sink (2× steps, re-reads, a 3.6–3.8× faster quota drain); docs: start with 3–5 teammates, Sonnet for teammates. VERIFIED: https://code.claude.com/docs/en/agent-teams · https://github.com/anthropics/claude-code/issues/97398
- In a 3D scene, several agents clashed on scale/coordinates, so the team went down to one builder plus helpers on separate branches. REPORTED: BetterOffGaming (above)
- --tools trimming: 77.5K → 16.2K tokens on the same bug (2.1.333). REPORTED: https://x.com/qi9098/status/2132831805602705816
- A cross-model/fresh reviewer finds real bugs; open-ended "review again" makes faults up (5 of 17 real). REPORTED: https://x.com/hagen_hu/status/2134416090662863058 · https://x.com/quinnod7/status/2131388548188414277
- CLAUDE.md length didn't reduce rule-following (160/160) but cost about 50% more tokens. REPORTED: https://x.com/nyxienyxie/status/2129928565890199563
- Max effort ≈ medium score at 7.7× the cost; 5.6 models default to medium. REPORTED + VERIFIED (changelog)
- Epic's MIT Claude Code plugin drives the UE editor via MCP (on Windows the hook needs Git Bash/WSL); not confirmed hands-on in 5.9. VERIFIED/REPORTED: https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin
- Usage limits: "Continue automatically at usage limit" + quotawake (MIT, Windows). VERIFIED: https://github.com/kvistgaard/quotawake

**Open questions:** No hands-on Unreal multi-agent long-run case found. No measured "check the whole every N hours" figure. Is the Epic plugin stable on 5.9? Only one complete end-to-end set-up write-up found (of three asked for).

**Confidence:** Medium on token and agent-count findings (docs + several posts); low to medium on anything UE-specific.
