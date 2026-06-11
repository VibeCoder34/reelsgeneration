# @defneincekara.ai — Style Fingerprint

Rolled up across 4 videos. See `videos/*/analysis.md` for per-video detail. Last distilled: 2026-06-11.

## Signature moves (consistent across videos)

- **Hook pattern:** first words land inside 1s, always second-person and gap-shaped — a you-statement + unopened-feature question ("You use Claude. Ever opened artifacts?"), a mystery title-drop ("Its name: Council of High Intellects"), a curation promise ("dozens of changes, only two matter"), or a fear analogy with an oddly specific number ("47 strangers in your house"). The visual layer is already in motion at frame 1 — no logo intro, no warm-up.
- **Anchor-face architecture:** a completely locked-off talking head (no camera motion, no Ken Burns, identical framing) occupies the bottom half or full frame, while ALL cut energy lives in the media layer — top-half b-roll/screen-recs swapping every ~2s, or floating rounded-corner windows popping in above her head. The face is the constant; the media track is the montage.
- **Caption treatment (in all 4):** phrase chunks of 2–4 words, heavy rounded geometric sans (Poppins/Montserrat-bold feel), white base with the load-bearing keyword(s) recolored mint-teal (≈#2EE6C0). Black rounded pill behind text on busy/fullscreen-face shots; bare text with shadow otherwise. Emphasis is via color only — no scale pops, no word-by-word karaoke.
- **Receipts:** every claim gets an artifact — official tweet screenshot with an animated yellow-highlighter sweep, docs page with teal highlighter sweeps, real screen-recordings of the actual UI, or an animated benchmark bar chart. News is never asserted, it's shown.
- **Pacing:** ~2.0–2.6s average scene length across all four; accelerates through list/roster sections (≈1s beats), brakes hard before payoffs ("Tahmin edin…" / "Cevap: kimse bilmiyor"), and holds 3–4s on the closing question or thesis.
- **Set rotation as genre signal:** four videos, four sets (bright cream room = tutorial, dark panelled room = story, modern office = news, slate wall = warning) — while captions, framing, and structure stay identical. Brand recognition lives in the caption system, not the backdrop.
- **CTA engineering:** comment-keyword bait ("type 'Skill' / 'REHBER', I'll send the link/guide") shown as a mock comment-box UI, or a verbal loop back to the hook question. Her two comment-bait reels pulled 75 and 29 comments vs ~3–5 on the others.
- **Energy profile:** calm, sustained authority — no hype spikes; drama is delegated to dark motion-graphic stat blocks (giant numerals, 4× claims, glowing hero bars) rather than vocal delivery.

## What to steal (ranked by Hyperframes copy-ability)

1. **The anchor-face split layout** — bottom ~45% static face track, top ~55% swappable media on its own `data-track-index`, captions at the seam. This IS the `/short-form-video` BOTTOM face-mode; her version proves you can hold it for 40–70s as the default state.
2. **Keyword-teal caption system** — one caption-styling rule (white bold chunks, accent-colored keyword `<span>`, optional black pill) applied to every video regardless of topic. Swap teal for Kerem's electric blue `#3b82f6` and it becomes a brand signature.
3. **Floating-window collage** — screenshots/terminal windows as drop-shadowed rounded cards scaling in above the speaker's head (0.9→1 + fade). Cheaper than re-layout, keeps the face large, perfect for tool demos.
4. **Dark stat-drama block** — cut to black, small badge label, giant count-up numeral, one-line kicker ("4× MORE HONEST THAN 4.7"), animated bar chart with gray competitor bars + glowing hero bar. Directly MOTION_PHILOSOPHY-compatible; use for any benchmark/comparison beat.
5. **Cast-reveal roster** — for "N tools/tips/agents": black screen, one teal name + one circular avatar/logo disc per ~0.8s beat, back.out scale-in, alternating positions. Turns any list into a cinematic sequence.
6. **Highlighter-sweep receipts** — screenshot of tweet/docs + translucent highlight rect animating `scaleX` left→right over the key clause. One reusable component, used in 3 of 4 videos.
7. **Honest-limitations scene** — a dedicated beat for what the tool can't do / platform gaps. Cheap to build, big trust payoff, pre-empts corrections in comments.
8. **Comment-keyword CTA with mock UI** — fake comment box typing the keyword on screen. Simple HTML card; measurably drives comments.
9. **Slide-with-PIP narrator** — clean deck slide with line-by-line bullet reveals + speaker in a circular masked PIP badge. Good for changelog/news formats.
10. **Audience-call-out montage** — "if you're X / Y / Z" with one 1.5s b-roll per persona, placed right before the CTA.

## Don't copy

- Turkish language, her likeness, her sets, her conference footage
- Her taglines ("İşine yarayan kısmını anlatıyorum, gürültüsünü değil") and comment keywords ("Skill", "REHBER") — write equivalents
- The Anthropic coral palette is topic-borrowed (Claude content); default to Kerem's brand tokens (`#0a0a0f` + `#3b82f6`) except when the video is about Anthropic
- Her specific bits (the 11-mind council roster, the "47" motif, the Pichai photo joke) — copy the *mechanism*, invent new content
- Some of her "product UI" shots are stylized mockups, not real captures — if emulating, keep mockups clearly illustrative

## Videos studied

- [claude-ai-powered-artifacts](videos/claude-ai-powered-artifacts/analysis.md) — 59s feature tutorial; split-anchor layout + teal-keyword captions + coral-letterbox screen-recs
- [claude-cowork-yuksek-zekalar-konseyi](videos/claude-cowork-yuksek-zekalar-konseyi/analysis.md) — 41s story-format artifact showcase; 11-mind cast-reveal roster + suspense brake + comment-bait CTA (75 comments)
- [claude-opus-4-8-guncelleme](videos/claude-opus-4-8-guncelleme/analysis.md) — 69s news explainer; floating-window collage, slide-with-PIP, dark stat-drama blocks, animated benchmark chart
- [bilgisayarinda-47-yabanci-uygulama](videos/bilgisayarinda-47-yabanci-uygulama/analysis.md) — 69s security-tool warning; fear-analogy hook, question cascade, honest-limitations beat, comment-keyword CTA
