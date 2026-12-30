# Brief 32: a voice for one trainer

**VERIFIED** = verified by multiple solid sources; **REPORTED** = reported by one source or a credible post; **SPECULATION** = speculation. Options only; you decide.

## 1. Three things that could change what you do

- **Check each model's weights licence:** several well-known local models prohibit selling their output, and Chatterbox is now unmaintained. **VERIFIED**[1](https://github.com/SWivid/F5-TTS)[2](https://huggingface.co/coqui/XTTS-v2/raw/main/LICENSE.txt)[3](https://github.com/resemble-ai/chatterbox)
- **Only thirty lines: a real actor is comparatively affordable.** At $2–5 a line, 30 lines is $60–150 before minimums and fees; Fiverr's basic voice-over rights are non-commercial. **VERIFIED** (rates), **REPORTED** (Fiverr)[4](https://www.castingcall.club/guides/voice-actors-for-indie-games)[5](https://www.castingcall.club/average_rates)[6](https://www.fiverr.com/legal-portal/legal-terms/terms-of-service)
- **Player reaction can decide this regardless of quality:** shipped AI voices were removed after criticism, even when billed as a joke. **VERIFIED**[7](https://www.molleindustria.org/blog/future-no-thanks-update-now-with-no-ai-generated-voices/)[8](https://www.rockpapershotgun.com/future-no-thanks-dev-removes-ai-generated-voices-from-game-and-offers-refunds-to-players-who-feel-betrayed)[9](https://www.gamespot.com/articles/arc-raiders-now-has-fewer-ai-voices-as-dev-re-recorded-lines-amid-controversy/1100-6538780/)

## 2. Tools and steps

### Local tools (free; no subscription)

MIT permits users "to use, copy, modify, merge, publish, distribute, sublicense, and/or sell" copies, retaining the notice; Apache 2.0 grants a "perpetual, worldwide, non-exclusive, no-charge, royalty-free, irrevocable" licence.[3](https://github.com/resemble-ai/chatterbox)[10](https://raw.githubusercontent.com/QwenLM/Qwen3-TTS/main/LICENSE)

- **REPORTED — Kokoro 82M v1.0:** Apache; "permissive/non-copyrighted audio data" plus synthetic audio. Fixed built-in voices.[11](https://huggingface.co/hexgrad/Kokoro-82M)
- **REPORTED — Qwen3-TTS 1.7B:** Apache. VoiceDesign creates a voice from a description; Base clones that clip for reuse. Consent of training speakers not found.[12](https://github.com/QwenLM/Qwen3-TTS)[10](https://raw.githubusercontent.com/QwenLM/Qwen3-TTS/main/LICENSE)
- **REPORTED — Dia 1.6B, Sesame CSM-1B, Orpheus 3B:** Apache 2.0 per code or model metadata. Dia and CSM forbid impersonation without permission; Orpheus derives from Llama 3.2.[13](https://github.com/nari-labs/dia)[14](https://github.com/SesameAILabs/csm)[15](https://huggingface.co/api/models/sesame/csm-1b)[16](https://huggingface.co/api/models/canopylabs/orpheus-3b-0.1-ft)[17](https://github.com/canopyai/Orpheus-TTS/blob/main/LICENSE)
- **REPORTED — Chatterbox / Turbo:** MIT; outputs watermarked. Retired August 2026. 500,000 training hours; speaker consent not stated.[3](https://github.com/resemble-ai/chatterbox)[18](https://huggingface.co/ResembleAI/chatterbox)
- **REPORTED — StyleTTS2:** MIT code; pretrained-model voices need the speaker's permission or public disclosure that speech is synthesised. Inference uses a GPL package unless alternatives are chosen.[19](https://github.com/yl4579/StyleTTS2)
- **REPORTED — Conditional:** Higgs Audio 2 grants a "royalty-free limited license"; credit required, and over 100,000 annual users needs an expanded licence.[20](https://huggingface.co/bosonai/higgs-audio-v2-generation-3B-base/raw/main/LICENSE) Fish Audio Drama 3 (October 2026 licence) allows commercial use "only while Your Annual Revenue is less than USD 500,000", requires "Built with Fish Audio" credit and consent for identifiable voices.[21](https://raw.githubusercontent.com/fishaudio/fish-speech/main/LICENSE) IndexTTS-2 (current repo also has 2.5): royalty-free licence except for very large users, but outputs count as derivative works that must be deleted if the licence is revoked, and its Chinese disclaimer forbids unauthorised commercial use.[22](https://raw.githubusercontent.com/index-tts/index-tts/main/LICENSE)[23](https://raw.githubusercontent.com/index-tts/index-tts/main/DISCLAIMER)
- **REPORTED — Excluded as non-commercial:** F5-TTS pretrained models, "CC-BY-NC license due to the training data Emilia"[1](https://github.com/SWivid/F5-TTS); XTTS-v2, CPML "allows only non-commercial use of a machine learning model and its outputs"[2](https://huggingface.co/coqui/XTTS-v2/raw/main/LICENSE.txt); Fish S2 Pro, "Research and non-commercial use is permitted free of charge"[24](https://huggingface.co/fishaudio/s2-pro); Higgs Audio v3, "Released for research and non-commercial use", with a creator exception that doesn't name games.[25](https://huggingface.co/bosonai/higgs-audio-v3-tts-4b) **REPORTED — VibeVoice:** MIT code, but Microsoft removed the original TTS code after misuse; Realtime 0.5B is limited to research.[26](https://github.com/microsoft/VibeVoice)

### Online services

- **REPORTED — Inworld TTS-2:** On-Demand lists a "Commercial license" without a subscription, up to 70 minutes included, then $20 per million characters; Inworld assigns outputs to the customer.[27](https://inworld.ai/pricing)[28](https://inworld.ai/terms)
- **REPORTED — ElevenLabs (v3, v4):** Starter $6/month. Free plan has no commercial licence; beta output can't be used commercially. ElevenLabs says: "Content generated during a paid subscription can be used commercially, and indefinitely". Unused credits are lost on cancellation.[29](https://help.elevenlabs.io/hc/en-us/articles/13313564601361-Can-I-publish-the-content-I-generate-on-the-platform)[30](https://elevenlabs.io/docs/help-center/account/general/what-happens-to-my-content-after-my-subscription-ends)[31](https://elevenlabs.io/pricing) Library voice owners can withdraw voices, immediately if no notice period was set.[32](https://elevenlabs.io/docs/help-center/product/voices/voice-library/what-is-a-notice-period)
- **REPORTED — Cartesia:** commercial use from $5/month; free output: you "will not monetize" it.[33](https://www.cartesia.ai/pricing)[34](https://www.cartesia.ai/legal/terms)
- **REPORTED — Respeecher:** $5 for 20,000 characters, pay as you go; terms cover customers up to $1 million revenue. Respeecher says every cloned voice has the owner's consent.[35](https://www.respeecher.com/marketplace/pricing)[36](https://www.respeecher.com/marketplace/terms-of-use)[37](https://www.respeecher.com/game-development)
- **REPORTED — Altered (online and Windows desktop):** Creator $30/month billed annually, commercial use below $100k revenue or funding; Professional $90/month, "perpetual" commercial licence.[38](https://www.altered.ai/pricing/)
- **REPORTED — Closed:** Replica Studios closed 30 June 2025[39](https://x.com/ReplicaStudios/status/1927540992816623680); PlayHT closed end of 2025[40](https://play.ht/products/); Hume ended TTS access 13 November 2026.[41](https://dev.hume.ai/changelog)

### Auditions and Steam

1. For three candidates, use the same five lines: a normal instruction, a very short command, a shout, a breath-heavy line and a dry joke; match loudness and play them in the scene. **SPECULATION** Qwen's design-then-clone workflow avoids cloning a real person.[12](https://github.com/QwenLM/Qwen3-TTS)
2. Generate several takes, transcribe them to catch wrong words, and keep a record of model, licence and reference audio for every line. **REPORTED** for transcription checks.[42](https://github.com/resemble-ai/chatterbox/issues/97)
3. **VERIFIED — Steam:** "Pre-Generated: Any kind of content that ships with your game and is consumed by players that is created with the help of AI tools during development." "Live-Generated: Any kind of content created with the help of AI tools while the game is running." Live content also needs safeguard details.[43](https://partner.steamgames.com/doc/gettingstarted/contentsurvey)[44](https://www.pcgamer.com/software/ai/steam-updates-ai-disclosure-form-to-specify-that-its-focused-on-ai-generated-content-that-is-consumed-by-players-not-efficiency-tools-used-behind-the-scenes/) Valve introduced disclosure in January 2024[45](https://www.theverge.com/2024/1/10/24032678/valve-steam-generative-ai-rules-disclosure-pre-generated-live-illegal-content-copyright) and in January 2026 clarified that efficiency tools aren't the focus.[44](https://www.pcgamer.com/software/ai/steam-updates-ai-disclosure-form-to-specify-that-its-focused-on-ai-generated-content-that-is-consumed-by-players-not-efficiency-tools-used-behind-the-scenes/)[43](https://partner.steamgames.com/doc/gettingstarted/contentsurvey) **SPECULATION:** internal placeholders fully removed from the game, demos and marketing fall outside the current wording; public demos containing them would not.
4. **REPORTED — Store notice:** a section headed "AI Generated Content Disclosure", followed by "The developers describe how their game uses AI Generated Content like this:" and the developer's text.[46](https://store.steampowered.com/app/1808500/ARC_Raiders/?l=english&cc=gb)

### Real actor

- **REPORTED — Finding one:** Casting Call Club: post free and actors audition with your lines, no cut.[4](https://www.castingcall.club/guides/voice-actors-for-indie-games) Voice123: three free client projects monthly, then $25 each.[47](https://support.voice123.com/hc/en-us/articles/49443747043213-How-does-Pay-per-Project-work-for-clients) Backstage and Fiverr take voice-over listings.[48](https://help.backstage.com/en/articles/12633256-posting-a-casting-notice)[6](https://www.fiverr.com/legal-portal/legal-terms/terms-of-service)
- **REPORTED — Rights:** agree payment, use in the game, updates and trailers, credit, retakes and AI training/cloning in writing.[4](https://www.castingcall.club/guides/voice-actors-for-indie-games) Fiverr's basic voice-over right is "non-commercial"; commercial use needs a Commercial Rights buy-out.[6](https://www.fiverr.com/legal-portal/legal-terms/terms-of-service)
- **REPORTED — Unions:** SAG-AFTRA's 2025 game agreement requires consent and disclosure for digital replicas; consent can be suspended during strikes. SAG says its tiered agreement kept its separate terms.[49](https://www.sagaftra.org/contracts-industry-resources/interactive/2025-interactive-media-video-game-agreement) Tiers started at budgets of $250,000.[50](https://www.sagaftra.org/sag-aftra-expands-tiered-budget-agreement-indie-video-game-developers) Equity UK wants "informed consent, compensation and control"; its £300/hour minimum is an AAA recommendation.[51](https://www.equity.org.uk/advice-and-support/sector-specific-advice/video-games)[52](https://www.equity.org.uk/advice-and-support/sector-specific-advice/video-games/video-games-recommended-rate-card)
- **Options:** record your own placeholders, use AI placeholders, start with human auditions, or ship one tool throughout. **SPECULATION:** with only 30 lines, the case for separate prototype and release voices is weaker than for ARC Raiders, which used AI to test many alternative lines.[9](https://www.gamespot.com/articles/arc-raiders-now-has-fewer-ai-voices-as-dev-re-recorded-lines-amid-controversy/1100-6538780/)

### Unreal Engine 5.9 (Epic documentation; REPORTED unless marked)

1. **Loudness:** import WAV files (mono is **SPECULATION**). **REPORTED:** GANG's 2015 recommendation is −24 LUFS for console game mixes and −16 LUFS for portable games; this is not an individual dialogue-file target.[53](https://tim-reichert.com/your-game-is-too-loud/)
2. **Space:** Sound Attenuation asset: Inner Radius, Falloff Distance, Natural Sound or Inverse, Air Absorption, Occlusion. Enable Submix Send to send more reverb with distance.[54](https://dev.epicgames.com/documentation/en-us/unreal-engine/sound-attenuation-in-unreal-engine)
3. **Outdoor reverb:** enable Synthesis and DSP Effects, Create Impulse Response from an outdoor impulse, and put SubmixEffectConvolutionReverbPreset on a reverb submix; keep the dry voice separate. Convolution costs more CPU than algorithmic reverb.[55](https://dev.epicgames.com/documentation/en-us/unreal-engine/convolution-reverb-in-unreal-engine) A MetaSound can provide a reusable per-line processing graph.[56](https://dev.epicgames.com/documentation/en-us/unreal-engine/metasounds-the-next-generation-sound-sources-in-unreal-engine)
4. **Clarity:** make Dialogue, Crowd and Combat Sound Classes. Put a Sound Mix that lowers Crowd and Combat into Dialogue's Passive Sound Mix Modifiers.[57](https://dev.epicgames.com/documentation/en-us/unreal-engine/sound-classes-in-unreal-engine)[58](https://dev.epicgames.com/documentation/en-us/unreal-engine/audio-engine-overview-in-unreal-engine) Alternatively, add a Dynamics Processor to the Crowd/Combat submix and set External Submix to Dialogue.[59](https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/Utilities/Struct/MakeSubmixEffectDynamicsProcesso-?lang=en-US) Audio Modulation's Envelope Follower Generator can drive other parameters from an Audio Bus.[60](https://dev.epicgames.com/documentation/unreal-engine/audio-modulation-reference-guide-in-unreal-engine?lang=en-US)
5. **Priority and overlap:** Sound Class **Always Play** stops lower-priority sounds ejecting dialogue.[57](https://dev.epicgames.com/documentation/en-us/unreal-engine/sound-classes-in-unreal-engine) Set Sound Concurrency to Max Count 1, Limit to Owner, Prevent New or Stop Lowest Priority; assign it through Voice Management > Concurrency Set.[61](https://dev.epicgames.com/documentation/en-us/unreal-engine/sound-concurrency-reference-guide)
6. **Queue:** Dialogue Voice plus Dialogue Wave selects audio by speaker and listener; Epic says longer conversations will likely need a conversation manager.[62](https://docs.unrealengine.com/5.1/en-US/using-dialogue-voices-and-waves-in-unreal-engine/) **SPECULATION — suggested C++ design:** one dialogue component with a TArray queue, priorities and cooldowns; play with SpawnDialogueAttached or SpawnSoundAttached[63](https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UGameplayStatics/SpawnDialogueAttached?lang=en-US); advance to the next line on completion or interruption. Concurrency only stops or rejects sounds; it doesn't queue them.[61](https://dev.epicgames.com/documentation/en-us/unreal-engine/sound-concurrency-reference-guide)

## 3. Cases

1. **ARC Raiders / Embark (2026). V.** Licensed actors' voices generated extra lines; players objected.[9](https://www.gamespot.com/articles/arc-raiders-now-has-fewer-ai-voices-as-dev-re-recorded-lines-amid-controversy/1100-6538780/)[64](https://x.com/four_six_string/status/1988004547579834841) Embark re-recorded some lines[9](https://www.gamespot.com/articles/arc-raiders-now-has-fewer-ai-voices-as-dev-re-recorded-lines-amid-controversy/1100-6538780/) and later moved Celeste to Diana Gardner's captured performance.[65](https://primagames.com/news/arc-raiders-is-finally-replacing-its-awful-ai-voices-with-real-actors) Outcome: fewer AI lines; Embark's head called a real actor better.[9](https://www.gamespot.com/articles/arc-raiders-now-has-fewer-ai-voices-as-dev-re-recorded-lines-amid-controversy/1100-6538780/) ARC still launched successfully, per Prima.[65](https://primagames.com/news/arc-raiders-is-finally-replacing-its-awful-ai-voices-with-real-actors)
2. **The Finals / Embark (2023, older). R.** Commentators and most barks were AI, made within hours; Embark recorded breaths and grunts with staff. Actors criticised it; Embark said it wasn't trying to make games without actors.[66](https://www.eurogamer.net/the-finals-criticised-by-actors-and-designers-for-use-of-ai-commentator-voiceovers)
3. **Future? No Thanks! / Paolo Pedercini (Oct 2026). V.** Two robot characters used AI instead of already recorded human takes. After late disclosure and backlash, he restored human voices and offered refunds; updated build notes show the change.[7](https://www.molleindustria.org/blog/future-no-thanks-update-now-with-no-ai-generated-voices/)[8](https://www.rockpapershotgun.com/future-no-thanks-dev-removes-ai-generated-voices-from-game-and-offers-refunds-to-players-who-feel-betrayed)
4. **OBSESSED / solo developer (Oct 2026). R.** Players disliked AI voices; the developer removed all voices and asked reviewers to reconsider. Result unknown.[67](https://store.steampowered.com/news/app/4761360/view/693148560867200117?l=english)
5. **Manor Lords / Greg Styczeń (reported Dec 2026). R.** As a low-budget solo developer he hired actors on Fiverr and kept every recording. Cost not given.[68](https://www.pcgamer.com/games/city-builder/manor-lords-developer-reveals-that-he-doesnt-use-ai-voice-actors-because-theres-a-better-option-and-it-turned-out-really-well/)
6. **Chatterbox short lines / knochenhans (May 2025–Apr 2026). R.** Words like "Hi!" produced gibberish despite tuning. Others merged short lines, generated several candidates and checked them with Whisper; another user confirmed this worked. Issue remained open.[42](https://github.com/resemble-ai/chatterbox/issues/97)
7. **Unnamed retro indie game (Feb 2026). R.** Six characters voiced with ElevenLabs, about 45,000 credits, plus reverb and radio effects; author reported no complaints after about 850 downloads in four days. Self-reported, in a vendor-focused forum.[69](https://www.reddit.com/r/ElevenLabs/comments/1qv6qlh/fully_voiced_my_indie_game_using_elevenlabs_the/)
8. **The Jester and the Madman (Dec 2025). R.** All AI voices were replaced by people through Bone13 Productions; cost and reasons not given.[70](https://www.reddit.com/r/IndieGaming/comments/1pbfwe0/the_jester_and_the_madman_now_fully_voice_acted/)

## 4. AI faults and how to spot them

- **Gibberish, repetition, extra words:** mostly very short or unpunctuated lines. Hear nonsense; waveform shows an unusually long clip or repeated pattern. Check transcription.[42](https://github.com/resemble-ai/chatterbox/issues/97)
- **Flat narration or wrong humour:** one user built comedic pauses manually from separate takes.[71](https://www.reddit.com/r/ElevenLabs/comments/1wtbyr5/v3_audio_tags_did_my_whole_voice_cast/) @myriad_games found Kokoro "hit and miss" for story dialogue.[72](https://x.com/myriad_games/status/2114962920593297648) **SPECULATION:** listen to all 30 lines in sequence to compare identity and emotion.
- **Breaths, grunts, shouting:** Embark recorded non-verbal sounds itself in 2023.[66](https://www.eurogamer.net/the-finals-criticised-by-actors-and-designers-for-use-of-ai-commentator-voiceovers) I found no newer independent evidence on shouting. **SPECULATION:** look for flattened, clipped waveform peaks on shouts.
- **Sync and room noise:** generated word timestamps drifted up to 0.4 seconds for one user; check audio against captured film.[71](https://www.reddit.com/r/ElevenLabs/comments/1wtbyr5/v3_audio_tags_did_my_whole_voice_cast/) **SPECULATION:** zoom into quiet waveform ends for buzzing or cut-off breaths.
- **Leftover placeholders:** Clair Obscur shipped placeholder AI textures, patched five days later, and later lost two awards.[73](https://www.ign.com/articles/indie-game-awards-strips-clair-obscur-expedition-33-of-game-of-the-year-over-gen-ai-dev-says-placeholder-textures-were-patched-out-after-slipping-through-qa-process) **REPORTED** Scan the release build for placeholder files. **SPECULATION**
- **Hype:** Chatterbox's claim to beat ElevenLabs is a vendor comparison.[18](https://huggingface.co/ResembleAI/chatterbox)

## Gaps

No independent comparison of the acting qualities asked about was found; game examples above are described in writing, and I didn't listen to audio. Not tested on the RTX 3090 Ti. Unknown: typical actor turnaround, most vendors' voice-consent details, and what happens after cancelling Cartesia, Respeecher, Inworld or Altered. Couldn't open Replica or PlayHT sites (500/DNS errors), gated Orpheus and CSM model cards, or Hume's current retirement notice. Found no Steam-specific dialogue LUFS target and no Epic documentation of a dedicated dynamic EQ for this purpose. X returned mostly promotion and opinion.

## 5. Links

1. SWivid, F5-TTS — accessed 30 Dec 2026 — verified — https://github.com/SWivid/F5-TTS
2. Coqui, CPML 1.0.0 — accessed 30 Dec 2026 — verified — https://huggingface.co/coqui/XTTS-v2/raw/main/LICENSE.txt
3. Resemble AI, Chatterbox; MIT licence — Aug 2026 — verified — https://github.com/resemble-ai/chatterbox ; licence: https://raw.githubusercontent.com/resemble-ai/chatterbox/master/LICENSE
4. Buford Taylor, Casting Call Club guide — Nov 2026 — verified — https://www.castingcall.club/guides/voice-actors-for-indie-games
5. Casting Call Club, rates — Oct 2026 — verified — https://www.castingcall.club/average_rates
6. Fiverr, Terms of Service — accessed 30 Dec 2026 — verified — https://www.fiverr.com/legal-portal/legal-terms/terms-of-service
7. Paolo Pedercini, Molleindustria — 23 Oct 2026 — verified — https://www.molleindustria.org/blog/future-no-thanks-update-now-with-no-ai-generated-voices/
8. Edwin Evans-Thirlwell, Rock Paper Shotgun — 23 Oct 2026 — verified — https://www.rockpapershotgun.com/future-no-thanks-dev-removes-ai-generated-voices-from-game-and-offers-refunds-to-players-who-feel-betrayed
9. Eddie Makuch, GameSpot, ARC Raiders — 13 Mar 2026 — verified — https://www.gamespot.com/articles/arc-raiders-now-has-fewer-ai-voices-as-dev-re-recorded-lines-amid-controversy/1100-6538780/
10. Qwen, Apache 2.0 licence text — 2004; accessed 30 Dec 2026 — verified — https://raw.githubusercontent.com/QwenLM/Qwen3-TTS/main/LICENSE
11. hexgrad, Kokoro-82M — v1.0, 27 Jan 2025 — verified — https://huggingface.co/hexgrad/Kokoro-82M
12. Qwen, Qwen3-TTS (Apache 2.0) — accessed 30 Dec 2026 — verified — https://github.com/QwenLM/Qwen3-TTS
13. Nari Labs, Dia 1.6B — Jun 2025 update — verified — https://github.com/nari-labs/dia
14. Sesame, CSM — May 2025 update — verified — https://github.com/SesameAILabs/csm
15. Hugging Face API, CSM-1B metadata — 1 Dec 2025 — verified — https://huggingface.co/api/models/sesame/csm-1b
16. Hugging Face API, Orpheus metadata — 6 May 2025 — verified — https://huggingface.co/api/models/canopylabs/orpheus-3b-0.1-ft
17. Canopy Labs, Orpheus licence — accessed 30 Dec 2026 — verified — https://github.com/canopyai/Orpheus-TTS/blob/main/LICENSE
18. Resemble AI, Chatterbox model card — accessed 30 Dec 2026 — verified — https://huggingface.co/ResembleAI/chatterbox
19. Yinghao Aaron Li, StyleTTS2 — accessed 30 Dec 2026 — verified — https://github.com/yl4579/StyleTTS2
20. Boson AI, Higgs Audio 2 licence — 20 Jun 2025 — verified — https://huggingface.co/bosonai/higgs-audio-v2-generation-3B-base/raw/main/LICENSE
21. Fish Audio, Community Licence 1.0 — 13 Oct 2026 — verified — https://raw.githubusercontent.com/fishaudio/fish-speech/main/LICENSE
22. index-tts, bilibili licence — accessed 30 Dec 2026 — verified — https://raw.githubusercontent.com/index-tts/index-tts/main/LICENSE
23. index-tts, disclaimer — accessed 30 Dec 2026 — verified — https://raw.githubusercontent.com/index-tts/index-tts/main/DISCLAIMER
24. Fish Audio, S2 Pro — 2026; accessed 30 Dec 2026 — verified — https://huggingface.co/fishaudio/s2-pro
25. Boson AI, Higgs Audio — 2026; accessed 30 Dec 2026 — verified — https://huggingface.co/bosonai/higgs-audio-v3-tts-4b
26. Microsoft, VibeVoice — 5 Sep 2025 update — verified — https://github.com/microsoft/VibeVoice
27. Inworld, pricing — accessed 30 Dec 2026 — verified — https://inworld.ai/pricing
28. Inworld, terms — 24 Jan 2026 per search index — verified — https://inworld.ai/terms
29. ElevenLabs, publishing and commercial use — accessed 30 Dec 2026 — verified — https://help.elevenlabs.io/hc/en-us/articles/13313564601361-Can-I-publish-the-content-I-generate-on-the-platform
30. ElevenLabs, after subscription ends — 8 Oct 2026 per search index — verified — https://elevenlabs.io/docs/help-center/account/general/what-happens-to-my-content-after-my-subscription-ends
31. ElevenLabs, pricing — accessed 30 Dec 2026 — verified — https://elevenlabs.io/pricing
32. ElevenLabs, Voice Library notice period — accessed 30 Dec 2026 — verified — https://elevenlabs.io/docs/help-center/product/voices/voice-library/what-is-a-notice-period
33. Cartesia, pricing — accessed 30 Dec 2026 — verified — https://www.cartesia.ai/pricing
34. Cartesia, terms — accessed 30 Dec 2026 — verified — https://www.cartesia.ai/legal/terms
35. Respeecher, pricing — accessed 30 Dec 2026 — verified — https://www.respeecher.com/marketplace/pricing
36. Respeecher, Marketplace terms — 17 Jul 2024 — verified — https://www.respeecher.com/marketplace/terms-of-use
37. Respeecher, game development consent statement — accessed 30 Dec 2026 — reported — https://www.respeecher.com/game-development
38. Altered, pricing — accessed 30 Dec 2026 — verified — https://www.altered.ai/pricing/
39. Replica Studios on X, closure — 28 May 2025 — reported — https://x.com/ReplicaStudios/status/1927540992816623680
40. PlayHT, shutdown — 31 Dec 2025 — reported — https://play.ht/products/
41. Hume AI, TTS and EVI sunset — accessed via search; notice undated — reported — https://dev.hume.ai/changelog
42. knochenhans and commenters, Chatterbox issue 97 — 31 May 2025; last comment 1 Apr 2026 — verified — https://github.com/resemble-ai/chatterbox/issues/97
43. Valve, Content Survey — accessed 30 Dec 2026 — verified — https://partner.steamgames.com/doc/gettingstarted/contentsurvey
44. Andy Chalk, PC Gamer, Steam change — 16 Jan 2026 — verified — https://www.pcgamer.com/software/ai/steam-updates-ai-disclosure-form-to-specify-that-its-focused-on-ai-generated-content-that-is-consumed-by-players-not-efficiency-tools-used-behind-the-scenes/
45. The Verge, original Steam AI rules — 10 Jan 2024 — reported — https://www.theverge.com/2024/1/10/24032678/valve-steam-generative-ai-rules-disclosure-pre-generated-live-illegal-content-copyright
46. Embark Studios, ARC Raiders Steam page — accessed 30 Dec 2026 — verified — https://store.steampowered.com/app/1808500/ARC_Raiders/?l=english&cc=gb
47. Voice123, client projects — effective 1 Nov 2026 — verified — https://support.voice123.com/hc/en-us/articles/49443747043213-How-does-Pay-per-Project-work-for-clients
48. Backstage, posting a casting notice — 12 May 2026 — verified — https://help.backstage.com/en/articles/12633256-posting-a-casting-notice
49. SAG-AFTRA, 2025 agreement — 9 Jul 2025 — verified — https://www.sagaftra.org/contracts-industry-resources/interactive/2025-interactive-media-video-game-agreement
50. SAG-AFTRA, tiered-budget agreement — 27 Jun 2024 — verified — https://www.sagaftra.org/sag-aftra-expands-tiered-budget-agreement-indie-video-game-developers
51. Equity, video games guidance — accessed 30 Dec 2026 — verified — https://www.equity.org.uk/advice-and-support/sector-specific-advice/video-games
52. Equity, video games rate card — accessed 30 Dec 2026 — verified — https://www.equity.org.uk/advice-and-support/sector-specific-advice/video-games/video-games-recommended-rate-card
53. Tim Reichert, game loudness — updated 6 Sep 2026 — verified — https://tim-reichert.com/your-game-is-too-loud/
54. Epic, UE 5.9 Sound Attenuation — accessed 30 Dec 2026 — verified — https://dev.epicgames.com/documentation/en-us/unreal-engine/sound-attenuation-in-unreal-engine
55. Epic, UE 5.9 Convolution Reverb — accessed 30 Dec 2026 — verified — https://dev.epicgames.com/documentation/en-us/unreal-engine/convolution-reverb-in-unreal-engine
56. Epic, UE 5.9 MetaSounds — accessed 30 Dec 2026 — verified — https://dev.epicgames.com/documentation/en-us/unreal-engine/metasounds-the-next-generation-sound-sources-in-unreal-engine
57. Epic, UE 5.9 Sound Classes — accessed 30 Dec 2026 — verified — https://dev.epicgames.com/documentation/en-us/unreal-engine/sound-classes-in-unreal-engine
58. Epic, UE 5.9 Audio Engine Overview — accessed 30 Dec 2026 — verified — https://dev.epicgames.com/documentation/en-us/unreal-engine/audio-engine-overview-in-unreal-engine
59. Epic, UE 5.9 Submix Dynamics Processor — accessed 30 Dec 2026 — verified — https://dev.epicgames.com/documentation/unreal-engine/BlueprintAPI/Utilities/Struct/MakeSubmixEffectDynamicsProcesso-?lang=en-US
60. Epic, UE 5.9 Audio Modulation — accessed 30 Dec 2026 — verified — https://dev.epicgames.com/documentation/unreal-engine/audio-modulation-reference-guide-in-unreal-engine?lang=en-US
61. Epic, UE 5.9 Sound Concurrency — accessed 30 Dec 2026 — verified — https://dev.epicgames.com/documentation/en-us/unreal-engine/sound-concurrency-reference-guide
62. Epic, UE 5.1 Dialogue Voices and Waves — accessed 30 Dec 2026 — verified — https://docs.unrealengine.com/5.1/en-US/using-dialogue-voices-and-waves-in-unreal-engine/
63. Epic, UE 5.9 SpawnDialogueAttached — accessed 30 Dec 2026 — verified — https://dev.epicgames.com/documentation/unreal-engine/API/Runtime/Engine/UGameplayStatics/SpawnDialogueAttached?lang=en-US
64. @four_six_string on X — 10 Nov 2025 — verified — https://x.com/four_six_string/status/1988004547579834841
65. Syed Hamza Bakht, Prima Games — 6 Oct 2026 — verified — https://primagames.com/news/arc-raiders-is-finally-replacing-its-awful-ai-voices-with-real-actors
66. Ed Nightingale, Eurogamer, The Finals — 31 Oct 2023 — verified — https://www.eurogamer.net/the-finals-criticised-by-actors-and-designers-for-use-of-ai-commentator-voiceovers
67. OBSESSED developer, Steam news — 11 Oct 2026 — verified — https://store.steampowered.com/news/app/4761360/view/693148560867200117?l=english
68. Elie Gould quoting Greg Styczeń, PC Gamer — 1 Dec 2026 — verified — https://www.pcgamer.com/games/city-builder/manor-lords-developer-reveals-that-he-doesnt-use-ai-voice-actors-because-theres-a-better-option-and-it-turned-out-really-well/
69. Reddit r/ElevenLabs, author not shown — 3 Feb 2026 per search index — verified — https://www.reddit.com/r/ElevenLabs/comments/1qv6qlh/fully_voiced_my_indie_game_using_elevenlabs_the/
70. Reddit r/IndieGaming, author not shown — 1 Dec 2025 per search index — verified — https://www.reddit.com/r/IndieGaming/comments/1pbfwe0/the_jester_and_the_madman_now_fully_voice_acted/
71. Reddit r/ElevenLabs, author not shown — about Sep 2026 (shown as 3 months ago) — verified — https://www.reddit.com/r/ElevenLabs/comments/1wtbyr5/v3_audio_tags_did_my_whole_voice_cast/
72. @myriad_games on X — 27 Oct 2026 — verified — https://x.com/myriad_games/status/2114962920593297648
73. Wesley Yin-Poole, IGN — 22 Dec 2025 — verified — https://www.ign.com/articles/indie-game-awards-strips-clair-obscur-expedition-33-of-game-of-the-year-over-gen-ai-dev-says-placeholder-textures-were-patched-out-after-slipping-through-qa-process

```text
RESEARCH BRIEF
Question: Which voices can a small team use for about 30 lines by one trainer in a commercial Steam game, under which licences and Steam rules, what does an actor cost, and how is dialogue mixed in UE 5.9?

Key findings:
- VERIFIED: Free local commercial options include Kokoro and Qwen3-TTS; several popular models are restricted to non-commercial use (licences checked 30 Dec 2026). https://huggingface.co/hexgrad/Kokoro-82M https://github.com/QwenLM/Qwen3-TTS https://github.com/SWivid/F5-TTS https://huggingface.co/coqui/XTTS-v2/raw/main/LICENSE.txt
- REPORTED: Chatterbox was retired in August 2026 and remains MIT-licensed. https://github.com/resemble-ai/chatterbox
- VERIFIED (Jan 2026 update): Steam requires disclosure of AI content that ships and is consumed by players, and of live-generated content; efficiency tools are not the focus since January 2026. https://partner.steamgames.com/doc/gettingstarted/contentsurvey https://www.pcgamer.com/software/ai/steam-updates-ai-disclosure-form-to-specify-that-its-focused-on-ai-generated-content-that-is-consumed-by-players-not-efficiency-tools-used-behind-the-scenes/
- REPORTED (Nov 2026): Indie non-union voice work is about $2–5 per line. https://www.castingcall.club/guides/voice-actors-for-indie-games
- REPORTED (checked 30 Dec 2026): Fiverr's basic voice-over purchase is non-commercial. https://www.fiverr.com/legal-portal/legal-terms/terms-of-service
- VERIFIED (Mar and Oct 2026): Some games, including ARC Raiders, replaced criticised AI voices with human recordings. https://www.gamespot.com/articles/arc-raiders-now-has-fewer-ai-voices-as-dev-re-recorded-lines-amid-controversy/1100-6538780/ https://www.molleindustria.org/blog/future-no-thanks-update-now-with-no-ai-generated-voices/
- REPORTED (checked 30 Dec 2026): UE 5.9 can limit overlapping sounds with Sound Concurrency, but this does not queue lines; Epic points to a custom conversation manager for longer conversations. https://dev.epicgames.com/documentation/en-us/unreal-engine/sound-concurrency-reference-guide https://docs.unrealengine.com/5.1/en-US/using-dialogue-voices-and-waves-in-unreal-engine/

Open questions: Which voice delivers this particular performance best? What will an actor quote, and how quickly? Does the final file set contain any AI audio?

Confidence: High on licence and Steam wording; medium on actor costs; low on comparative acting quality.
```
