# ClipPrism skill

An [Agent Skill](https://agentskills.io) for turning podcasts, interviews, and other long recordings into short, transcript-backed clips with [ClipPrism](https://www.clipprism.com).

The skill tells an agent how to plan a clip set before touching the editor: confirm the source and plan limits, search or recommend moments, demand a transcript quote and timestamps for every pick, then edit captions, framing, and audio, and export MP4 clips, waveform audiograms, SRT captions, or an NLE handoff.

## Install

```sh
npx skilld add QWebium/clipprism-skill --skill clipprism
# or from a direct source
npx skilld add gh:QWebium/clipprism-skill/skills/clipprism --skill clipprism
```

## Use it for

- "Make podcast clips from this episode."
- "Find the strongest 45-second moments in this interview."
- "Turn this audio episode into a vertical audiogram."
- "Draft show notes and social posts from the transcript."

## Layout

```
skills/clipprism/SKILL.md
```

Licensed under MIT. ClipPrism is the product; this repository only carries the skill instructions.
