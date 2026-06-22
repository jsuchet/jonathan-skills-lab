# jonathan-skills-lab

Reusable, customizable [Claude Code](https://claude.com/claude-code) skills: a second brain, a daily life OS, a consulting-grade deck builder, and a resumable client-onboarding workflow. Built and run daily by Jonathan Suchet, then anonymized so you can adopt them in minutes.

> Every skill here runs in my own setup. I stripped the personal and client specifics and left clearly marked placeholders. Fill them in, drop the folder into your skills directory, and go.

## What's inside

### Second brain (a small PKM system)
| Skill | What it does |
|-------|--------------|
| `brain-add` | Capture a file, URL, or note into your knowledge base |
| `brain-add-video` | Ingest a video / YouTube URL into the brain |
| `brain-search` | Search your brain by keyword, tag, or natural language |
| `brain-process` | Turn an inbox of captured items into filed notes |
| `brain-digest` | Summarize recent brain activity |
| `brain-check` | Health review of your knowledge base |
| `brain-save` | Lightweight in-conversation insight capture |

### Daily life OS
| Skill | What it does |
|-------|--------------|
| `good-morning` | Morning briefing from your daily / weekly notes |
| `log` | Quick timestamped capture into today's note |
| `task` | Add a formatted checkbox task with due date + priority |
| `harvest` | End-of-day review; extract fleeting notes |
| `weekly-review` | Synthesize the week into a weekly note |

### Flagship
| Skill | What it does |
|-------|--------------|
| `consulting-deck` | Build McKinsey / BCG-grade decks: MECE storylines, Minto pyramid, message-titles, plus a presentation-pedagogy layer |
| `wrap-session` | End-of-session logging ritual: decisions, learnings, blockers, journal, self-eval |
| `client-onboard` | Advance a client through a 10-step, resumable onboarding checklist |

## How to use

1. Clone or download this repo.
2. Copy a skill folder into your Claude Code skills directory (`~/.claude/skills/` for global, or a project's `.claude/skills/`).
3. Open [`CUSTOMIZE.md`](./CUSTOMIZE.md) and replace the placeholders (`[YOUR NAME]`, `<vault-root>`, and friends).
4. Invoke the skill from Claude Code.

## Customize

Every skill uses placeholders instead of personal or client data. [`CUSTOMIZE.md`](./CUSTOMIZE.md) lists each one and how to fill it.

## Who made this

I'm Jonathan Suchet and I write about AI in marketing. If these save you time, the newsletter is where I go deeper: https://jonathansuchet.substack.com

## License

MIT: use them, fork them, make them yours. See [`LICENSE`](./LICENSE).
