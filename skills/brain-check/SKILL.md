---
name: brain-check
description: "System health review. Identifies orphaned notes, popular ghost links, missing frontmatter, taxonomy suggestions, and connection opportunities."
user-invocable: true
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, Edit, Write, Bash, AskUserQuestion
---

# /brain-check

System health review and improvement suggestions.

## Steps

1. **Read `brain-config.md`** (taxonomy, tags) and **`brain-config-rules.md`** (MOC thresholds, ghost link rules).

2. **Ghost link analysis:**
   - Grep all .md files in brain/ for `[[...]]` wiki-links
   - Build a map of all referenced topics
   - Identify ghost links (referenced but no backing .md file exists)
   - Count references per ghost link
   - Flag ghost links with 3+ references → suggest creating a MOC
   - Flag ghost links with 5+ references → strongly recommend MOC or dedicated note

3. **Orphaned note check:**
   - For each note, check if any OTHER note links to it (via [[wiki-link]] or `related:` field)
   - Notes with zero incoming references are orphaned
   - Suggest connections based on shared tags or content similarity

4. **Frontmatter audit:**
   - Scan all notes for YAML frontmatter completeness
   - Flag missing fields: title, type, tags, source, created, status, category, summary
   - Flag notes with empty tags array
   - Flag notes still at `seed` status older than 14 days → suggest enriching

5. **Taxonomy health:**
   - Count notes per subcategory
   - Flag subcategories with 0 notes (empty) or 10+ notes (might need splitting)
   - Check if any notes exist outside the expected category tree
   - If a subcategory has grown significantly, suggest splitting or reorganizing
   - Check for tags used in notes but NOT in brain-config.md vocabulary → suggest adding them

6. **Connection opportunities:**
   - Find notes with shared tags that aren't linked to each other
   - Find notes that reference the same ghost links but don't know about each other
   - Suggest adding `related:` links or inline [[wiki-links]]

7. **MOC maintenance:**
   - Check existing MOCs in mocs/ — are they up to date?
   - For each MOC, verify all notes that reference its topic are listed
   - Identify notes that should be in an MOC but aren't linked
   - Update `mocs/_Index.md` if new MOCs were created

8. **Present the health report:**

   ```
   🔧 Brain Health Check — {date}

   ## Ghost Links (unresolved [[references]])
   ⚡ 3+ refs (suggest MOC):
   - [[Topic A]] — referenced by {X} notes
   - [[Topic B]] — referenced by {X} notes

   👻 Under threshold:
   - [[topic]] — {X} refs

   ## Orphaned Notes (no incoming links)
   - {title} ({category}) — suggest connecting to: {related notes}

   ## Frontmatter Issues
   - {filename}: missing {fields}
   - {filename}: seed status for {X} days

   ## Taxonomy Suggestions
   - {subcategory}: {X} notes — consider splitting into...
   - New tags to add to vocabulary: #tag1, #tag2

   ## Connection Opportunities
   - {note A} ↔ {note B}: shared #tag but not linked
   ```

9. **Index health check:**
   - Verify `brain/index.md` exists and is up to date
   - Compare notes on disk vs entries in index — flag any missing or stale entries
   - If index is missing entries, offer to rebuild it

10. **Append to log.md (do NOT read the file — append only):**
    - Use Bash to append directly without reading:
      ```bash
      echo '## [YYYY-MM-DD] lint | brain-check
      Found: {X} ghost links at threshold, {X} orphaned notes, {X} frontmatter gaps, {X} index mismatches.
      ' >> brain/meta/log.md
      ```

11. **Offer to fix:**
    - "Want me to create MOCs for the 3+ ref ghost links?"
    - "Want me to add missing frontmatter fields?"
    - "Want me to connect orphaned notes?"
    - "Want me to rebuild/update the index?"
    - Execute fixes for any the user approves

## Important

- This is a READ-HEAVY operation. In depleted context, suggest running in a fresh session.
- When offering fixes, batch them and confirm before executing.
- For taxonomy changes (new subcategories, restructuring), always ask before modifying brain-config.md.
