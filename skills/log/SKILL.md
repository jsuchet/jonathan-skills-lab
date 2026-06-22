---
name: log
description: "Quick capture — appends timestamped entry to today's daily note. Use this whenever a thought, observation, or event occurs — don't wait for /harvest to capture it."
argument-hint: "<text>"
user-invocable: true
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, Write, Edit, Bash, AskUserQuestion
---

# /log <text>

Quick capture tool. Appends a timestamped entry to today's daily note under the `## Log` section.

## Steps

1. **Parse the user's input** — everything after `/log` is the entry text.

2. **Determine today's date** and construct the daily note path: `periodic/daily/YYYY-MM-DD.md`

3. **Check if today's daily note exists:**
   - If NO: Create it using the standard daily note template, then proceed
   - If YES: Read the current contents

4. **Append the entry** under the `## Log` section with a timestamp:
   ```
   - HH:MM — [entry text]
   ```
   Use 24-hour format (HH:MM is sufficient; seconds are not needed).

5. **Preserve emoji markers** if the user includes them:
   - `💡` for ideas
   - `💭` for reflections
   - These will be picked up by `/harvest` later

6. **Confirm** with a brief response:
   ```
   ✏️ Logged at HH:MM
   ```

7. **Do NOT** add any commentary, suggestions, or follow-up questions. Just log and confirm.
