# Brief 7: the half second after a blow lands

*Research scout report, 27 December 2026. Numbers in [brackets] point to the Sources list.*

**Scope.** God of War (2018), God of War Ragnarök, Ghost of Tsushima, Sekiro, Ryse, For Honor, and Hellish Quart. I chose Hellish Quart as the smaller team: Kubold is two developers [22], and a Steam reviewer called it "a weightier Soul Calibur" [23]. Most of the evidence is developer talks, interviews and patch notes. I watched no gameplay frame by frame, so this report has no frame counts of my own. Each point is labelled VERIFIED (several solid sources), REPORTED (one source or a credible post) or SPECULATION. YouTube blocked subtitle downloads and later downloads, so I transcribed the talk audio myself with Whisper. Those quotes are marked "auto-transcript".

## Table: what happens after contact

"Not found" means I found no sourced answer.

| Blow | GoW 2018 | GoW Ragnarök | Ghost of Tsushima | Sekiro | Ryse | For Honor | Hellish Quart |
|---|---|---|---|---|---|---|---|
| Light | Hit-stop "pops the target to the hit pose and holds both Kratos and the target in that first frame" [1]. The victim "snaps" towards the point of impact one frame later [3]. "Basic" reaction: short enough to combo, long enough to look around [6]. Duration not found. VERIFIED | Not found | Blood shows damage was done [8]. Duration not found. REPORTED | Hitstun level 2, "low hitstun", is the most common [15]. Duration not found. REPORTED | Not found | Not found | Sword hit-reaction stun lasts 1 s and can be cancelled by dodging back [24]. REPORTED |
| Heavy | "Stagger" is a stronger basic reaction with longer recovery. Heavy moves are "setup" reactions: launch, trip, spin, fly back [6]. Duration not found. REPORTED | Not found | Not found | Levels 4, 6, 9 and 10 send the victim flying, to the ground, into the air, or into a "katana drag" [15]. Duration not found. REPORTED | Not found | Not found | Not found |
| Braced or blocked | Blocking enemies exist [6]. Reaction not found. REPORTED | Shields were expanded to make blocking matter [7]. Reaction not found. REPORTED | Sparks show a blocked hit, or an enemy that is not interrupted [8]. REPORTED | Knockback distance is set separately for unblocked, blocked and deflected hits [15]. REPORTED | A perfectly timed block deflects and "throw[s] the enemy wide open" [19]. REPORTED | Not found | If you held Back when pushed, the push stagger "is now very short" [26]. Heavier characters have shorter push stuns [27]. REPORTED |
| Parry | Slowdown on every parry "adds to the WEIGHT to the shield hitting the enemy" [4]. REPORTED | Not found | A parry spins the attacker past you. A perfect parry stuns him [9]. REPORTED | A deflect can interrupt the enemy's combo or let it continue, set per attack [15]. REPORTED | Not found | Not found | Not found |
| Finisher | Combo ender: an "extreme reaction" that lifts the enemy off the ground [3]. REPORTED | Weapon-specific finishing moves [7]. REPORTED | Not found | Deathblows [14]. REPORTED | Executions: time slows and the camera zooms in for close-ups [20]. REPORTED | Heavy-attack kills can trigger a cutaway execution [18]. REPORTED | Not found |

## Ten rules, most important first

1. **Snap the victim into the hit pose at contact, then hold that pose.** VERIFIED. In GoW the hit-stop holds the first frame of the hit pose [1]. The victim snaps towards the impact one frame later, and Kratos's arm "rewinds" to the best hit frame [3]. Sakurai lists "interpolate frames into the damage pose" [12].
2. **Change the reaction with the blow, not just its length.** GoW's normal reactions "differ mostly in translation and recovery time", and its setup reactions open a follow-up [6]. Sekiro sorts reactions into hitstun levels [15]. VERIFIED.
3. **Show the direction of the hit.** The victim's reaction should show which way the blow came from [3]. VFX should match the attack's direction and strength [5]. REPORTED.
4. **Keep struck enemies on screen.** GoW cut how far basic reactions move enemies, and Strike Assist turns victims towards the camera at the start of the reaction [2]. REPORTED.
5. **Make a braced or blocked hit look different from a clean one.** Ghost uses sparks for blocked hits and blood for damage, though players sometimes misread this in fast fights [8]. Each Ghost hit spawns "thousands of blood droplets and blood strings", and blood is added to the body near the strike [30]. In Hellish Quart a prepared push gives a very short stagger [26]. VERIFIED.
6. **Put parry feedback on the attacker.** A Ghost parry spins the attacker past you [9]. GoW slows time on parries [4]. VERIFIED.
7. **Keep camera shake small in a close third-person view.** GoW's shake is "significantly reduced", which "greatly improves legibility". Big hit sounds and animation make up for it [1]. Shake usually scales with the strength of the attack [4]. VERIFIED.
8. **Build the hit sound in layers, and vary repeats.** The GoW axe hit is "a brute force slam with lots of low end" that "ends with a high frequency slash" [1]. Ghost recorded blades cutting fruit and cloth for flesh and armour [10]. Ragnarök changes the EQ on every attack "to break up the frequency repetition" [11]. VERIFIED.
9. **Make the hit readable in very few frames.** The struck body changes in one frame [13]. Cartwright (2D fighting games): one frame of anticipation is enough, smears fill big moves, and one frame of overshoot "helps give it impact" [16]. Hold key poses longer rather than spacing frames evenly [16]. VERIFIED.
10. **Treat the feet deliberately.** For Honor slides characters and uses foot IK to hide foot-sliding, and locks the toe to the ground [17]. Hellish Quart adjusted foot colliders to stop feet dragging [28]. GoW's reactions move enemies by animation, and designers can scale that movement [2]. Hit reactions in Hellish Quart move the opponent back [25]. How these studios hide sliding during reactions: not found. VERIFIED.

## Checking each rule on a 24-frame strip

Each frame is 33.3 ms apart. Frame 1 is the last frame before contact.

1. Snap: compare frame 1 with frame 2. The victim should already be in the hit pose on frame 2, not easing into it.
2. Reaction by blow: lay a light strip next to a heavy strip. The poses should differ, not just how long they last.
3. Direction: the head, chest or hips should move away along the line of the blow.
4. On screen: mark the victim's feet on frame 1 and frame 24. Note whether the victim leaves the frame.
5. Braced or blocked: the blocked strip should show sparks or a blade clash and a smaller body reaction. The clean strip should show blood.
6. Parry: watch the attacker. He should recoil or spin, not only the defender.
7. Camera: compare background edges across frames 1–6. Note any shift, and whether it hides the next wind-up.
8. Sound: listen to five hits in a row. Note whether each sounds the same.
9. Readability: count the frames where the victim holds the hit pose. One strip frame is about 33 ms, so a 55 ms freeze is under two strip frames.
10. Feet: watch the planted foot. If it slides while the body moves, note on which frames.

## Push-back on current setup

- **One reel pose for every blow.** VERIFIED. Evidence suggests reactions differ by blow and by direction [3][6][15]. Options: separate light, heavy, braced and parry reactions, or one reaction with direction variants.
- **Freezing both men in place.** VERIFIED for the held pose [1][3]. The shake and attacker movement are REPORTED from Smash Bros. [12]. GoW holds the first frame of the *hit* pose, not the pose before contact [1]. Sakurai shakes the victim during hit-stop and lets the attacker keep moving slightly [12]. Options: freeze on the post-contact pose, and add a small victim shake.
- **55 ms cut freeze.** On a 30 fps strip that is under two frames. No source gives GoW's freeze length. That the held hit pose and the snap do much of the work is SPECULATION [1][3].
- **White flash.** Not found in any of these games. Ghost tells blocked from clean hits with sparks against blood [8].
- **Small camera shake.** REPORTED. This matches GoW's choice to keep shake small for legibility [1]. Evidence suggests sound and reaction carry the weight instead.
- **Light 170/80/330 ms and heavy 430/110/520 ms.** Not found. I found no sourced reaction or recovery times for these games to compare against. The light active window of 80 ms is about 2.4 strip frames.

## Could not confirm

- Frame or millisecond lengths of hit reactions, recovery, or time back in guard, for any of the seven games.
- Which body part moves first in a struck man, for any game.
- Whether the victim shakes while frozen in these games. Sakurai describes it for Smash Bros. only [12].
- Whether the attacker's follow-through carries on during the freeze in these games.
- How feet behave during reactions in GoW, Ghost, Sekiro, Ryse and For Honor.
- Camera amounts per blow weight. Slow motion on Ryse executions is reported [20], but not on ordinary hits.
- The order of sound layers in Ghost, Sekiro, Ryse and For Honor.
- How long blood, sparks or dust stay on screen, and how big they are.
- Sekiro: a struck Wolf keeps the direction he was facing, which helps him escape [21]. This is about the player, not enemies.
- Almost everything for Ragnarök, Ryse and For Honor after contact.
- Ghost's "Master of the Katana" GDC talk: the download was blocked. The For Honor 10-year animation talk (GDC, March 2026) has no recording listed yet [29].
- X search found no developer posts on hit reactions in these games.

## Sources

1. PlayStation.Blog, "Game developers explain what makes God of War (2018)'s combat tick", 4 Oct 2022. https://blog.playstation.com/2022/10/04/game-developers-explain-what-makes-god-of-war-2018s-combat-tick/
2. Mihir Sheth (Santa Monica Studio), "Evolving Combat in God of War for a New Perspective", GDC 2019 (YouTube upload 5 Nov 2021). https://www.youtube.com/watch?v=hE5tWF-Ou2k · slides: https://sms.playstation.com/media/documents/GDC2019_SMS__mihirsheth_evolvingcombat.pdf
3. Jason de Heras (combat designer on God of War 3 and Ascension), thread "What makes a combo feel POWERFUL?", 18 Feb 2021. https://threadreaderapp.com/thread/1362294053841215494
4. Jason de Heras, thread "How do 3rd person melee combat games communicate GAME and HIT feel?", Part 2, 22 Apr 2021. https://threadreaderapp.com/thread/1385104062157254660
5. Jason de Heras, same thread, Part 1, 22 Apr 2021. https://threadreaderapp.com/thread/1385103490670731272
6. Jason McDonald (Santa Monica Studio), "Taking an Axe to God of War Gameplay", GDC 2019 (YouTube upload 26 Apr 2021), about 24:04–28:46. https://www.youtube.com/watch?v=kX8Jn3XPoWQ
7. Eurogamer, "Moving Kratos: A deep dive into God of War Ragnarök's animation" (Bruno Velazquez), 21 Oct 2022. https://www.eurogamer.net/moving-kratos-a-deep-dive-into-god-of-war-ragnaroks-animation · The Verge, Ragnarök preview interview (Mihir Sheth), 21 Oct 2022. https://www.theverge.com/23414754/god-of-war-ragnarok-hands-on-preview-interview-ps5
8. Ted Fishman (Sucker Punch), "Honoring the Blade: Lethality and Combat Balance in Ghost of Tsushima", GDC 2021 (YouTube upload 12 Nov 2021), about 21:05, auto-transcript · slides: https://media.gdcvault.com/GDC+2021/GDC21_ghost_lethality_tedf_v2.pdf · video: https://www.youtube.com/watch?v=dKS2kaI3aXE
9. PlayStation.Blog, "Ghost of Tsushima: Mastering the katana", 23 Jun 2020. https://blog.playstation.com/2020/06/23/ghost-of-tsushima-mastering-the-katana/
10. A Sound Effect, "Crafting Ghost of Tsushima's Tremendous Sound", 22 Jul 2020. https://www.asoundeffect.com/ghost-of-tsushima-sound/
11. A Sound Effect, "God of War Ragnarök: Behind The Epic Game Audio", 15 Feb 2023. https://asoundeffect.com/god-of-war-ragnarok-game-audio/
12. Nintendo Wire, "This Week In Sakurai: Fine Tuning, Hit Stop, and Cheating the System", 12 Dec 2022. https://nintendowire.com/news/2022/12/12/this-week-in-sakurai-12-5-12-11-fine-tuning-hit-stop-and-cheating-the · video "Eight Hit Stop Techniques", 9 Dec 2022 (Japanese audio): https://www.youtube.com/watch?v=tycbMSjDDLg
13. Rusty Animator, "God Of War Animation Analysis", 7 Aug 2018, about 04:10–05:46 and 52:09 (analysis of a Santa Monica animator's gameplay reel). https://www.youtube.com/watch?v=j7DkhVxPaZU
14. VG247, "Sekiro: Shadows Die Twice dev went through enemy animations frame-by-frame to ensure readability", 17 Jan 2019. https://www.vg247.com/sekiro-shadows-die-twice-on-tweaking-enemy-animation-for-deflection
15. Sekiro Resurrection modding wiki, "AtkParams", edited 4 Jan 2022 (community reverse-engineering, not FromSoftware). https://github.com/SekiroResurrection/modding-wiki/wiki/AtkParams
16. Mariel Cartwright (Lab Zero Games), "Animation Bootcamp: Fluid and Powerful Animation within Frame Restrictions", GDC 2014, slides. https://media.gdcvault.com/GDC2014/Presentations/Cartwright_Muriel_Animation_Bootcamp_Fluid.pdf · session: https://www.gdcvault.com/play/1020971/
17. Game Anim, "Motion-Matching in Ubisoft's For Honor" (Simon Clavet, GDC 2016), 3 May 2016. https://www.gameanim.com/2016/05/03/motion-matching-ubisofts-honor/
18. Eurogamer, For Honor review, updated 19 Feb 2017. https://www.eurogamer.net/for-honor
19. Crytek, "…Reveals a Deeper Look at the Combat System in Ryse: Son of Rome", 26 Aug 2013. https://www.crytek.com/news/crytek-announces-new-multiplayer-mode-and-reveals-a-deeper-look-at-the-combat-system-in--ryse-son-of-rome
20. GameSpot, Ryse: Son of Rome review, 10 Oct 2014. https://www.gamespot.com/reviews/ryse-son-of-rome-review/1900-6415913/
21. Jason de Heras, thread on Sekiro and DMC5 hit reactions, 24 May 2021. https://threadreaderapp.com/thread/1396667328666890243
22. Rock Paper Shotgun, "Hellish Quart is a sword dueling game made by a Witcher 3 animator", 26 Aug 2020. https://www.rockpapershotgun.com/hellish-quart-is-a-sword-dueling-game-made-by-a-witcher-3-animator · Hellish Quart presskit (undated; says "a team of just two developers"): https://www.hellishquart.com/presskit
23. Steam user review of Hellish Quart, posted 11 Apr 2021. https://steamcommunity.com/app/1000360/reviews/?browsefilter=toprated
24. Hellish Quart update 2022.08.16.0, 16 Aug 2022. https://steamcommunity.com/games/1000360/announcements/detail/3382785825520548537
25. Hellish Quart update, "New Bossfight music and some tweaks", 7 Mar 2023 (hit reactions move the opponent back). https://steamcommunity.com/games/1000360/announcements/detail/3685671291174084087
26. Hellish Quart update 2025.09.24.1, 24 Sep 2025. https://steamcommunity.com/games/1000360/announcements/detail/508466730850320527
27. Hellish Quart update 2022.09.05, 5 Sep 2022. https://steamcommunity.com/games/1000360/announcements/detail/3352388505182701234
28. Hellish Quart update 2022.08.14.0, 14 Aug 2022. https://steamcommunity.com/games/1000360/announcements/detail/3382785825512776559
29. GDC, "Animation Summit: The Fight Never Ends: 10 Years of For Honor Animation" (session page, March 2026; "Vault Recording: TBD"). https://schedule.gdconf.com/session/the-fight-never-ends-10-years-of-for-honor-animation/921113
30. PlayStation.Blog, "How stunning visual effects bring Ghost of Tsushima to life" (Matt Vainio), 12 Jan 2021. https://blog.playstation.com/2021/01/12/how-stunning-visual-effects-bring-ghost-of-tsushima-to-life/
