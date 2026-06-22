---
name: weekly-review
description: "Generate weekly review from all daily notes of the current week. Use this at the end of each week (Friday or Sunday) to synthesize learnings before the next begins."
user-invocable: true
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, Write, Edit, Bash, AskUserQuestion
---

# /weekly-review

Generates a weekly review by synthesizing all daily notes from the current week (Monday through today).

## Steps

1. **Determine the current week** — calculate the ISO week number and the dates for Monday through today.

2. **Read all daily notes** for this week (`periodic/daily/YYYY-MM-DD.md` for each day Monday through today):
   - Track which days have notes and which don't
   - Collect all tasks (completed and incomplete)
   - Collect all log entries
   - Collect all End of Day summaries

3. **Read the current monthly note** (`periodic/monthly/YYYY-MM.md`) if it exists:
   - Pull this month's focus areas to check alignment

4. **Generate the weekly review** and write it to `periodic/weekly/YYYY-WNN.md`:
   ```
   # YYYY-WNN

   ## Focus Areas
   _From [[YYYY-MM]] monthly focus._

   1. [From monthly note, or "No monthly focus set"]
   2.
   3.

   ## Review

   ### Wins
   - [Synthesized from daily End of Day wins and completed tasks]

   ### Concerns
   - [Synthesized from daily End of Day concerns and patterns]

   ### Task Stats
   - Completed: [total across all days]
   - Carried forward: [incomplete tasks remaining]
   - New: [tasks created this week]

   ## Next Week Plan

   ### Priority 1: [Derived from concerns and carried-forward tasks]
   ### Priority 2:
   ### Priority 3:

   ## Daily Notes
   - [[YYYY-MM-DD]] (Monday)
   - [[YYYY-MM-DD]] (Tuesday)
   - ...
   ```

5. **Update the monthly note** if it exists — add a link to this weekly review under the `## Weekly Reviews` section.

6. **Output a summary:**
   ```
   📋 Weekly review for YYYY-WNN

   Days with notes: X/Y
   Tasks completed: N
   Tasks carried forward: M

   Top wins:
   - [list]

   Key concerns:
   - [list]

   Saved to: periodic/weekly/YYYY-WNN.md
   ```
