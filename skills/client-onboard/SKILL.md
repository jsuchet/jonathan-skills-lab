---
name: client-onboard
description: "Advance a client's onboarding through a fixed checklist in one resumable session. Reads a per-client onboarding.md (a 10-item checklist), walks it linearly, drafts each artifact (NDA, contract, letter of intent, welcome email, invoice setup, kickoff) into a per-client onboarding folder, fills the client's frontmatter fields, creates a follow-up task per sent item, and flips the client from prospect to active when the contract is signed. Idempotent and resumable: re-run any time; it skips checked items. Use when you say 'onboard <client>', 'advance onboarding', 'send the NDA', 'draft the LOI', 'set up invoicing for <client>', or 'activate <client>'."
argument-hint: "<client-slug>"
user-invocable: true
disable-model-invocation: true
allowed-tools: Read, Grep, Glob, Write, Edit, AskUserQuestion
---

# /client-onboard

Advance a client's onboarding state through a fixed 10-item checklist. This skill
*advances* state; it assumes the per-client folder and checklist already exist (see
"Handoff contract" at the bottom). It is idempotent and resumable: run it as many
times as you like; it skips items already checked and continues from the first open one.

> Customize before use: replace `<clients-dir>` (where your client folders live, e.g.
> `clients/`), `<templates-dir>` (your reusable artifact templates), `[YOUR COMPANY]`,
> and `[YOUR SIGNOFF]`. See `CUSTOMIZE.md`.

## Voice rules (apply to every drafted artifact and user-facing message)

- Active voice. The reader is the subject of the action.
- No fabricated content. Placeholder sections use italics or `{{TK-…}}` markers.
- Never invent legal text. Legal artifacts (NDA, contract) only receive placeholder
  substitution; clauses come from a reviewed template, never from the model.
- Sign emails off with `[YOUR SIGNOFF]`.

## Argument

`/client-onboard <slug>` where `<slug>` is an existing `<clients-dir>/<slug>/` folder.
If the slug is omitted, scan `<clients-dir>/*/` for clients whose status is `prospect`
with onboarding still open, and present a multi-select via AskUserQuestion.

## Steps

### 1. Parse argument
If `<slug>` is provided, validate the folder exists. If not, surface candidate slugs
via AskUserQuestion and let the user pick one.

### 2. Pre-flight
The one blocking failure is "no proposal found" for the client: halt with a clear,
user-fixable message and stop. Lesser issues (a missing template stub, a missing
onboarding folder) are auto-repaired with a one-line note in the final report.

### 3. Read context (one batch)
1. `<clients-dir>/<slug>/README.md` — frontmatter is the source of truth for `name`,
   `slug`, `status`, `primary_contact`, `start_date`, plus the nullable fields this
   skill fills: `contract_path`, `nda_path`, `invoice_prefix`, `tools_access`.
2. `<clients-dir>/<slug>/onboarding.md` — current checklist state (`[ ]`, `[x]`, `[~]`).
3. `<templates-dir>/{nda,loi,welcome-email,contract}.md` — carriers, not sources of
   legal text.
4. Latest proposal in `<clients-dir>/<slug>/proposals/*.md` (pick by filename date
   descending; canonical naming `YYYY-MM-DD-<version>.md`).

### 4. Pricing load + confirm
Read the latest proposal. Extract pricing from a frontmatter `pricing:` block (preferred)
or a `## Pricing` section. Capture `price` and `payment_terms`. Confirm via
AskUserQuestion: "Use pricing from `<proposal-file>`?" with options
[confirmed, override price, override terms, skip (use `{{TK-confirm-pricing}}`)].
If nothing parses, default to "skip" and warn in the report.

### 5. Status report (print one block, no preamble)
```
Onboarding state for <client-name> (<slug>):
- Status: <current status>
- Complete: X of 10
- Walking: <unchecked item titles>
- Pricing: <resolved price + terms, or "manual fill">
```

### 6. Linear walk
Fixed order, following `onboarding.md`:
1. NDA sent
2. NDA signed and filed
3. Contract drafted
4. Contract signed and filed
5. Letter of intent sent
6. Scope confirmation received
7. Welcome email sent
8. Invoice prefix assigned
9. Kickoff meeting scheduled
10. Tools provisioned

For each unchecked item in order:
- Draft the matching artifact into `<clients-dir>/<slug>/onboarding/` where applicable
  (items 1-7 produce a draft; 8-10 are admin updates).
- Apply the write: update `onboarding.md` inline (`[x] <item>: <action> YYYY-MM-DD`),
  and update the README frontmatter field where applicable.
- Create a follow-up task in your task tracker for any "sent" or "requested" action.
- If "Contract signed and filed" flips to checked this session, set a
  `contract_just_signed` flag for step 7.
- On "skip": leave the item `[ ]` and note it. Items 1-2 (NDA) accept "skip both" → `[~]`.
- On user abort: stop the walk. Completed items keep their state; the half-processed
  item rolls back (no draft written, no checklist edit).

### 7. Activation prompt
Trigger only when `contract_just_signed` is true. On confirmation:
- Edit the README frontmatter `status` from `prospect` to `active`.
- Append a one-line entry to your activity log.
- Move the client from the prospect list to the active list in your client index.

### 8. Task closure sweep
For every item that flipped `[ ]` → `[x]` this session, find the matching open
follow-up task in your tracker and mark it done. Skip items with no matching task
(checked manually before the skill saw them).

### 9. Final report (print one block)
```
Session result for <client-name> (<slug>):
- Items advanced: <count> (<titles>)
- Items skipped: <count or "none"> (<titles + reason>)
- Drafts written: <paths under <clients-dir>/<slug>/onboarding/>
- Tasks created / closed: <counts>
- Activation triggered: <yes (prospect → active) | no>
- Next pending item: <title or "onboarding complete">
- Manual fill needed: <{{TK-…}} placeholders surfaced in drafts, if any>
```

## Edge cases
- Proposal missing: hard halt; suggest drafting one first.
- Multiple proposals: pick latest by filename date; confirm or override.
- Frontmatter field already filled: show current value, ask "keep or override?".
- Template stub is a heading only: use as-is, warn, and fill legal drafts with the
  placeholder map plus a "_Legal body to source from a reviewed template before sending._" line.
- A follow-up task already exists for the same item + client: skip; do not duplicate.
- Pricing not parseable: surface `{{TK-confirm-pricing}}`; ask once at the start.

## Handoff contract (assumed inputs)
This skill never creates new structure; it advances state. It assumes a prior setup
step has produced, for `<slug>`:
- `<clients-dir>/<slug>/README.md` with the nullable fields `contract_path`, `nda_path`,
  `invoice_prefix`, `tools_access`.
- `<clients-dir>/<slug>/onboarding.md` with all 10 items unchecked.
- `<clients-dir>/<slug>/onboarding/` folder for drafts.
- `<templates-dir>/{nda,loi,welcome-email,contract}.md` (possibly stubs).
- A proposal in `<clients-dir>/<slug>/proposals/`.
