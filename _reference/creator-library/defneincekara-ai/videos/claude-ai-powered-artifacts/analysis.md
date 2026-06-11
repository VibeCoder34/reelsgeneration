# claude-ai-powered-artifacts — @defneincekara-ai

**Source:** https://www.instagram.com/reel/DZabwLOKbN_/
**Duration:** 59.42s
**Aspect:** 9:16
**Resolution:** 1080x1920 @ 30fps
**Studied:** 2026-06-11
**Engagement (at time of study):** 115 likes / 5 comments (posted 2026-06-10)
**Sample rate:** every 3rd frame (effective ~0.7fps) across 119 extracted frames
**Language note:** Spoken audio + captions are Turkish. `transcript.json` came back as Whisper's English *translation* of the Turkish VO (word timestamps still accurate). "Cloud Code" in the transcript = "Claude".

## Hook (0–2s)
Opens on the signature split layout already in place: top half is a flat coral/orange panel (Anthropic brand orange) with a white Claude starburst logo, bottom half is the locked-off talking head (woman, white blouse, cream interior) mid-sentence. Caption at the seam: "Claude **kullanıyorsun**" — white bold sans with the keyword in mint/teal. By ~1.5s the top panel cuts to a black title card reading "ARTIFACTS • LIVE" while the caption advances to "Peki **AI-powered artifacts**". First words: "Claude kullanıyorsun. Peki AI-powered artifacts özelliğini hiç açtın mı?" ("You use Claude. But have you ever opened the AI-powered artifacts feature?") — a direct you-statement + gap-tease question in the first 3 seconds.

## Pacing
- Total scenes: ~25 distinct visual states in 59s
- Average scene length: ~2.2s
- Shortest / longest scene: ~1.0s / ~4.0s
- Distribution feel: medium-chopped, very steady — the bottom-half face is a constant anchor while the top half swaps every 1.5–2.5s, so it *feels* faster than the cut rate
- Pace shift: middle section (features list, ~35–50s) chains rapid 1.5s top-half swaps per listed feature; the final CTA (~56–59s) settles into longer holds

## Captions
- Style: phrase chunks (2–4 words per line, 1–2 lines), advancing with speech — not word-by-word karaoke
- Font feel: heavy rounded geometric sans (Poppins/Montserrat-Bold feel), white, no stroke; sometimes on a black rounded pill (fullscreen face or busy b-roll), bare with subtle shadow otherwise
- Active-word treatment: keyword(s) of each chunk swapped to mint/teal (≈#2EE6C0) — emphasis by color, no scale pops
- Position: at the seam between top media and bottom face in split mode; lower-third or dead-center on fullscreen scenes
- Size relative to frame: medium-large (~5% of frame height per line)

## Scene types
1. Split-screen hook: coral Claude-brand panel over talking head (stamp-like brand card)
2. Split: black "ARTIFACTS • LIVE" kinetic title card over face
3. Split: dashboard mock + icon constellation over face — product/UI showcase
4. Fullscreen b-roll cutaway — stock person gesturing "no" ("Çoğu kişi hayır diyor")
5. Fullscreen b-roll — man at laptop ("Çok az kişi kullanıyor")
6. Split: real claude.ai Artifacts screen-recording over face (genuine UI capture)
7. Split: artifact-creation UI capture over face
8. Fullscreen docs scroll: Claude Support help page with animated teal highlighter sweeps over bullet points (reads like hand-marked study notes)
9. Fullscreen b-roll — laptop closing ("kapatırsın")
10. Fullscreen talking head with black-pill captions (the "lean-in" beat: "Claude'un kendi API'sini gömebiliyorsun")
11. Fullscreen cinematic AI b-roll — holographic dashboards in clouds, glowing brain (concept visualization)
12. Laptop close-up b-rolls with branded "Claude ARTIFACTS" dashboard mockups — feature montage ("veriyi yorumluyor / fikir üretiyor / hepsi panelin içinde")
13. Fullscreen screen-recording of claude.ai on coral letterbox background ("Sadece ne istediğini söylüyorsun") + zoomed sidebar detail ("Claude kodu")
14. Cinematic b-roll man + holo-screen — "API anahtarı yok, kurulum yok" negation beats
15. Rapid feature list on splits: content calendar, competitor scan, performance data, decision tables — one top-half swap per feature
16. Real Claude Customize → Connectors → Gmail screen-recording (motion-blur whip into it)
17. Payoff b-roll: stressed woman at cluttered desk → "haftada 30 saat geri geldi" (30 hours/week back)
18. CTA: callback to Claude ARTIFACTS branded b-roll + "başlama anın bu" ("this is your moment to start") — verbal loop back to the hook question

## Transitions
- Flavors observed: hard cuts dominate (top-half swaps); occasional horizontal motion-blur whip into screen-recordings; teal highlighter-sweep as an in-scene reveal device
- Rotation cadence: hard cut is the default; whips reserved for entering "real UI" segments
- Signature: the top half changes while the bottom face never moves — the cut energy lives entirely in the media zone

## Face treatment
- Mode mix: bottom-half static face for ~60% of scenes; fullscreen face for emphasis beats; ~25% fullscreen b-roll with no face
- Grading feel: bright, warm, low-contrast — cream/ivory room, white blouse, soft daylight; reads "trustworthy educator", not "hype creator"
- No Ken Burns, no camera motion — completely locked off, identical framing every appearance (likely a single take or an AI-avatar-grade consistent setup)
- Framing: centered, head just under the seam line, generous headroom used by captions

## Audio reactivity
- Text pulses on beat: no
- Background reactivity: no
- Sync is purely speech-driven: caption chunks and top-half swaps land on phrase boundaries

## Palette
- `#E8744F` Anthropic coral/orange — brand panels + letterbox (dominant accent)
- `#2EE6C0` mint/teal — caption keywords + highlighter sweeps (signature accent)
- `#F4EFE9` cream/ivory — room, claude.ai UI background
- `#0E0E10` near-black — title cards, caption pills, dark dashboard mockups
- `#FFFFFF` white — caption base text, blouse

## Signature move
A never-moving bottom-half talking head anchors the frame while the top half swaps every ~2s between real screen-recordings, branded mockups, and cinematic b-roll — with every caption keyword color-flipped to mint-teal so you can follow the argument with sound off.

## What to steal (actionable for Hyperframes builds)
- **Split-frame anchor layout** — bottom ~45% static face video, top ~55% as a swappable media track on its own `data-track-index`; captions live at the seam. Maps directly to `/short-form-video` BOTTOM face-mode with a b-roll track above.
- **Keyword-teal caption system** — phrase-chunk captions, white bold sans, one `<span>` per chunk recolored to the accent (here teal). Easy as a caption-styling rule in the captions block; emphasis via color only, no scale animation.
- **Highlighter-sweep over docs** — screenshot of a docs/help page, animate a translucent teal rect's `scaleX` left→right over each bullet (GSAP `transformOrigin: left`). Great "receipts" beat for tutorial claims.
- **Coral-letterbox screen-recs** — fullscreen app capture centered on a flat brand-color background instead of edge-to-edge; instantly branded, hides aspect mismatch.
- **Negation triplet beat** — "no API key, no setup, no X" delivered over three fast cinematic b-roll cuts; rule-of-threes pacing for objection handling.
- **Hook = you-statement + gap question** — "You use [tool]. But have you ever opened [feature]?" with the brand card on screen at 0s; CTA verbally loops back to the same question ("this is your moment to start").

## What's creator-specific (don't copy literally)
- Turkish-language captions/VO and her exact phrasing
- The cream French-interior set, white blouse, her likeness
- The coral+teal pairing is borrowed Anthropic branding + her accent color — for Kerem's builds use `#0a0a0f` + electric blue `#3b82f6` per brand-tokens unless the video is *about* Anthropic
- "Claude ARTIFACTS" branded mockup dashboards (some shown UI is stylized mockup, not real product — don't present mockups as real UI without the same care)

## Transcript
See `transcript.json` in this folder (English auto-translation of the Turkish VO; timestamps accurate).
