# Session Journal

Factual trace of every Claude session in this scope. **Session-grain** (one entry per Claude session). Distinct from `meta/log.md` which is **operation-grain** (one entry per skill invocation).

Append-only. **Chronological order: oldest at top, newest at bottom.** Reading top-to-bottom retraces the timeline.

Maintained by `/wrap-session`. Entry format:

```
## YYYY-MM-DD HH:MM — <session title>
**Scope:** what we worked on
**Inputs:** plans, files, decisions consulted
**Outputs:** files produced, commits made, decisions logged
**Plan executed:** path to plan file (if any)
**Outcome:** completed / partial / blocked
**Time:** rough duration
**Next:** what's next, if known
**See also:** [[decision entry slug]] · [[learning entry slug]] · [[blocker entry slug]]
```

**Confidentiality redaction:** when written at a higher scope than a touched confidential client, the entry refers to the client by routing/role only, never by name.

---

<!-- entries below this line, newest at the bottom -->
