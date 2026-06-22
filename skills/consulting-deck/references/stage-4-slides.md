# Stage 4: Slide Content Creation

## Purpose

Produce the full content specification for each slide: final copy, visual direction (image prompts for AI generation or specifications for charts/diagrams/tables), and layout details. This is the last stage before production (pptx, Gamma, or handoff to design).

## Inputs Required

- A validated Stage 3 Outline (slide-by-slide with message titles, layout types, and content specs)
- The Stage 1 Brief (tone, audience, format)
- Available data, content, or assets from the user

## Process

### Step 1: Set the Copy Style

Based on the brief, calibrate the writing style:

| Dimension | Live Presentation | Read-Ahead | Hybrid |
|-----------|------------------|------------|--------|
| Text density | Minimal -- keywords and short phrases | Full sentences, self-explanatory | Moderate with speaker notes |
| Bullet length | 5-8 words max | 1-2 sentences | 8-12 words |
| Speaker notes | Detailed talking points | Not needed | Key points only |
| Annotations on charts | Large callout labels | Detailed legends + footnotes | Callouts with brief explanations |

### Step 2: Write Slide Content (Per Slide)

For each slide in the outline, produce:

#### A. Final Title
- Refine the message title from Stage 3 if needed
- Ensure it is a complete, specific, declarative sentence
- Max ~12 words, fits on one line

#### B. Body Copy
Write the actual text that goes on the slide. Follow these rules:

**For bullet-based slides:**
- Max 4-5 bullets per slide
- Each bullet starts with a bold lead-in (2-3 words) followed by the detail
- Bullets must be MECE and parallel in structure (same grammatical form)
- Each bullet should be self-contained -- the audience should understand it without reading the others

**For narrative slides:**
- Max 3-4 short paragraphs
- Use for executive summaries, introductions, or synthesis slides
- Keep paragraphs to 2-3 sentences each

**For data-driven slides:**
- The title states the insight ("Revenue grew 23% driven by EMEA expansion")
- A subtitle or annotation on the chart reinforces the key takeaway
- Source line at the bottom
- Keep surrounding text minimal -- let the data speak

#### C. Visual Direction

For each slide, provide one of these:

**AI Image Prompt** (for conceptual/illustrative visuals):
Write a detailed prompt suitable for Gemini, DALL-E, or Midjourney. Include:
- Subject and composition
- Style (photorealistic, illustration, abstract, isometric, flat design)
- Color palette alignment with deck theme
- Mood and context
- Negative prompts (what to avoid)

Example:
> "Isometric illustration of a marketing team collaborating around a central data hub, with flowing data streams connecting CRM, email, and analytics platforms. Clean, modern style with a blue and teal color palette. White background. No text in image."

**Chart Specification** (for data visualization):
- Chart type (bar, line, waterfall, scatter, pie, combo)
- Axes and labels
- Data series and legend
- Key callout or annotation
- Color coding rationale

**Diagram Specification** (for process flows, frameworks, org charts):
- Type (flowchart, swimlane, matrix, Venn, pyramid, timeline)
- Nodes and connections
- Labels and annotations
- Directional flow
- Recommended tool (Mermaid, draw.io, PowerPoint shapes)

**Table Specification** (for comparison, feature matrices, action plans):
- Column and row headers
- Cell content
- Highlighting or color-coding rules
- Sorting logic

**Icon Set** (for icon-driven layouts):
- Concept per icon
- Suggested icon names (Lucide, Font Awesome, or description)
- Icon-label-description structure

#### D. Speaker Notes (if applicable)
- Talking points the presenter should cover
- Transitions to the next slide
- Anticipated questions and suggested responses
- Timing guidance

#### E. Source and Footnotes
- Data sources with dates
- Methodology notes if relevant
- Caveats or disclaimers

### Step 3: Cross-Slide Consistency Check

After writing all slides, check:

1. **Tone consistency**: Does the register stay consistent throughout? No sudden shifts between formal and casual.
2. **Terminology**: Are the same terms used consistently? (e.g., do not switch between "customers", "users", and "clients" unless deliberately distinguishing)
3. **Depth calibration**: Are all slides at a similar level of detail, or do some feel underdeveloped?
4. **Visual variety**: Does the sequence alternate between text-heavy and visual slides?
5. **Transition logic**: Does each slide connect naturally to the next?

## Slide Content Output Format

For each slide, output:

```markdown
---

### Slide [N]: [Final message title]

**Layout**: [from slide type library]
**Section**: [which Key Line this belongs to]

**Body Copy**:
[The actual text/content that goes on the slide]

**Visual**:
- **Type**: [AI image / chart / diagram / table / icon set / none]
- **Specification**: [detailed spec or AI prompt]

**Speaker Notes**:
[Talking points, transitions, timing]

**Source**: [if applicable]

---
```

## Handling User Content

When the user provides content (data, text, prior slides):
- Integrate it into the slide structure, not as a raw paste but reshaped to fit the message title and layout
- Flag where provided content contradicts the storyline
- Suggest where additional data or evidence would strengthen a slide
- If content exceeds what fits on one slide, recommend splitting or moving detail to the appendix

## Guidance Mode Behavior

- **Expert mode**: The user provides content per slide. Refine copy for clarity, check alignment with message titles, recommend visual treatments, enforce consulting best practices.
- **Guided mode**: Co-create content slide by slide. Propose body copy and visual direction, get feedback, iterate.
- **Full build mode**: Generate all slide content based on the outline, present in batches (5-7 slides at a time for reviewability), and ask for feedback per batch.

## Batch Delivery

For decks with 15+ slides, deliver content in logical batches:
1. Introduction + SCR slides (slides 1-5ish)
2. Key Line 1 section
3. Key Line 2 section
4. Key Line 3 section
5. Synthesis + Next Steps

Get user confirmation per batch before proceeding. This avoids rework cascades from a structural issue caught late.
