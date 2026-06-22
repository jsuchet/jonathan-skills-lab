---
name: brain-add
description: "Quick capture into the second brain. Accepts text, a file path, or a URL. Processes content, adds frontmatter and wiki-links, and files it in the appropriate category."
argument-hint: "<text | /path/to/file | https://url>"
user-invocable: true
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, Write, Edit, Bash, AskUserQuestion, WebFetch
---

# /brain-add <text | file | URL>

Quick capture tool. Processes input and files it as a structured note in the brain.

## Steps

1. **Read `brain-config.md`** (taxonomy, tags, filing signals) and **`brain-config-rules.md`** (processing rules, MOC rules).

2. **Detect input type** from the argument:
   - Starts with `http://` or `https://` → **URL**
   - Starts with `/` or `~` or contains a file extension → **File path**
   - Everything else → **Raw text**

3. **Process by type:**

   ### URL
   - Fetch the page content using WebFetch
   - Extract: title, author, publication date, main content
   - Summarize key points (3-5 bullets)
   - Extract notable quotes
   - Identify action items or takeaways
   - Determine category by matching content against filing signals in brain-config.md

   ### File path
   - Read the file (supports .md, .txt, .pdf, images)
   - For PDFs: extract and summarize each major section
   - For images: describe content, extract visible text
   - For text files: analyze structure and key content
   - Determine category from content + filing signals
   - Move original file to `inbox/.processed/YYYY-MM-DD-original-filename`

   ### Raw text
   - Analyze the text content
   - Determine if it's a thought, fact, how-to, reference, or idea
   - Structure it into appropriate note type
   - Determine category from content + filing signals

4. **Determine note type** based on content:
   - Web content → `article`
   - Own thoughts/opinions → `note`
   - Facts/specs/data → `reference`
   - Creative concepts → `idea`
   - Step-by-step instructions → `process` or `guide`

5. **Select tags** from the controlled vocabulary in brain-config.md. Use 2-5 tags per note. If the content introduces a genuinely new topic not covered by existing tags, add the new tag to brain-config.md and note the addition.

6. **Create the note file:**
   - Path: `brain/{category}/{subcategory}/{kebab-case-title}.md`
   - Full YAML frontmatter (title, type, tags, source, created, updated, status: seed, category, related, summary)
   - Structured body with content organized by type template
   - Insert 3-8 inline `[[wiki-links]]` for key concepts mentioned in the text
   - Use display text where natural: `[[freelancing|freelancer]]`

7. **Check for connections:**
   - Grep across brain/ for notes that share tags or reference the same [[topics]]
   - If strong matches found, add them to the `related:` frontmatter field
   - Add a `[[New Note Title]]` link in any strongly related existing notes (append to their related field too)

8. **Update index.md:**
   - Read `brain/index.md`
   - Add new entry in the appropriate category section: `- [[note-name]](category/subcategory/note-name.md) — One-line summary. Tags: tag1, tag2`
   - Update the note count in the header and the section header count
   - Update "Last updated: YYYY-MM-DD"

9. **Append to log.md (do NOT read the file — append only):**
   - Use Bash to append directly without reading:
     ```bash
     echo '## [YYYY-MM-DD] ingest | {note-title}
     Filed to: {category}/{subcategory}. Source: {source type}. {X} wiki-links created.
     ' >> brain/meta/log.md
     ```

10. **Update hot cache:**
    - Rewrite `brain/meta/hot.md` with updated recent activity, brain shape, and current themes
    - Keep under ~500 words

11. **Confirm** with:
    ```
    📥 Added to brain/{category}/{subcategory}/{filename}.md
    Tags: #tag1 #tag2 #tag3
    Links: [[topic1]], [[topic2]]
    Connected to: {count} existing notes
    ```

## Important

- Always read brain-config.md first — it's the source of truth for filing decisions.
- If category is ambiguous, ask the user rather than guessing wrong.
- For URLs, if WebFetch fails or returns minimal content, note this and create a seed note with the URL for manual review.
- Do not create duplicate notes. Search for existing notes on the same topic first (by title, source URL, or key terms). If found, suggest updating the existing note instead.
