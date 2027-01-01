# Report 39: a melee enemy who adapts to a repeated combo and delays a blow

**Written:** 31 Dec 2026 (UK). **Labels:** *verified* = I opened the source and it says so; *reported* = one source, a search excerpt or a player post; *guessed* = my inference.

## Push-back
The brief assumes the best melee games have enemies that *remember* a repeated combo. I found no good evidence of that inside a duel. What is documented instead:
- fixed rules tied to where the player is in a string (Sekiro)
- adaptation across many fights or missions (MGS V, outside melee)
- bots that punish repetition, which players call scripted (For Honor)

I found **no studio-published repeat count, forgetting timer or measured hold time in ms** for any of the named games.

## The three things that should change what a small team does
1. **The best-documented readable "adaptation" is a fixed rule, not memory.** Sekiro enemies never deflect hit 1, and some always block hit 1 and deflect hit 2. ([Reddit guide, 24 Oct 2022](https://www.reddit.com/r/Sekiro/comments/ycdp3m/sekiro_advanced_combat_guide_understanding_hit), *verified*)
2. **Defensive, reactive enemies backfire.** Sucker Punch's lead combat designer wrote "too defensive can cause frustration". Reactions the player can't see get labelled "input reading". ([GoT GDC 2021 slides, Ted Fishman](https://media.gdcvault.com/GDC+2021/GDC21_ghost_lethality_tedf_v2.pdf), *verified*; [VG247, 26 Aug 2022](https://www.vg247.com/elden-ring-input-reading-difficulty-investigation-discovery), *verified*)
3. **Delays are judged on readability, not length.** Players accept a clear, steady hold. They reject a windup that stalls after they have committed (quotes below). Tell length rule of thumb: reaction time of about 0.25 s, plus the player's action start-up, plus a buffer. ([GDKeys, Nicolas Kraj, 25 Apr 2020](https://gdkeys.com/keys-to-combat-design-1-anatomy-of-an-attack/), *verified*)

## Cases
1. **Sekiro.** [Reddit guide, 24 Oct 2022](https://www.reddit.com/r/Sekiro/comments/ycdp3m/sekiro_advanced_combat_guide_understanding_hit). Blue-robed Ashina Samurai "always block the first hit… and deflect the second". Some moves are only used after a block or after a deflect.
   - Shown by: the block or deflect spark and sound.
   - Memory: it resets with every string, so there is nothing to forget.
   - *verified*. Perilous attacks show a red 危 kanji ([Eurogamer, 24 Apr 2019](https://www.eurogamer.net/sekiro-combat-system-explained-posture-perilous-attacks-how-to-deflect-dodge-counter-frame-data-6009), *reported*).
2. **For Honor bots.** Level 3 bots are "more likely to punish repeated move strategies". They "will fall for Valkyrie's spear sweep unless you do it three times in a row", so roughly 3 repeats. ([Reddit, 16 Feb 2018](https://www.reddit.com/r/forhonor/comments/7xwsqs/for_honor_new_updateconstructive_criticism/), *reported*)
   - Shown by: nothing. You find out by being punished.
   - Players: "extremely consistent light parries… no reaction to feints… feels unnatural and frustrating" ([Reddit, 20 Apr 2026](https://www.reddit.com/r/forhonor/comments/1sqj5e3/bot_balance_and_behavior_need_serious_improvements/), *reported*).
3. **Metal Gear Solid V** (stealth, not melee). "If you use something too much, enemies will adapt." ([Kotaku, 1 Sep 2015](https://kotaku.com/tips-for-playing-metal-gear-solid-v-1728007969), *verified*)
   - Shown by: visible kit. Favour headshots and more guards wear helmets ([Piggyback guide](https://www.piggyback.com/en/mgsv_ue_003-055_150903_ml/), *reported*).
   - No threshold published.
4. **Elden Ring delayed blows.** Margit "sometimes slams the sword down right away, and other times it holds the sword at the ready while following the player". It became a meme. ([Automaton West, Nick Mosier, 16 Mar 2022](https://automaton-media.com/en/news/20220316-10577/), *verified*)
   - Hold length: "about three seconds or so" for the windup lunge. That is a guide's estimate, not a measurement ([GameSkinny, 1 Mar 2022](https://www.gameskinny.com/tips/elden-ring-boss-guide-how-to-beat-margit-the-fell-omen/), *reported*).
5. **Elden Ring "input reading".** Modder Zullie the Witch found bosses react to player *animations*, such as starting a heal, not to button presses. That is "in practice, effectively input reading". ([VG247, 26 Aug 2022](https://www.vg247.com/elden-ring-input-reading-difficulty-investigation-discovery), *verified*)
6. **Ghost of Tsushima.** Enemy blocking and parrying "protects low HP", but "players parrying and being reactive became the optimal strategy". Duels use "more defensive enemies and fast timings". ([GDC 2021 slides](https://media.gdcvault.com/GDC+2021/GDC21_ghost_lethality_tedf_v2.pdf), *verified*)
   - Shown by: blue and red glints, inspired by God of War 2018's yellow and red rings ([PlayStation Blog, 4 Oct 2022](https://blog.playstation.com/2022/10/04/game-developers-explain-what-makes-god-of-war-2018s-combat-tick), *verified*).
7. **Kingdom Come: Deliverance.** Skilled enemies master-strike "at ANY step" of a combo: "the reason enemies stop 80% of your combos all players are mad about". ([Steam guide, 11 Jul 2022](https://steamcommunity.com/sharedfiles/filedetails/?id=1309930053), *reported*; the 80% is a player's claim)
   - A fan mod lowered the AI's master-strike chance. I saw this only in a search excerpt, so it is *reported* and not linked here.

**Not found:**
- repeat-adaptation in Sifu, Nioh, Batman Arkham, God of War, Khazan or Lies of P
- any official patch that softened an adapting enemy

## Delayed blow: fair or cheap
- *Fair:* "only dodge when you see the actual attack animation start" ([r/Eldenring, 13 Apr 2022](https://www.reddit.com/r/Eldenring/comments/u31053/does_anyone_else_not_get_what_all_the_fuss_is/), *reported*)
- *The split:* "whether or not they attack safely during them" ([r/shittydarksouls, 30 Apr 2025](https://www.reddit.com/r/shittydarksouls/comments/1kbqbzn/testing_out_my_patience_alright/), *reported*)
- *Good vs bad:* "Margit overhead delay (based on positioning) is not good, Mohg delayed attacks are good since they're readable" ([r/soulslikes, 13 Apr 2025](https://www.reddit.com/r/soulslikes/comments/1jydi3f/what_are_peoples_thoughts_on_delayed_attacks/), *reported*, search excerpt)
- *Cheap:* "every enemy attack, every boss move… is designed to roll catch" ([r/Eldenring, 10 Mar 2022](https://www.reddit.com/r/Eldenring/comments/tatyhb/roll_catch/), *reported*)
- *Cheap, more precisely:* the same telegraph, but "some piece of the animation is stalled or extended to undermine your dodge once you've committed" ([r/onebros](https://www.reddit.com/r/onebros/comments/12z1c62/elden_ring_attacks_with_variable_delays), *verified*, date not shown on the page)
- **Hold length in ms: not found.** [Game Animation Library](https://gameanimationlibrary.net/trends.html) publishes frame timings, but the page loads by script and I couldn't read them.
- **Light and sound before a delayed release: not found**, apart from Sekiro's kanji and Ghost's glints.

## Developers' numbers
- **Tells** ([GDKeys, 25 Apr 2020](https://gdkeys.com/keys-to-combat-design-1-anatomy-of-an-attack/), *verified*; a designer's blog, not studio data):
  - each anticipation should be "drastically different" and hint at the attack that follows
  - assume a reaction time of 0.25 s, about 15 frames at 60 fps
- **Reaction and response times** ([Game Developer, 31 May 2022](https://www.gamedeveloper.com/game-platforms/anatomy-of-an-enemy-attack-in-dark-souls-3), *verified*; author not captured):
  - human reaction: perceive about 100 ms, think about 70 ms, act about 70 ms (Card, Moran & Newell, 1986)
  - Dark Souls 3 input response about 60 to 100 ms (the author's own test)
- **Khazan:** players say the reflect timing is too strict: "fail 75% of the time" ([Steam thread, 31 Mar 2025](https://steamcommunity.com/app/2680010/discussions/0/595145072449701391/), *verified* as opinion).

## Implications (not decisions)
1. The best-evidenced *readable* adaptation is a visible rule, such as block or deflect on hit N (*guessed* from cases 1, 2 and 6).
2. Reacting to the player's input instead of something visible risks the "input reading" label (cases 2, 5 and 7).
3. A delay seems to be judged on whether the hold is a steady pose the player can punish.

## Open questions
- Measured hold times, frame by frame from footage.
- Any studio-confirmed repeat counter or forgetting timer in a melee duel.
- Any official patch that reduced enemy blocking after complaints.
