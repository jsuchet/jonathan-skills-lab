---
name: harvest
description: "End-of-day review — extract fleeting notes, carry forward incomplete tasks, summarize wins and concerns. Run /harvest every evening before closing your laptop."
user-invocable: true
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, Write, Edit, Bash, AskUserQuestion
---

# /harvest

End-of-day processing routine. Reviews today's daily note, extracts valuable insights, handles incomplete tasks, and writes a summary.

## Steps

1. **Read today's daily note** (`periodic/daily/YYYY-MM-DD.md`):
   - If it doesn't exist, respond: "No daily note found for today. Nothing to harvest."

2. **Extract fleeting notes** — scan the `## Log` and `## Notes` sections for entries marked with:
   - `💡` (ideas)
   - `💭` (reflections)
   - For each found, create a fleeting note at `../brain/inbox/YYYY-MM-DD-slug.md`:
     ```
     # [Title derived from content]

     _Extracted from [[YYYY-MM-DD]]_

     [Content of the fleeting note]
     ```
   - Report how many were extracted

3. **Process incomplete tasks** — scan the `## Tasks` section:
   - Count completed tasks (`- [x]`)
   - Identify incomplete tasks (`- [ ]`)
   - For each incomplete task, add `⏩` marker in today's note to show it was reviewed
   - These will be surfaced by tomorrow's `/good-morning`

4. **Write the End of Day summary** — fill in the `## End of Day` section of today's daily note:
   ```
   ## End of Day

   **Tasks:** X completed, Y carried forward
   **Fleeting notes:** Z sent to brain/inbox/
   **Wins:**
   - [Infer from completed tasks and positive log entries]
   **Concerns:**
   - [Infer from incomplete tasks, challenges mentioned in log]
   ```

5. **Output the harvest report:**
   ```
   🌾 Harvest complete for YYYY-MM-DD

   Tasks: X completed, Y carried forward
   Fleeting notes: Z sent to brain/inbox/

   Wins:
   - [list]

   Concerns:
   - [list]
   ```
