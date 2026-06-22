---
name: task
description: "Create a formatted checkbox task in today's daily note, parsing an optional due date and priority out of natural language. Use this throughout your day to capture tasks quickly without breaking flow."
argument-hint: "<text>"
user-invocable: true
disable-model-invocation: true
allowed-tools: Read, Write, Edit, Glob
---

# /task <text>

Creates a formatted checkbox task in today's daily note under the `## Tasks` section,
extracting an optional due date and priority from the text.

> Customize before use: set `<daily-notes-dir>` to where your daily notes live
> (e.g. `periodic/daily/`). See `CUSTOMIZE.md`.

## Steps

1. **Parse the input** — everything after `/task` is the task description.

2. **Extract optional metadata** from the text:
   - Due date: patterns like `by Friday`, `due 2026-02-20`, `tomorrow`, `next week`.
     - Convert to `@due(YYYY-MM-DD)` format.
     - Examples: "by Friday" → next Friday; "tomorrow" → tomorrow's date;
       "next week" → next Monday; "due 2026-02-20" → use as-is.
   - Priority: `urgent`, `high`, `medium`, `low`, `p1`, `p2`, `p3`.
     - `urgent` / `p1` / `high` → `#priority/high`
     - `medium` / `p2` → `#priority/medium`
     - `low` / `p3` → `#priority/low`
     - If no priority is specified, omit the tag (do not default to medium).

3. **Determine today's date** and construct the daily note path:
   `<daily-notes-dir>/YYYY-MM-DD.md`.

4. **Check if today's daily note exists:**
   - If NO: create it from your daily-note template, then proceed.
   - If YES: read the current contents.

5. **Append the task** under the `## Tasks` section:
   ```
   - [ ] Task description #priority/high @due(YYYY-MM-DD)
   ```
   Only include tags that were detected.

6. **Confirm** with a brief response:
   ```
   ✅ Task added: [task description]
   ```

7. **Do NOT** add commentary or suggestions. Just create the task and confirm.
