---
name: brain-digest
description: "Generate a summary of brain activity: recent additions, pending inbox items, suggested connections, orphaned notes, and brain statistics."
user-invocable: true
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, Bash
---

# /brain-digest

Activity summary and brain health overview.

## Steps

1. **Scan recent additions** (last 7 days):
   - Glob all .md files in brain/ (excluding meta/, mocs/, inbox/, .carl/, .claude/)
   - Filter by `created:` frontmatter date within last 7 days
   - List each with title, category, tags, status

2. **Check inbox status:**
   - Count files in `brain/inbox/` (excluding `.processed/`)
   - List pending items by name and type

3. **Suggest connections** between recent additions:
   - For each note added in the last 7 days, check shared tags and [[wiki-links]] with other recent notes
   - Highlight pairs that share topics but aren't linked to each other via `related:`

4. **Surface orphaned notes:**
   - Find notes with no incoming [[wiki-links]] from other notes and empty `related:` field
   - These are isolated — suggest connecting them or reviewing for relevance

5. **Brain statistics:**
   - Total note count
   - Count by category (professional, personal, admin, creative)
   - Count by status (seed, growing, evergreen)
   - Count MOCs in mocs/
   - Most used tags (top 10)
   - Inbox size

6. **Recent digests:**
   - Check `meta/digests/` for the last 3 processing digests
   - Summarize what was processed

7. **Present the report:**

   ```
   📊 Brain Digest — {date}

   ## Recent Additions (last 7 days)
   - {title} → {category}/{subcategory} [{status}]
   ...

   ## Inbox
   {count} items pending | Last processed: {date}

   ## Suggested Connections
   - {note A} ↔ {note B} (shared: #tag, [[topic]])
   ...

   ## Orphaned Notes
   - {title} — no incoming links
   ...

   ## Stats
   Total: {X} notes | Professional: {X} | Personal: {X} | Admin: {X} | Creative: {X}
   Seeds: {X} | Growing: {X} | Evergreen: {X}
   MOCs: {X} | Inbox: {X}
   Top tags: #tag1 (X), #tag2 (X), ...
   ```
