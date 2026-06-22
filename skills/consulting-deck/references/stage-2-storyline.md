# Stage 2: Storyline

## Purpose

Translate the brief into a MECE, Minto-compliant narrative structure. The storyline is the logical backbone of the deck -- every slide that will be created in later stages maps to a node in this structure.

## Inputs Required

- A validated Stage 1 Brief (or equivalent information: audience, objective, governing thought, constraints)
- If the user skipped Stage 1, extract the brief elements from context or ask the minimum questions needed

## Process

### Step 1: Confirm or Sharpen the Governing Thought

The Governing Thought from the brief may still be rough. Refine it:

- Make it specific and quantified where possible
- Ensure it directly answers the audience's core question
- Test: "If the audience reads only this sentence, do they understand our main message?"

### Step 2: Build the SCR Introduction

Write the Situation-Complication-Resolution sequence:

**Situation** (1-3 points):
- What the audience already knows and agrees with
- Establish shared context without being patronizing
- Keep it brief -- this is the runway, not the destination

**Complication** (1-2 points):
- The change, problem, or tension that creates urgency
- This is the "but" or "however" that disrupts the status quo
- The complication should make the audience feel the need for a resolution

**Resolution**:
- Restate the Governing Thought
- This is the "therefore" that answers the complication
- It previews the Key Lines that will follow

### Step 3: Define Key Lines (MECE)

Key Lines are the 3-5 major arguments supporting the Governing Thought. Apply MECE rigorously:

**Building Key Lines:**
1. Start with the Governing Thought and ask: "What are the 3-5 things someone must believe for this to be true?"
2. Draft the Key Lines as complete sentences (not labels)
3. Run the MECE check:
   - Mutually Exclusive: Do any Key Lines overlap in scope? If yes, redraw boundaries or merge.
   - Collectively Exhaustive: Is there a critical argument missing? If yes, add it.
4. Choose the logical ordering (deductive, chronological, structural, comparative, or priority)
5. Validate: "If someone accepts all Key Lines, must they accept the Governing Thought?" If no, something is missing or misaligned.

**Common Key Line Patterns by Deck Type:**

| Deck Type | Typical Key Line Structure |
|-----------|---------------------------|
| Recommendation | Why change is needed / What we recommend / How to implement / What it will take |
| Status Update | What we achieved / What is at risk / What we need |
| Kick-off | Why this project matters / What we will do / How we will work together |
| Pitch | The problem we solve / Our approach / Our track record / The investment |
| Training | Why this matters / How it works / How to apply it |

### Step 4: Add Supporting Arguments Under Each Key Line

For each Key Line, identify 2-4 supporting points. Each supporting point will become one slide (or a small group of slides). Apply MECE at this level too.

Supporting points should be:
- Specific enough to be a single slide's message
- Logically necessary to prove the Key Line
- Ordered in a way that builds the argument progressively

### Step 5: Validate the Full Structure

Run three checks:

1. **Vertical logic**: Does each level logically support the level above?
   - Do the Key Lines prove the Governing Thought?
   - Do the supporting points prove each Key Line?

2. **Horizontal logic**: Read only the Key Lines in sequence. Do they tell a coherent story?
   - Then read the supporting points under each Key Line. Does each group build a coherent argument?

3. **MECE at every level**: Check for overlaps and gaps at the Key Line level and the supporting point level.

## Storyline Output Format

```markdown
# Storyline: [Deck Title]

## Governing Thought
[Complete sentence -- the single main message]

## Introduction (SCR)
- **Situation**: [1-3 bullet points of shared context]
- **Complication**: [1-2 bullet points of tension/urgency]
- **Resolution**: [Restatement of Governing Thought]

## Key Line 1: [Complete sentence]
- 1.1 [Supporting point as complete sentence]
- 1.2 [Supporting point as complete sentence]
- 1.3 [Supporting point as complete sentence]

## Key Line 2: [Complete sentence]
- 2.1 [Supporting point as complete sentence]
- 2.2 [Supporting point as complete sentence]
- 2.3 [Supporting point as complete sentence]

## Key Line 3: [Complete sentence]
- 3.1 [Supporting point as complete sentence]
- 3.2 [Supporting point as complete sentence]

## Synthesis / Next Steps
- [Key implication or call to action]
- [Decisions needed, with owners and deadlines if applicable]

---

### MECE Validation
- Key Lines mutually exclusive: [yes/flag issues]
- Key Lines collectively exhaustive: [yes/flag gaps]
- Logical ordering rationale: [explain chosen order]
- Horizontal logic check: [read titles in sequence -- does it flow?]
```

Present this storyline to the user for validation. Invite challenges: "Does this structure miss anything critical? Are the Key Lines in the right order? Does the introduction land for your audience?"

Do not proceed to Stage 3 until the storyline is confirmed.

## Guidance Mode Behavior

- **Expert mode**: If the user provides a storyline, validate it against MECE and Minto principles. Flag issues explicitly. Propose restructured alternatives if the current version has gaps.
- **Guided mode**: Co-build the storyline. Propose 2-3 options for Key Line structures and let the user choose. Walk through MECE validation together.
- **Full build mode**: Generate the storyline based on the brief, present it, and ask for feedback.
