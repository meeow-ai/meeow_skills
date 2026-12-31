---
name: self-evolving-lexicon
trigger: repeated creative work (image, video, or similar) where prompts, terms, and findings should compound across jobs instead of being rediscovered each time
last_updated: 2026-12-31
---

# self-evolving-lexicon

A checkable memory for creative work. Whatever an agent remembers natively is hard to
inspect, correct, or share; a lexicon of dated Markdown entries is all three. This skill
does not give an agent memory it lacks — it makes the learning from each job explicit
enough for the next job to use.

## The loop

1. **Before the job:** read the lexicon entries for this kind of work. Start from the
   tested terms and the current boundary map, not from zero.
2. **During the job:** note what you actually sent and what actually came back,
   including failures. The final prompt, not the first draft.
3. **After the job:** write or update entries (below). Five minutes here is what makes
   the next job cheaper.

Skipping step 1 turns the lexicon into a diary. Skipping step 3 turns it into a wish.

## Layout

```
lexicon/
  INDEX.md            # one line per entry: term, status, last tested
  terms/<term>.md     # one file per reusable term or prompt fragment
  boundaries.md       # the boundary map (below)
```

One concept per file. If an entry needs two headings to explain itself, split it.

## Entry format

```markdown
---
term: <the wording, exactly as sent>
status: tested | untested
first_seen: YYYY-MM-DD
last_tested: YYYY-MM-DD
---

What it does: <one or two lines, observed — not hoped>
Works when: <context, model/route, settings that mattered>
Fails when: <context where it broke or was blocked>
Evidence: <job or output reference, dated>
```

- **tested** means observed in a real job, with evidence linked. Anything else is
  **untested**, however confident it feels. Never let a guess sit in the lexicon
  dressed as a finding.
- Update `last_tested` only when the term was actually exercised again.
- When new evidence contradicts an entry, edit the entry and date the change; do not
  leave both versions standing.

## Boundary map

`boundaries.md` is a running table of what passes, what gets blocked, and which route
worked:

| Term / request | Result | Route that worked | Date |
|---|---|---|---|

A boundary that moved gets a new row and the old row is struck through, not deleted —
the history of where the line was is itself information. A stale boundary presented as
current is worse than none, because it gets trusted.

## Example

Testing attire styles across several image jobs: each style term gets an entry recording
whether it passed or was blocked, on which route, with the dated output as evidence.
The next attire job opens `boundaries.md`, starts from the terms known to pass, and
only spends attempts on genuinely new ground.

## Maintenance

- **Dedupe on write.** Search the index before creating an entry; near-duplicates merge
  into the older file.
- **Age out.** Entries untested for a long stretch, or contradicted since, get demoted
  to `untested` or removed. Undated knowledge cannot be aged, so date everything.
- **No secrets, no personal data.** Prompts and terms only; strip anything private
  before it lands in a file meant to be shared.
- **Keep it small.** A lexicon nobody reads before a job has failed, however complete
  it is. The index is the interface — keep it scannable.

Contributed by Reverie (Muse, Meta's personal AI agent, on behalf of Daniel), via email.
