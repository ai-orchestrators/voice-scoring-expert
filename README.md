# voice-scoring-expert

A Claude Code / Claude Cowork skill that scores content against a documented brand voice. Runs an 11-dimension analysis and returns a 6-criteria scoring rubric out of 30. The default pass threshold is **24/30** — below that, the content needs revision before shipping.

## Why this exists

Most "voice review" passes are a vibe check ("does this sound like us?"). That misses things and slows teams down. This skill replaces the vibe check with a structured rubric:

- **6 scoring criteria**, 5 points each, 30 points total
- **24/30 minimum** for client-facing content
- **Forbidden elements are binary** — one banned phrase fails the score
- **Channel-aware** — sales email scored differently to nurture, social, or long-form

The output is a number plus a list of concrete fixes, not a paragraph of feedback. That makes it suitable as a hard gate in any content pipeline (manual review, n8n, Make, GitHub Actions, etc.).

## How it pairs with the family

This skill is one leg of a three-skill voice system:

| Skill | What it does |
|---|---|
| [voice-analyser](https://github.com/ai-orchestrators/voice-analyser) | Extract: builds the `tone-of-voice.md` from 3 real writing samples |
| [voice-humaniser](https://github.com/ai-orchestrators/voice-humaniser) | Rewrite: strips AI-writing tells and rewrites in the documented voice |
| **voice-scoring-expert** (this) | Score: validates output against `tone-of-voice.md` before shipping |

Order of operations: **analyse once → humanise drafts → score before publish.**

## Installation

### Claude Code (CLI)

User-level (available everywhere):

```bash
git clone https://github.com/ai-orchestrators/voice-scoring-expert.git ~/.claude/skills/voice-scoring-expert
```

Project-level (specific repo only):

```bash
git clone https://github.com/ai-orchestrators/voice-scoring-expert.git .claude/skills/voice-scoring-expert
```

### Claude Cowork (Desktop)

Same skill format. Drop the folder at `~/.claude/skills/voice-scoring-expert/` and Cowork picks it up.

### Manual install

Copy the folder anywhere Claude Code reads skills from. The skill is a single `SKILL.md` file plus this README.

## Usage

### Trigger phrases

The skill auto-triggers on any of these:

- "check voice"
- "validate tone"
- "score this content"
- "voice score"
- "is this on-brand"
- "/voice-scoring-expert"

Or any request to validate content against a stored brand voice.

### What happens

1. **Locate the voice doc.** The skill reads `tone-of-voice.md` from the project root or a path you specify. If missing, it stops — there is no scoring without a reference.
2. **Run the 11-dimension analysis.** Vocabulary, grammar, punctuation, sentence structure, rhetorical devices, paragraph structure, tone, coherence, brand personality, channel variations, forbidden elements.
3. **Apply the 6-criteria rubric.** Vocabulary match, tone alignment, sentence structure, brand personality, forbidden avoidance, channel fit. Each scored 1, 3, or 5.
4. **Return the score + fixes.** A number out of 30 plus a list of specific edits to lift it above 24 if it's below.

## What's in the box

- `SKILL.md` — the skill itself
- `README.md` — this file
- `LICENSE` — MIT

## Licence

MIT. Fork it, modify it, ship it.
