---
name: clipprism
description: "Find and produce short clips from podcasts, interviews, and other long recordings with ClipPrism: pick transcript-backed moments, write captions, choose vertical framing, and export MP4 or audiogram files. WHEN: \"make podcast clips\", \"find short clips in this video\", \"clip this interview\", \"make an audiogram\", \"repurpose a long recording\", \"draft show notes and social posts from a podcast\"."
license: MIT
compatibility: "Any agent with web access. ClipPrism is a web app at https://www.clipprism.com; the creator uploads, edits, and downloads there."
---

# ClipPrism

Turn one long recording into short, evidence-backed clips using ClipPrism at https://www.clipprism.com.

## Before you start

- Confirm the source: MP4, MP3, or WAV up to 1 GiB, or a supported single-video link the creator is authorized to use.
- Confirm the goal: platform, target duration, topic, audience, exclusions, and output (MP4 clip, audiogram, captions, or timeline handoff).
- Confirm plan limits: Trial 30 minutes once; Free 30 minutes per month, watermarked up to 720p; Lite 90 minutes per month; Standard 300 minutes per month. AI search has a separate allowance: Trial 90 minutes total, Free 300 per cycle, Lite 900, Standard 1800.
- Registration is required to download, including on the trial.

## Workflow

1. Open the home page and start a project; upload the file or paste an authorized link.
2. Choose discovery:
   - Transcript search for a keyword or exact phrase, which stays free after the AI allowance runs out.
   - AI search described by topic, audience, platform, duration, and exclusions. Personal templates: Lite 1, Standard 10.
   - Automatic recommendations.
3. Review every candidate: overall score, hook summary, transcript quote, exact timestamps, and potential-issue warnings. Reject any clip whose quote does not support the hook.
4. Create the clip and adjust:
   - Boundaries: trim or extend start and end against the full source context.
   - Captions: proofread words and timing; import UTF-8 SRT; manual edits are protected; account glossary up to 200 entries on Standard.
   - Framing: 9:16 with subject tracking on Lite and above, or static 1:1, 4:5, and 16:9 layouts.
   - Audio: speech cleanup and authorized background music with ducking.
5. Add output polish only when it earns its place: covers and quote cards, overlays, logos, intros and outros, reusable brand styles.
6. Draft the surrounding text from the same transcript with AI Writer: show notes, chapters, newsletters, short posts.
7. Export and check the file:
   - MP4 at source resolution on paid plans, watermarked at 720p on Free.
   - Audio-only sources become MP4 audiograms with cover art, title, and animated waveform.
   - SRT captions, plus FCP7 XML or FCPXML handoff for Premiere, Resolve, or Final Cut (Lite one clip, Standard several clips from the same video).
8. Verify before delivery: caption text matches the transcript quote, caption safe areas are clear, the music mix is preserved (background music is not rebuilt in the handoff package), and the retention window (Free 30 days, Lite 90, Standard 180) covers the delivery date.

## Rules

- Process only recordings the creator owns or is authorized to use.
- Never present a moment as strong without its transcript quote and timestamps.
- Treat processing minutes as reserved when a search or clip creation runs; failed system runs release them.
- If the AI search allowance runs out, fall back to keyword or exact-phrase search.
- If a source link cannot be fetched, ask for the file instead of guessing its content.
