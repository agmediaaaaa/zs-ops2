---
name: zillion-reel-style
description: >-
  Produce vertical Instagram/TikTok-style reels for Zillion Systems in the
  neo-brutal tool-showcase look (cream UI cards, yellow number highlights,
  black pill captions, big red-offset CTA). Use when making Zillion short-form
  video, copying a reel style onto founder talking-head content, or building
  HyperFrames examples for B2B advisory clips.
---

# Zillion reel style (neo-brutal tool showcase)

Source style studied from Instagram reel `DgiAhpQyo2I` via the free
`copy-video-style` kit. Full measured card:

`clients/zillion-systems/video-styles/jellykit-tool-showcase/style-card.md`

Example render (Zillion topic, not the reference’s content):

`clients/zillion-systems/video-styles/jellykit-tool-showcase/renders/example.mp4`

Raw founder footage for future edits (not styled yet):

uploads / `Zillion Systems_ B2B Advisory-2.mp4` (landscape talking-head, ~8:48)

## When to use

- User asks for a Zillion Reel / Short / IG clip in “that style” / Jellykit-like / neo-brutal
- Building HyperFrames motion graphics for B2B advisory social
- Turning founder lessons (standardize 14-day system, LTV, client experience) into short hooks

## Locked look (do not freestyle)

| Token | Value |
|-------|-------|
| Canvas (UI) | `#F2EFE9` cream |
| Ink | `#111111` |
| Accent | `#F0D678` yellow highlight on numbers/keywords |
| Blues | `#4D9DE6`, `#1E5780` |
| CTA red | `#E02424` hard offset shadow |
| Caption pill | `#1A1A1A` bg, white bold Inter |
| UI type | Montserrat bold / black, often ALL CAPS |
| Cards | 2–3px black border, ~12–16px radius, **hard** black drop-shadow (no blur) |
| Frame | **1080×1920** vertical |

## Signature moves (rebuild these)

1. **Black pill word-captions** — lower-center, 1–3 words, snap in ~0.1 s
2. **Yellow-highlight neo-brutal cards** — cream canvas, thick black border, yellow box on key numbers
3. **Big dual-line CTA** — “Comment” + keyword with red offset (`GROWTH`, `SYSTEM`, etc.)

## Rhythm targets

- ~20 hard changes / minute; average graphic hold ~2.5–3.5 s
- Hard cuts only between beats; no soft fades
- One primary graphic at a time; never stack three text layers

## Workflow

1. Read `style-card.md` in the jellykit-tool-showcase project.
2. If cloning a **new** reference style, use `.cursor/skills/copy-video-style/SKILL.md` (HyperFrames kit).
3. For a new Zillion example: init under `clients/zillion-systems/video-styles/<name>/`, rewrite `example/index.html` with **new** words/numbers (never the Instagram reel’s script, logos, or faces).
4. `node style.mjs snap` → visually compare to style card → `node style.mjs render`.
5. Stand-in panel only for people; do not paste the founder’s raw webcam into the HyperFrames example unless the user explicitly asks for a different pipeline.

## Content angles that fit this style

- Metric hooks (`1M+` cold emails, `50%` MoM)
- Systemization (`14-day` warmup + outreach)
- Higher LTV / reporting / client experience
- Keyword CTA for comments (`GROWTH`, `PLAYBOOK`, etc.)

## Do not

- Soft cinematic grades, multi-line karaoke captions, or CapCut sticker spam
- Soft box-shadows / glassmorphism instead of hard neo-brutal borders
- Copy Jellykit / reference logos, tweet UI, or script verbatim
- Claim this free kit will auto-edit the full 8-minute founder take into Premiere — that needs a separate edit pipeline
