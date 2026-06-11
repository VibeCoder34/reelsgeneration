# bilgisayarinda-47-yabanci-uygulama — @defneincekara-ai

**Source:** http://instagram.com/reel/DZF3MLrqHDi/
**Duration:** 69.23s
**Aspect:** 9:16
**Resolution:** 1080x1920 @ 30fps
**Studied:** 2026-06-11
**Engagement (at time of study):** 98 likes / 29 comments (posted 2026-06-02) — comment-bait CTA again ("type REHBER, I'll send the Turkish guide")
**Sample rate:** every 4th frame (effective 0.5fps) across 138 extracted frames
**Language note:** Turkish VO + captions; `transcript.json` is Whisper's English translation, quite garbled in spots ("the secret car that its team protected" = the tool Perplexity open-sourced; "Bumblebee" is the actual tool name). Timestamps accurate.

## Hook (0–2s)
Split layout: top half is an uncanny AI-generated b-roll of *many strangers standing around inside a house* staring at phones; bottom half is the talking head mid-sentence (fourth distinct set: slate-gray textured wall, cream vest). Caption: "Şu an evinde **tanımadığın** 47 kişi dolaşıyor olsa…" ("If 47 strangers were walking around your house right now — would you notice?"). A fear-hook analogy with an oddly specific number (47), resolved in the next beat: "that's exactly what the apps on your computer are doing."

## Pacing
- Total scenes: ~26 in 69s
- Average scene length: ~2.6s
- Shortest / longest scene: ~1.2s / ~4.5s (tweet receipt + pipeline diagram holds)
- Distribution feel: medium; analogy section breathes, audience-targeting montage chops fast (4 personas in ~6s), CTA section slows
- Pace shift: accelerates at the persona list, hits a comedic spike at the "COMPUTER BUG" popup collage, then settles into honest-limitations + CTA

## Captions
- Same constant system: white heavy rounded sans, teal keywords, phrase chunks, black pill on busy backgrounds
- Numbers and product names in teal ("47 kişi", "Perplexity", "Windows")
- Position: seam between split halves; lower-third on fullscreen b-roll

## Scene types
1. Split hook: AI-generated "strangers in the house" b-roll over face — visual metaphor scene
2. Fullscreen b-roll metaphor chain: pickpocket close-up ("if someone stole your wallet you'd call the police"), wallet at counter
3. Fullscreen face beats for rhetorical questions ("why does nobody stop data-stealing apps?")
4. Split: laptop with app-icon clutter flying around screen — install-anxiety visualization
5. Cinematic b-roll + 3D "data tunnel" motion graphics for the unknown-background-processes idea (neon grid corridor with file icons, red/green nodes)
6. Glitch black screen with scrolling "Hacked_0101_Error" matrix text — "Hangileri güvenli?" ("which ones are safe?")
7. Spy-desk b-roll (phones + laptops with trackers) — "Hangileri seni izliyor?" ("which ones watch you?")
8. Fullscreen face: "Cevap: kimse bilmiyor." (nobody knows) — suspense answer beat
9. **Tweet receipt**: @perplexity_ai post announcing open-source Bumblebee, yellow highlighter sweep across the key line, 1.2M views visible — credibility anchor
10. Fullscreen "Bumblebee Scanning Pipeline" architecture diagram on black ("ücretsiz dağıttı" — released it free)
11. Tool-in-action splits: futuristic dashboard b-roll, "lists every guest in your house in seconds"
12. **Audience-targeting montage**: 4 fast cinematic b-rolls — content creator (camera rig), freelancer (cash/desk), small team (office), customer-data holder — "this concerns YOU if…"
13. Docs scroll over face: Perplexity blog page slowly scrolling while she summarizes ("it answers 'who's in my house'")
14. Joke beat: real photo (Sundar Pichai + man with a yellow wheel) — visual pun while admitting "Bumblebee won't lock the door for you"
15. Retro red "COMPUTER BUG ⚠ Dismiss" popup collage — multiplying alert windows, comedic honesty ("it just says: look, 47 people are inside")
16. Honest-limitations beats: Mac on desk ("right now only Mac and Linux"), Windows laptop ("not ready for Windows users yet")
17. **Self-referential cross-promo**: mock IG profile UI showing her own account + previous reel with Follow button ("istiyorsan…")
18. CTA: mock comment box typing "REHBER" — "Türkçe rehberi gönderiyorum" (I'll send the Turkish guide)

## Transitions
- Hard cuts dominate; glitch-flash into the "Hacked" matrix screen; popup-multiplication as a transition gag
- Highlighter sweep on the tweet (consistent receipts device across her reels)
- Docs scroll-over-face = a moving top-half while the anchor face stays still

## Face treatment
- Mode mix: split (top media / bottom face) ~50%, fullscreen face ~20%, no-face b-roll/graphics ~30%
- Fourth distinct set (slate-gray wall) — confirms set-per-video rotation; framing and caption system identical
- Locked-off, centered, hands gesturing in fullscreen shots

## Audio reactivity
- None; speech-phrase-driven cuts throughout

## Palette
- `#6B6F73` slate gray — set wall (dominant base this episode)
- `#2EE6C0` mint-teal — caption keywords (constant)
- `#D7263D` alarm red — COMPUTER BUG popups, danger nodes in data tunnel
- `#0E0E10` black — glitch screens, pipeline diagram bg
- `#F2EDE4` cream — vest, docs pages, tweet card

## Signature move
A fear-analogy cold open with an oddly specific number ("47 strangers in your house") that gets paid off twice — first as the problem (your installed apps), then as the punchline of the tool's honest limitation ("it won't lock the door; it just tells you 47 people are inside").

## What to steal (actionable for Hyperframes builds)
- **Analogy-first product intro** — open with a physical-world fear metaphor (strangers in house / pickpocket) for an abstract tech risk, THEN name the tool at ~30s. The tool is the answer to a story, not the subject line.
- **Oddly specific number as a motif** — pick one concrete number (47) and reuse it in hook, caption, and punchline; far stickier than "many apps".
- **Question cascade on glitch screens** — "Which are safe? / Which watch you? / Nobody knows." Three rhetorical beats, each on its own stylized full-bleed background (matrix text, spy desk), then a deadpan answer on the face. Great tension-builder; trivial as kinetic-type scenes with a `glitch` registry block.
- **Honest-limitations beat** — explicitly state what the tool does NOT do and platform gaps ("Mac/Linux only, no Windows yet"). Builds trust and pre-empts comment corrections; give it its own scene with matching b-roll.
- **Audience-call-out montage** — "if you're a creator / freelancer / small team / handle customer data" with one 1.5s b-roll each; tells viewers the video is for them mid-way, right before the CTA.
- **Receipts pattern (again)** — official tweet screenshot + yellow highlighter sweep + view count visible. Same reusable `scaleX` highlight sweep as her other reels.
- **Comment-keyword CTA with on-screen mock** — show a fake comment box typing the keyword ("REHBER"). Drove 29 comments here. Mock UI is a simple HTML card in Hyperframes.
- **Retro popup-collage gag** — multiplying red alert windows for "the computer is screaming at you" energy; maps to staggered card pop-ins (`macos-notification` block restyled, or plain divs).

## What's creator-specific (don't copy literally)
- Turkish VO/captions, her likeness, the slate-wall set
- "REHBER" keyword and her DM-the-guide funnel
- The Pichai/yellow-wheel inside-joke photo
- The "47" motif itself — pick your own specific number per story
- Bumblebee/Perplexity subject matter (the format transfers to any tool drop)

## Transcript
See `transcript.json` in this folder (English auto-translation; garbled in spots — "Bumblebee" is the real tool name, "secret car/vehicle" = "tool").
