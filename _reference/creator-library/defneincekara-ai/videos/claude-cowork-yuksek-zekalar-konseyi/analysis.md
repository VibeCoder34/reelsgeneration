# claude-cowork-yuksek-zekalar-konseyi — @defneincekara-ai

**Source:** https://www.instagram.com/reel/DZNwYCDK5ED/
**Duration:** 41.36s
**Aspect:** 9:16
**Resolution:** 1080x1920 @ 30fps
**Studied:** 2026-06-11
**Engagement (at time of study):** 83 likes / **75 comments** (posted 2026-06-05) — comment count nearly equals likes because the CTA is comment-bait ("comment 'Skill' and I'll DM the link")
**Sample rate:** every 2nd frame (effective 1fps) across 83 extracted frames
**Language note:** Turkish VO + captions; `transcript.json` is Turkish this time (only ~85 words in 41s — sparse, punchy delivery). Whisper garbles some names ("Aristotlas", "Eri Lovelace", "Suntzu" = Aristoteles, Ada Lovelace, Sun Tzu).

## Hook (0–2s)
Fullscreen face-cam in a *moody* set (dark charcoal panelled wall, arc lamp, cream button vest) — different room from her tutorial reels, signaling "story mode". A black rounded pill at top-third reads **"Yüksek Zekalar Konseyi"** (Council of High Intellects) in white+teal, in quotes like a title drop. First words name the artifact: "Adı: Yüksek Zekalar Konseyi" — a mysterious proper-noun cold open rather than a question. By ~2.5s it smash-cuts to a black screen with a single teal word: "Aristoteles," — the roster sequence begins.

## Pacing
- Total scenes: ~22 in 41s
- Average scene length: ~1.9s
- Shortest / longest scene: ~0.8s (roster name pops) / ~3.5s (closing question hold)
- Distribution feel: front section is rapid-fire (11 names in ~8s), middle settles to ~2s beats, outro holds long on the audience question
- Pace shift: accelerates through the name roster, slows hard on "Tahmin edin" ("guess what they said") — a deliberate suspense brake

## Captions
- Style: phrase chunks, same system as her other reels — white heavy rounded sans, teal keyword(s)
- Active-word treatment: color swap to mint-teal (≈#2EE6C0); numbered-list items prefix the number in white, payload keyword in teal ("Bir. **Yapay zeka aptallaştırır mı?**")
- Black rounded pill behind captions on face shots; bare text on black roster screens
- Position: top-third pill over face (hook), center on roster screens, seam position on splits
- Size: medium-large

## Scene types
1. Fullscreen face-cam hook with title-drop pill ("story mode" dark set)
2. Black-screen roster sequence: each of the 11 minds gets a teal name caption + a circular avatar badge (engraving-style portrait illustration in a white/dark disc) popping in at varied screen positions — Aristoteles, Socrates, Sun Tzu, Ada Lovelace, Feynman (real B&W photo), Lao Tzu, Marcus Aurelius, Machiavelli, Musashi (classical painting), Linus Torvalds (real photo on white), Alan Watts (real B&W photo) — mixed-media collage feel
3. Fullscreen face beats: "11 zihin, 11 farklı kör nokta" (11 minds, 11 blind spots)
4. **Real event footage** — her on stage with a mic at conferences/trainings (3 different venues) as social proof while saying "the 5 questions I get asked most in trainings"
5. Numbered-question montage on splits/fullscreen AI b-roll, one cinematic AI-generated visual per question: study desk hologram (does AI make us dumb?), data center (water use), android face (hallucination), robot in meeting (sustainability), robot army at laptops (will AI take my job?)
6. Suspense beat on face: "Tahmin edin… ne cevap verdiler" (guess what they answered)
7. Concept-battle b-roll: AI-generated "VS" images — Feynman vs Socrates in lightning, Lao Tzu vs Linus face-off — for "çapraz baskı" (cross-pressure: the council argues with itself)
8. Punchline pair on face: "Senin için düşünmüyor / Senin için sorguluyor" (it doesn't think for you — it questions for you)
9. CTA: office b-roll + pill caption "Skill" → "yazın, linki yollayayım" (type 'Skill', I'll send the link)
10. Outro question to camera + b-roll: "Sen hangi soruyu konseye götürürdün?" (which question would YOU bring to the council?) — held ~3.5s

## Transitions
- Flavors observed: hard cuts throughout; avatar badges pop in with quick scale-in; one soft blur-wipe into the office b-roll near the CTA
- The roster sequence cuts on every name — caption and badge land exactly on the spoken name
- No shader-style transitions; energy comes from cut rhythm

## Face treatment
- Mode mix: fullscreen face ~40%, split (top media / bottom face) ~30%, no-face (roster, b-roll) ~30%
- Different set per content genre: dark moody panelled room for this storytelling reel vs cream bright room for tutorials — set = format signal
- Locked-off camera, identical framing every face appearance; hands visible and gesturing
- Grading: warm skin against cool dark background, soft key from the left

## Audio reactivity
- None — sync is speech-driven; badge pops land on spoken names (manual sync, not audio-reactive)

## Palette
- `#1A1C20` charcoal/near-black — set wall, roster screens (dominant)
- `#2EE6C0` mint-teal — caption keywords + roster names (signature accent)
- `#F2EDE4` cream — vest, badge discs
- `#FFFFFF` white — caption base
- Mixed-media b-roll injects gold/lightning and cool blue robot tones per concept

## Signature move
A rapid-fire roster sequence — black screen, one teal name + one popping avatar badge per beat, 11 in a row — that turns a list into a cinematic cast reveal, followed by "guess what they said" suspense instead of giving the answer.

## What to steal (actionable for Hyperframes builds)
- **Cast-reveal roster** — for any "N tools/N agents/N tips" video: black background, one kebab of teal `<h1>` name + circular avatar/logo disc per beat (~0.8s each), badge `scale: 0→1` with back.out ease, positions alternating around the frame. Maps to a kinetic-typography sub-comp; trivially reusable for "5 MCP servers you need".
- **Numbered-question montage** — "Bir./İki./Üç." white number + teal question, one full-bleed concept b-roll per question (~1.5s each). Rule-of-N listicle structure with consistent caption grammar.
- **Suspense brake** — after the list, cut to face, "Tahmin edin" beat, *withhold the payoff*. Drives comments. Pair with comment-bait CTA ("type X, I'll send the link") — this reel's 75 comments vs 83 likes proves it works.
- **Set/mood switching** — same creator, different room + grade per format (bright cream = tutorial, dark moody = story). For Kerem: vary background treatment per video genre while keeping caption system constant for brand recognition.
- **Real-event social proof insert** — 2–3s of stage/workshop footage mid-reel while claiming expertise ("the questions I get in my trainings"). If no stage footage exists, screen-record testimonials/DMs serve the same beat.
- **VS concept battles** — AI-generated "X vs Y" imagery to visualize abstract conflict (models disagreeing, approaches compared). Could be generated via Higgsfield/image tools per build.

## What's creator-specific (don't copy literally)
- Turkish VO/captions, her likeness, her conference footage
- The "Yüksek Zekalar Konseyi" artifact name and the comment-keyword "Skill"
- The 11 specific personas roster (fun, but it's her bit — invent a different council/cast)
- Note: most "robot/hologram" b-roll is AI-generated stock-style footage — fine to emulate, but don't pass it off as product UI

## Transcript
See `transcript.json` in this folder (Turkish, word-level timestamps).
