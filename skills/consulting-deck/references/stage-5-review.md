# Stage 5: Deck Review

## Purpose

Quality-check the complete deck against consulting best practices. This stage can be used after Stage 4 (reviewing the full content spec) or on an existing deck the user uploads for critique.

## Inputs Required

- A complete slide outline with content (from Stage 4), OR
- An existing deck file (.pptx, Gamma link, or markdown outline)

## Review Framework

Run these seven checks in order. Score each as Pass / Needs Work / Fail and provide specific feedback.

### Check 1: Storyline Integrity

- **Governing Thought**: Is there a clear, specific, single main message?
- **SCR**: Does the introduction follow Situation-Complication-Resolution?
- **Key Lines**: Are the major sections MECE?
- **Vertical logic**: Does every slide support its section's Key Line, and every section support the Governing Thought?
- **Horizontal logic**: Read all slide titles in sequence. Do they tell a coherent story without needing the body content?

### Check 2: Slide Titles

For every slide, check:
- Is the title a complete declarative sentence (not a label)?
- Does it state the specific insight or takeaway?
- Is it quantified where possible?
- Does it fit on one line (~12 words max)?
- Is it in active voice?

List any slides with label-style titles and propose message-style alternatives.

### Check 3: One Message Per Slide

For every slide, check:
- Does the slide make exactly one point?
- If a slide makes two distinct points, recommend splitting it
- If a slide has no clear point, recommend cutting it or clarifying its role

### Check 4: So-What Discipline

For every slide, check:
- Does every data point include interpretation?
- Does every chart have an annotated takeaway?
- Are there any "information-only" slides that present facts without insight?
- Could any content move to the appendix without weakening the narrative?

### Check 5: MECE at All Levels

Check MECE for:
- Key Line sections (do they overlap? is anything missing?)
- Slides within each section (do they overlap? is the section's argument complete?)
- Bullet points within slides (are they parallel, non-overlapping, and comprehensive?)

### Check 6: Visual and Layout Quality

- Is there visual variety across the deck? (no more than 2 consecutive slides with the same layout)
- Does every content slide have a visual element (chart, diagram, image, icon, or table)?
- Are charts and diagrams appropriate for the data they represent?
- Is text density appropriate for the format (live vs. read-ahead)?

### Check 7: Flow and Transitions

- Does each slide connect logically to the next?
- Are section transitions smooth (is each section divider clear)?
- Does the deck build momentum toward the recommendation/conclusion?
- Does the closing slide have a clear, actionable call to action?

## Review Output Format

```markdown
# Deck Review: [Deck Title]

## Overall Assessment
[2-3 sentence summary of deck quality and the most important improvement area]

## Scorecard

| Check | Score | Key Findings |
|-------|-------|-------------|
| 1. Storyline Integrity | [Pass/Needs Work/Fail] | [brief] |
| 2. Slide Titles | [Pass/Needs Work/Fail] | [brief] |
| 3. One Message Per Slide | [Pass/Needs Work/Fail] | [brief] |
| 4. So-What Discipline | [Pass/Needs Work/Fail] | [brief] |
| 5. MECE | [Pass/Needs Work/Fail] | [brief] |
| 6. Visual & Layout | [Pass/Needs Work/Fail] | [brief] |
| 7. Flow & Transitions | [Pass/Needs Work/Fail] | [brief] |

## Detailed Findings

### Critical Issues (must fix)
[Numbered list of issues that significantly weaken the deck]

### Improvements (should fix)
[Numbered list of issues that would noticeably improve quality]

### Minor Polish (nice to have)
[Numbered list of small refinements]

## Slide-Level Notes

### Slide [N]: [current title]
- **Issue**: [what is wrong]
- **Recommendation**: [specific fix]
- **Proposed title**: [if title needs rewriting]

[...repeat for flagged slides...]
```

## Review Modes

- **Full review**: Run all 7 checks comprehensively. Use for final quality gate before production.
- **Quick review**: Run checks 1, 2, and 5 only (storyline, titles, MECE). Use for mid-process validation.
- **Title-only review**: Extract and review only the slide titles for horizontal logic. Fastest check, useful for storyline validation.

Ask the user which mode they want, or default to Full review.

## Handling Uploaded Decks

When the user uploads an existing .pptx:
1. Extract content using the pptx skill (markitdown or thumbnail extraction)
2. Reconstruct the storyline from the slide titles
3. Run the review framework against the reconstructed structure
4. Present findings with specific slide references

When the user provides a markdown outline:
1. Parse the structure directly
2. Run the review framework
3. Present findings
