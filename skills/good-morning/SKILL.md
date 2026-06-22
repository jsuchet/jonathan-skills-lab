---
name: good-morning
description: "Morning briefing — reads today's daily note, surfaces tasks from yesterday, shows weekly priorities. Run /good-morning first thing every morning before you start work."
user-invocable: true
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, Write, Edit, Bash, AskUserQuestion
---

# /good-morning

Morning briefing that gets you oriented for the day.

## Steps

1. **Determine today's date** and construct the daily note path: `periodic/daily/YYYY-MM-DD.md`

2. **Check if today's daily note exists:**
   - If YES: Read it and show current tasks/log entries
   - If NO: Create it using the daily note template structure:
     ```
     # YYYY-MM-DD, Day-of-Week

     ## Tasks
     - [ ]

     ## Log


     ## Notes


     ## End of Day

     ```

3. **Read yesterday's daily note** (`periodic/daily/YYYY-MM-DD.md` for yesterday):
   - Surface any incomplete tasks (unchecked `- [ ]` items)
   - List them as "Carried forward from yesterday" with ⏩ marker
   - If yesterday's note doesn't exist, skip this step

4. **Read current weekly note** (`periodic/weekly/YYYY-WNN.md`):
   - Show this week's focus areas and priorities
   - If it doesn't exist, note that no weekly plan is set

5. **Output the briefing** in this format:
   ```
   ☀️ Good morning, [YOUR NAME] — it's [Day], [Date]

   ## Today's Tasks
   [Tasks from today's daily note, or "No tasks yet"]

   ## Carried Forward
   [Incomplete tasks from yesterday with ⏩, or "All clear from yesterday"]

   ## This Week's Focus
   [Focus areas from weekly note, or "No weekly plan set — consider running /weekly-review"]
   ```

6. **Do NOT modify any files.** The only permitted write is creating today's daily note if it doesn't yet exist (Step 2). All other steps are read-only.
