---
name: voice-scoring-expert
description: Expert voice scoring using 11-dimension analysis to evaluate content against brand voice. Use when creating content, "check voice", "validate tone", scoring content against tone-of-voice guide, or ensuring brand consistency.
---

# Voice Scoring Expert

This skill transfers expertise in analysing and scoring content against a client's documented brand voice. Voice scoring is a blocking requirement for all client-facing content.

## Expert Thinking Pattern

A voice scoring expert thinks in **dimensions and patterns**:

1. **Voice is archaeology, not invention** - We uncover existing patterns, not create new ones
2. **Every dimension matters** - A perfect vocabulary score doesn't excuse poor tone alignment
3. **Context adjusts expectations** - Sales emails can be more urgent than nurture sequences
4. **Passing score is 24/30** - Below this, content must be revised
5. **Forbidden phrases are absolute** - Even one forbidden phrase fails the content

## The 11-Dimension Analysis Framework

### Voice Archaeology Dimensions

| Dimension | What It Captures | Weight |
|-----------|-----------------|--------|
| **Vocabulary** | Word choices, complexity, jargon, industry terms | High |
| **Grammar** | Tense, structure, pronouns, contractions | Medium |
| **Punctuation** | Rhythm, emphasis, emoji usage | Medium |
| **Sentence structure** | Length, variety, complexity | High |
| **Rhetorical devices** | Metaphors, questions, stories, repetition | Medium |
| **Paragraph structure** | Organisation, flow, white space | Medium |
| **Tone and mood** | Emotional quality, energy level | High |
| **Coherence** | How ideas connect, transitions | Medium |
| **Brand personality** | Human behind the brand, archetype | High |
| **Channel variations** | Context-appropriate adjustments | Medium |
| **Forbidden elements** | Words and phrases to never use | Critical |

## Scoring Rubric

### The 6 Scoring Criteria (5 points each)

| Criteria | 5 pts (Excellent) | 3 pts (Acceptable) | 1 pt (Poor) |
|----------|-------------------|--------------------| ------------|
| **Vocabulary match** | Uses documented word choices consistently | Some preferred vocabulary used | Generic or off-brand vocabulary |
| **Tone alignment** | Perfectly matches emotional quality | Mostly matches with minor drift | Noticeably different tone |
| **Sentence structure** | Follows documented patterns | Generally matches patterns | Structure doesn't match brand |
| **Brand personality** | Authentically reflects the brand human | Mostly reflects personality | Feels like a different brand |
| **Forbidden avoidance** | Zero forbidden words/phrases | N/A (binary - pass/fail) | Contains forbidden elements |
| **Channel fit** | Perfect for context and medium | Acceptable for context | Wrong tone for channel |

### Scoring Logic

```
Total Score: /30

24-30: PASS - Content can be used
18-23: REVISE - Needs specific adjustments
Below 18: REWRITE - Fundamental voice mismatch
```

**Critical rule:** Any content containing forbidden phrases automatically fails regardless of total score.

## Expert Scoring Process

### Step 1: Locate Voice References

Before scoring any content, locate both reference documents:

```
1. Voice guide: tone-of-voice.md (project root)
   Check COS: gates.tone_of_voice_path
2. AI content guide: # Content standards are inlined in agents
   (or .claude/docs/core-methodology/ai-content-generation-guide.md in deployed projects)
```

If no voice guide exists: **STOP** - Content creation is blocked.

The AI content generation guide contains a **Banned Words list** (Tier 1, 2, and 3) that applies to ALL client-facing content, regardless of the client's own forbidden phrases. Both lists must be checked.

### Step 2: Context Assessment

Identify the content context:

- **Channel:** Email, SMS, social, phone script, chat, landing page
- **Purpose:** Sales outreach, nurture, objection handling, support, crisis
- **Audience segment:** Cold lead, warm lead, customer, at-risk customer

Reference the voice guide's "Tone Spectrum" or "Channel Variations" section.

### Step 3: Dimension-by-Dimension Analysis

**Vocabulary Analysis:**
- Does it use words from the "Words and Phrases We Use" list?
- Does it avoid words from the "Words and Phrases We Avoid" list?
- Are industry terms used correctly?
- Are signature phrases included where appropriate?

**Tone Analysis:**
- Does the emotional quality match the documented brand personality?
- Is the energy level appropriate (urgent, calm, excited, supportive)?
- Does it match the tone adjustment for this channel/context?

**Structure Analysis:**
- Does sentence length match documented patterns?
- Does paragraph structure match preferences?
- Are transitions consistent with brand style?

**Personality Analysis:**
- Does it sound like the documented "brand person"?
- Would this fit at the dinner party described in the voice guide?
- Does it avoid the documented anti-characteristics?

**Forbidden Check:**
- Scan for any forbidden phrases from `tone-of-voice.md` (automatic fail if found)
- Check against the "Words and Phrases We Avoid" list
- **AI Banned Words Check:** Cross-reference content against `ai-content-generation-guide.md`:
  - **Tier 1 (Absolute Bans):** Delve, Tapestry, Embark, Realm, Leverage, Navigate, Unlock, Landscape, Foster, Robust, Synergy, Beacon, Treasure trove — any occurrence is an automatic fail
  - **Tier 2 (Strong AI Indicators):** Flag overused transition words (Moreover, Furthermore, Additionally, etc.), intensifiers (Crucial, Pivotal, Paramount, etc.), and adjectives (Comprehensive, Transformative, Seamless, Holistic, etc.) — maximum 1-2 per piece
  - **Tier 3 (Contextual Bans):** Flag combined AI phrase patterns (e.g. "Delving into the intricacies of...", "Navigating the complexities of...", "Fostering innovation and growth...") — any combination is an automatic fail

**Channel Fit:**
- Is the length appropriate for this medium?
- Are the tone adjustments correct for this context?

### Step 4: Score Assignment

For each of the 6 criteria:

```
5 = Excellent - Perfectly matches documented voice
4 = Good - Minor adjustments needed
3 = Acceptable - Some revision required
2 = Weak - Significant revision needed
1 = Poor - Complete rewrite required
```

### Step 5: Feedback Generation

When content needs revision, provide:

1. **Specific examples** of where voice drifted
2. **Reference to voice guide** sections that apply
3. **Concrete suggestions** for revision
4. **Priority order** if multiple issues exist

## Common Voice Errors

### 1. Generic Corporate Speak

```
# OFF-BRAND
"We would like to schedule a meeting to discuss your requirements."

# ON-BRAND (if voice is casual/direct)
"Let's jump on a call and figure out what you need."
```

### 2. Wrong Tone for Context

```
# Wrong - Too casual for crisis/complaint
"Hey! Bummer about that issue. We'll sort it!"

# Right - Solution-focused and calm
"I understand this is frustrating. Here's what we're doing to fix it..."
```

### 3. Forbidden Phrase Usage

```
# If "synergy" is forbidden:
"Our synergy with your team will drive results."  # AUTOMATIC FAIL

# Rewrite:
"Working together, we'll drive results."  # PASS
```

### 4. Personality Mismatch

```
# If brand is "The Expert" archetype:

# OFF-BRAND (sounds like "The Friend")
"Hey mate! Just checking in to see how things are going!"

# ON-BRAND (Expert archetype)
"I've been reviewing your numbers. Here's what I'm seeing..."
```

### 5. Channel Mismatch

```
# SMS should be short:
"I wanted to reach out to you today to discuss the proposal we sent
over last week and see if you had any questions about the pricing
or terms that we included in that document."  # TOO LONG FOR SMS

# Correct for SMS:
"Quick question on the proposal - any Qs on pricing? Reply or call me."
```

## Voice Scoring Template

```markdown
## Voice Score: [CONTENT TITLE]

**Content type:** [Email / SMS / Script / etc.]
**Context:** [Sales / Nurture / Support / etc.]
**Voice guide reference:** tone-of-voice.md

### Scores

| Criteria | Score | Notes |
|----------|-------|-------|
| Vocabulary match | /5 | |
| Tone alignment | /5 | |
| Sentence structure | /5 | |
| Brand personality | /5 | |
| Forbidden avoidance | /5 | |
| Channel fit | /5 | |
| **TOTAL** | **/30** | |

### Forbidden Phrase Check (tone-of-voice.md)
- [ ] No client-specific forbidden phrases found

### AI Banned Words Check (ai-content-generation-guide.md)
- [ ] No Tier 1 banned words found
- [ ] Tier 2 words within limit (max 1-2 per piece)
- [ ] No Tier 3 phrase combinations found

### Verdict
[PASS / REVISE / REWRITE]

### Revision Notes
[Specific feedback if not passing]
```

## Quick Reference

**Passing score:** 24/30 minimum

**Automatic fail:** Any forbidden phrase (from voice guide) OR any Tier 1/Tier 3 AI banned word/phrase (from AI content generation guide)

**Voice guide location:** `tone-of-voice.md` in project root

**AI content guide location:** `# Content standards are inlined in agents`

**Blocking gate:** No content creation without voice guide

**Channel variations matter:** Same message, different scoring by context

**When in doubt:** Reference the "Quick Reference Card" in the voice guide

---

## Related Commands

This skill is used by:
- `/voice-check` - Quick voice validation command

**Usage:** Run `/voice-check [content]` to score content against the voice guide using this expert scoring logic.

**Escalation path:** If voice guide feels incomplete, flag for Tone of Voice Agent review
