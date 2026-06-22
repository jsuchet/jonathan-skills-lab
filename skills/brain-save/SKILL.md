---
name: brain-save
description: "Save an insight or knowledge from the current conversation into the brain. Lighter version of /brain-add designed for in-context capture."
argument-hint: "[optional description of what to save]"
user-invocable: true
disable-model-invocation: false
allowed-tools: Read, Grep, Glob, Write, Edit, Bash
---

# /brain-save [description]

Capture knowledge from the current conversation and file it in the brain.

## When this is invoked

- **By user**: `/brain-save` or `/brain-save "description of what to save"`
- **By Claude**: When the CARL brain-capture rule fires and user approves a suggested save

## Steps

1. **Read `brain-config.md`** for taxonomy and filing rules.

2. **Identify what to save:**
   - If argument provided: use it as the core content/description
   - If no argument: review the recent conversation context and identify the most brain-worthy insight, learning, or reference discussed
   - If invoked after a brain-capture suggestion, save the specific item suggested

3. **Determine note type and category:**
   - Insight/opinion → `note`
   - Factual information → `reference`
   - How-to discovered in conversation → `guide` or `process`
   - Idea sparked → `idea`
   - Cross-referenced answer synthesizing multiple brain notes → `synthesis` (use `source: "brain-query"`, list consulted notes in `related:`)
   - Match against filing signals for category/subcategory

4. **Create a concise, well-structured note:**
   - YAML frontmatter with `source: "conversation"` and today's date
   - Body: distill the insight into clear, standalone prose (not conversation transcript)
   - The note should make sense to someone reading it weeks later without conversation context
   - Add 3-5 inline [[wiki-links]] for key concepts
   - Keep it focused — one insight per note. If multiple things to save, create multiple notes.

5. **File the note:**
   - Path: `brain/{category}/{subcategory}/{kebab-case-title}.md`
   - Check for duplicates first — if similar note exists, suggest updating it instead

6. **Quick connection check:**
   - Grep for shared tags/topics in existing notes
   - Add to `related:` if strong matches found

7. **Update index.md:**
   - Read `brain/index.md`
   - Add new entry in the appropriate category section: `- [[note-name]](category/subcategory/note-name.md) — One-line summary. Tags: tag1, tag2`
   - Update the note count in the header and the section header count
   - Update "Last updated: YYYY-MM-DD"

8. **Append to log.md (do NOT read the file — append only):**
   - Use Bash to append directly without reading:
     ```bash
     echo '## [YYYY-MM-DD] ingest | {note-title}
     Filed to: {category}/{subcategory}. Source: conversation. {X} wiki-links created.
     ' >> brain/meta/log.md
     ```

9. **Confirm:**
   ```
   🧠 Saved to brain/{category}/{subcategory}/{filename}.md
   Tags: #tag1 #tag2
   ```

## Important

- This skill can be invoked by Claude (disable-model-invocation: false) when the brain-capture CARL rule suggests a save and the user confirms.
- Keep notes atomic — one concept per note. Suggest multiple /brain-save calls if there are several things to capture.
- Write the note as standalone knowledge, not as "during our conversation we discussed..." — strip conversation context.
- Be brief. A brain-save note should be 3-15 lines of body content typically.
