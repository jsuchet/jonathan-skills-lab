# Stage 3: Detailed Outline

## Purpose

Translate the validated storyline into a slide-by-slide outline. Each slide gets a message title, a layout type recommendation, and a content specification -- but not yet the full copy or visuals. This is the blueprint.

## Inputs Required

- A validated Stage 2 Storyline (or equivalent: Governing Thought, Key Lines, supporting points)
- The Stage 1 Brief (for constraints: slide count, format, tone)
- If the user skips earlier stages, extract what is available and flag gaps

## Process

### Step 1: Map Storyline Nodes to Slides

Each supporting point from the storyline typically becomes one slide. Add structural slides:

| Slide Type | When to include |
|-----------|-----------------|
| **Title slide** | Always (slide 1) |
| **Agenda / TOC** | Decks with 15+ content slides |
| **Executive Summary** | Recommendation, pitch, and review decks. 1-2 slides max. |
| **SCR slides** | Map the Situation, Complication, and Resolution to 2-4 slides |
| **Section dividers** | Between each Key Line section. State the Key Line as the title. |
| **Content slides** | One per supporting point (the bulk of the deck) |
| **Synthesis slide** | Summarize implications or key takeaways before next steps |
| **Next Steps / CTA slide** | Always (final content slide) |
| **Appendix divider** | If appendix slides exist |
| **Appendix slides** | Backup data, methodology, detailed tables |

### Step 2: Write Message Titles for Every Slide

For every content slide, write the title as a complete sentence (the slide's key message). For structural slides (title, dividers, agenda), use appropriate formatting.

Run the horizontal logic check: read all message titles in sequence. They must tell the story coherently.

### Step 3: Assign Layout Types

For each content slide, recommend a layout type from the Slide Type Library (`references/slide-type-library.md`). Consider:

- What type of content is on this slide? (argument, data, comparison, process, example)
- What is the best way to make this message visually immediate?
- Does this slide follow a slide with a similar layout? Vary layouts to maintain visual interest.

### Step 4: Specify Content Elements

For each slide, describe:
- **Title**: The message title (complete sentence)
- **Body content**: What goes on the slide (bullet points, data, quote, case study, etc.)
- **Visual element**: Chart type, diagram, image concept, icon set, or table structure
- **Data requirements**: What data points or evidence are needed
- **Source / footnote**: If the slide references external data

### Step 5: Check Slide Count Against Brief

Compare the outline's slide count to the target from the brief. If over:
- Identify slides that can be merged
- Move "nice to have" content to the appendix
- Challenge whether all supporting points are necessary

If under:
- Check if Key Lines need deeper supporting evidence
- Consider adding case studies, examples, or data deep-dives

## Outline Output Format

```markdown
# Slide-by-Slide Outline: [Deck Title]
**Target: [X] slides | Duration: [Y] minutes | Format: [live/read-ahead]**

---

### Slide 1: Title Slide
- **Type**: Title
- **Content**: [Deck title], [subtitle if applicable], [date], [author/team]

### Slide 2: Agenda
- **Type**: Agenda/TOC
- **Content**: List of Key Line sections with page numbers

### Slide 3: [Message title -- complete sentence about the Situation]
- **Type**: Context / Setup
- **Layout**: [recommended layout from library]
- **Content**: [specific content elements]
- **Visual**: [chart/diagram/image recommendation]

### Slide 4: [Message title -- Complication]
- **Type**: Problem / Tension
- **Layout**: [recommended layout]
- **Content**: [specific content]
- **Visual**: [visual recommendation]

### Slide 5: [Message title -- Resolution / Governing Thought]
- **Type**: Answer Slide
- **Layout**: [recommended layout -- often a bold statement with 3 supporting pillars]
- **Content**: [Governing Thought + preview of Key Lines]

### -- Section: Key Line 1 --

### Slide 6: Section Divider
- **Type**: Divider
- **Content**: [Key Line 1 as message title]

### Slide 7: [Message title for supporting point 1.1]
- **Type**: Content
- **Layout**: [from library]
- **Content**: [specifics]
- **Visual**: [specifics]
- **Data needed**: [specifics]

[...continue for all slides...]

### Slide N: Next Steps
- **Type**: CTA / Next Steps
- **Layout**: [table or action list]
- **Content**: [specific actions, owners, deadlines]

---

### Outline Validation
- Total slides: [count] (target: [from brief])
- Horizontal logic: [pass/flag issues]
- Layout variety: [assessment -- are there 3+ consecutive identical layouts?]
- Content density: [appropriate for live/read-ahead format?]
```

Present the outline to the user for validation. Key questions to ask:
- "Does the slide sequence feel logical when you read the titles?"
- "Are there any slides that feel redundant or missing?"
- "Do the layout recommendations match your expectations?"
- "Should any slides move to the appendix?"

Do not proceed to Stage 4 until the outline is confirmed.

## Guidance Mode Behavior

- **Expert mode**: The user may provide their own slide list. Validate titles (are they messages, not labels?), check MECE at each section, recommend layout types, and flag structural issues.
- **Guided mode**: Build the outline from the storyline together. Present it section by section for feedback.
- **Full build mode**: Generate the complete outline, present it, and ask for feedback.
