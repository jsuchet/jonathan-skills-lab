# Customize

These skills are anonymized with placeholders so you can make them yours. Replace
each placeholder across all files in a skill folder before using it.

| Placeholder | Replace with | Example |
|-------------|--------------|---------|
| `[YOUR NAME]` | your name | Jane Doe |
| `[YOUR EMAIL]` | your email | jane@example.com |
| `[YOUR HANDLE]` | your username / handle | janedoe |
| `[YOUR NEWSLETTER URL]` | your newsletter or site | https://jane.example.com |
| `[YOUR NICHE]` | your topic / authority niche | data engineering |
| `[YOUR COMPANY]` | your company / business | Acme BV |
| `[YOUR AGENCY]` | your agency / employer | Acme Studio |
| `[YOUR SIGNOFF]` | your email sign-off | Best, Jane |
| `<vault-root>` | your notes / vault root | `~/notes` |
| `<daily-notes-dir>` | where your daily notes live | `periodic/daily/` |
| `<clients-dir>` | where your client folders live | `clients/` |
| `<templates-dir>` | your reusable templates folder | `templates/` |
| `<client-slug>` | a client / project identifier | `acme-corp` |
| `~/.claude` | your Claude Code config dir | `~/.claude` |

## Quick replace

From inside a skill folder (macOS / BSD sed):

```sh
grep -rl '\[YOUR NAME\]' . | xargs sed -i '' 's/\[YOUR NAME\]/Jane Doe/g'
```

On Linux / GNU sed, drop the `''`: `sed -i 's/.../.../g'`.

Repeat for each placeholder. To see what is left to fill:

```sh
grep -rnoE '\[YOUR [A-Z ]+\]|<[a-z-]+>' . | sort -u
```
