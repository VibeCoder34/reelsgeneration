# claude-opus-4-8-guncelleme — @defneincekara-ai

**Source:** https://www.instagram.com/reel/DZA5aNVKEaS/
**Duration:** 69.04s
**Aspect:** 9:16
**Resolution:** 1080x1920 @ 25fps (source)
**Studied:** 2026-06-11
**Engagement (at time of study):** 96 likes / 2 comments (posted 2026-05-31)
**Sample rate:** every 4th frame (effective 0.5fps) across 138 extracted frames
**Language note:** Turkish VO + captions; `transcript.json` is Whisper's rough English translation (mangles names: "Claude Günceland", "anthropologist" = Anthropic). Word timestamps accurate.

## Hook (0–2s)
Fullscreen face-cam in a third set (bright modern office, daylight windows, navy studded vest over white tee). A floating browser screenshot of Anthropic's release-notes text hovers *above her head*, with a white Claude-logo card popping over it. Black pill caption: "Claude **güncellendi**." ("Claude got updated"). First sentence frames the filter promise: "Onlarca değişiklik var ama 4.7'den asıl farkı iki şey" — "there are dozens of changes, but only two actually matter." A curation hook: *I read the changelog so you don't have to.*

## Pacing
- Total scenes: ~28 in 69s
- Average scene length: ~2.4s
- Shortest / longest scene: ~1.0s / ~4.5s (animated bar chart hold)
- Distribution feel: medium, breathing — slower than her 41s/59s reels; news-explainer cadence with holds on stat cards
- Pace shift: rapid floating-window swaps in the intro (proof montage), long dramatic holds in the dark "HONESTY" motion-graphics block, settles for the closing thesis to camera

## Captions
- Style: same system — phrase chunks, white heavy rounded sans, teal keywords, black pill
- On dark motion-graphic scenes the pill caption sits low and small, ceding the frame to the graphics
- Numbers in captions get teal ("2.5 kat **hızlı** çalışıyor" / "üç kat ucuz")
- Position: lower-third under face or under floating windows; center-bottom on graphic cards

## Scene types
1. Face + floating-window collage: browser article, Claude logo card, terminal with an 81-agent verify swarm, GitHub PR by claude-code[bot] — rapid credibility montage hovering above her head
2. Black brand card: ANTHROPIC wordmark, teal pill "Opus 4.8'i" (logo-outro style used mid-video)
3. "Liste uzun:" beat on pure black — comedic pause before the list
4. **Slide-with-PIP**: cream "Latest Updates" deck, bullets revealing line-by-line (Sharper Reasoning / A Major Leap in Mathematics / Effort Control…), her live face in a circular PIP badge top-right — narrated slide scene
5. Pricing cards: "Regular" vs "Fast mode" stacked cards with $/MTok numbers
6. Summary card: "CLAUDE OPUS 4.8" + three mini-cards SAME PRICE / MORE EFFICIENT / MOST HONEST (icon + 2-word label each)
7. Dismissal beat to camera: "ama çoğu seni ilgilendirmez" ("most of this doesn't concern you") — the curation persona
8. Flat vector illustration: orange connector-robots around a Claude card on powder blue — playful palate cleanser
9. **Real UI screen-recs**: claude.ai model picker with effort menu (Low/Medium/High/Max, Adaptive thinking); Claude Code terminal `/effort`, `/model`, fast-mode toggles — floating-window style above face
10. Tweet receipt: @claudeai post with a yellow highlighter sweep across "three times cheaper than before"
11. Dark "HONESTY" motion-graphics block: badge pill → giant counter digit → "4× MORE HONEST THAN 4.7" with scales icon → strikethrough of "I'm confident this is right." (less hand-holding)
12. Claude Code bug-catch demo: buggy checkout code, "3 PROBLEMS it should have caught" panel
13. Slide-with-PIP again: code card + "4× LESS LIKELY" stat + "Trust the hand-off" line
14. **Animated benchmark bar chart**: "ALIGNMENT — Misaligned behavior ↓ lower is better"; bars grow staggered (Sonnet 4.6: 2.50, Mythos: 1.75 green, Opus 4.7: 2.40, Opus 4.8: 1.85 glowing white), dashed threshold line, pill annotation "You can actually trust what it's doing."
15. Thesis close to camera: "the real news isn't the model — the tool now pushes back at you"; sign-off: "İşine yarayan kısmını anlatıyorum, günlük gürültüsünü değil" ("I tell you the part that helps your work, not the daily noise") — recurring tagline

## Transitions
- Hard cuts dominate; floating windows pop/scale in over the static face
- Slide bullets animate in line-by-line; bar chart bars grow with stagger
- One yellow-highlighter sweep on the tweet (receipts device, shared with reel 1's teal sweep)

## Face treatment
- Mode mix: fullscreen face with floating UI windows above head ~45%; circular PIP badge on slides ~15%; no-face graphic/motion blocks ~40%
- Third distinct set (bright office) — confirms set-per-video rotation while caption system stays constant
- Locked-off, centered, hands gesturing; warm grade against cool office glass

## Audio reactivity
- None; everything keyed to speech phrases. Bar-chart growth + bullet reveals are manually timed to the VO.

## Palette
- `#F2EDE4` cream — slide decks, light scenes
- `#0E0E10` near-black — brand cards, HONESTY/ALIGNMENT motion blocks
- `#2EE6C0` mint-teal — caption keywords (constant across all her reels)
- `#E8744F` Anthropic coral — logo cards, vector illustration, "4×" numerals
- `#3FBF6F` green + glowing white — chart bars (semantic: green=good, glow=the hero)

## Signature move
Floating UI windows and stat cards that hover above her head while she talks — then the video periodically goes "lights off" into full-screen dark motion-graphics (counter digits, 4× stat, animated benchmark bars) for the numbers that deserve drama.

## What to steal (actionable for Hyperframes builds)
- **Floating-window collage** — face fullscreen, screenshots/terminals as rounded-corner cards popping in above the head (scale 0.9→1 + fade, drop shadow). Cheaper than split-screen re-layout and keeps the face big. Direct Hyperframes pattern: absolutely-positioned wrapper divs over the face video track.
- **Slide-with-PIP narrator** — render a clean "deck slide" (title + bullets revealing line-by-line) with the speaker in a circular PIP badge. Maps to a sub-composition with a masked circular video div; great for "changelog" or list videos.
- **Dark stat-drama block** — for the 1–2 numbers that matter: cut to black, badge pill label ("HONESTY"), giant numeral with count-up, one-line kicker ("4× MORE HONEST THAN 4.7"), icon. MOTION_PHILOSOPHY-compatible (black canvas, one idea per beat).
- **Animated benchmark bar chart** — `data-chart`-style staggered bar growth, competitor bars gray, hero bar glowing, dashed threshold line, caption annotation pill. Perfect for any model/tool comparison reel.
- **Receipts with highlighter** — official tweet/doc screenshot + animated highlighter sweep over the key clause. Builds trust in news content; reusable `scaleX` sweep.
- **Curation persona framing** — open with "dozens of changes, only two matter", explicitly dismiss the rest ("most of this doesn't concern you"), close with the tagline ("I tell you what helps your work, not the noise"). A repeatable news-format skeleton for AI-tool updates.

## What's creator-specific (don't copy literally)
- Turkish VO, her likeness, her three rotating sets
- Her tagline ("İşine yarayan kısmını anlatıyorum, gürültüsünü değil") — write an equivalent, don't translate hers
- Anthropic coral palette is topic-driven (Claude news); keep Kerem's brand tokens for non-Claude topics
- The "Latest Updates" deck typography mimics Anthropic's serif style — fine for Claude news, not a general template

## Transcript
See `transcript.json` in this folder (English auto-translation; timestamps accurate).
