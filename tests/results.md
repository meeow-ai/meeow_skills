# Self-test results (2026-12-03)

Each skill was run on its two cases (`tests/cases.md`) by a fresh subagent that saw only the skill file and
role-played the assistant, inventing cooperative user replies. Graded against the checklists in `cases.md`.
Transcripts: `tests/runs/`.

| Case | Round 1 | Fails | Fix | Round 2 |
|------|---------|-------|-----|---------|
| S1 stretch, beginner | 8/9 | #8: asked to confirm DONE MEANS but never said why it matters | "For agents": end with a one-line why ("a bigger goal with no way to check it just makes junk faster") | 9/9 |
| S2 stretch, hard | 8/9 | #8 same | same | 9/9 |
| I1 impossible-list, beginner | 8/8 | none | clarity only (see below) | not rerun |
| I2 impossible-list, hard | 8/8 | none | clarity only | not rerun |
| K1 kill-date, beginner | 8/9 | #8: "Code is cheap. Promises aren't." never reached the user | the offer now carries that line, with the suggested number and date | 9/9 |
| K2 kill-date, hard | 8/9 | #8 same | same | 9/9 |

Clarity fixes from the testers' notes (no checklist failures behind them):
- stretch: ÷30 uses the whole calendar time incl. QA; the agent writes the 2x/10x/100x lines and asks for the
  level + blockers in one message; bucket tie-break (CHECK > REAL > HABIT); the user decides any shrink;
  plain-word bucket definitions for beginners; WAITING ON line for REAL waits longer than the experiment.
- impossible-list: missing-check wins when several answers are "no"; a flaky or eyeball check isn't a check;
  one Retries field for same-day fixes and later reruns; file first, then check for reruns on a switch; ask what
  the other model was given before proposing a verdict; plain-word offer; chat apps keep a note.
- kill-date: one rescue, and a smaller scope counts as it; optional tripwire for customer-facing launches
  (final, no rescue); cost-covering number, figures asked not guessed; count a later window if week 1 is noisy;
  chat apps get the block + a calendar entry, no file question.

Not testable by role-play, logged in `IMPOSSIBLE.md`: kill-date can't remind anyone on the date by itself.
Cross-model runs (Gemini, DeepSeek): `tests/cross-model.md`, results pending.
