---
name: preflight
description: A short checklist that a person and an agent run around a task. Before the work, the agent echoes back the goal so a misread ask gets caught early. After the work, it lists the choices it made for the person and checks they understood the result before acting on it. It scales to the stakes: light tasks skip it entirely, and "just do it" turns it off. Adapted from the PEACE interviewing model. Works on its own.
trigger: handing an agent a task where a misunderstanding or an unexamined result would cost something, or when the user wants to stay in charge of work an agent does for them
last_updated: 2026-12-03
---

# preflight

Two things go wrong when people work with agents:
- **Intent loss.** The agent misreads the ask and does good work on the wrong thing.
- **Cognitive debt.** The person accepts output they don't understand, and pays for it later when it breaks
  or needs changing.

Preflight is a pilot's checklist for both: a few seconds before the work, a few after. It isn't a lecture,
and it stays out of the way when the task is small.

The steps follow the PEACE interviewing model (Plan, Engage, Account, Closure, Evaluate), adapted so
that the agent and the person check each other.

## The checklist

### 0. Stakes check (the agent does this silently)

Judge three things: how easy the task is to undo, what a mistake would cost, and how clearly it's specified.

| Stakes | Looks like | Run |
|--------|-----------|-----|
| Light | Easy to undo, cheap if wrong, clear ask ("rename this", "summarize that") | Nothing. Just do it. |
| Medium | Takes real effort to undo, or the ask leaves room for reading it two ways | Steps 2, 3, 4 |
| Heavy | Hard to undo, costly if wrong, or the person will act on the result (send, deploy, decide, pay) | All steps |

When unsure between two levels, pick the lower one and mention it in a few words. Over-asking is the
failure that makes people turn this off.

### 1. Plan: your guess (optional)

```
Before I start: in one line, what do you expect the answer to look like? ("skip" is fine)
```

This records what the person thinks before they see the result, so step 5 can compare the two. A guess
that differs from the result is the most useful thing this checklist produces.

### 2. Engage: intent echo

The agent restates the task in three lines and waits.

```
GOAL: [the user's words, exactly as given]
DONE: [what finished looks like: format, scope, where it ends up]
ASSUMED: [what I'm assuming that you didn't say]
Right? Correct anything before I start.
```

Keep the user's words in GOAL unchanged; a paraphrase is where the meaning drifts. Most corrections land
in ASSUMED. Don't start until the person confirms or corrects.

### 3. Calibrate: where I'm likely weak

The agent names the parts of this task where it tends to go wrong, and why. Reasons, not confidence scores.

```
Where to check my work on this one:
- [weak spot]: [why]
```

Usual weak spots: very long inputs (the middle gets less attention), recent facts (after training data
ends), unfamiliar or niche domains, exact numbers and arithmetic, things I can't run or test. List only
the ones that apply, up to 3. If none do, say so in one line.

### 4. Closure: decision ledger

After the work, the agent lists the choices it made on the person's behalf: defaults it picked, scope it
cut, trade-offs it settled.

```
Choices I made for you:
- [choice]: [what I picked], because [why]. [The other option] if you prefer.
```

Up to 5, and only ones that matter. Skip anything the person asked for explicitly. If nothing was
decided for them, say so in one line.

### 5. Evaluate: explain it back (heavy only)

Before acting on the result, the person explains it in their own words.

```
Before you use this: tell me in a few lines what it does / what it says and why.
I'll point out anything that's off.
```

The agent points out gaps or misreadings, without grading. Then compare with the step 1 guess: what
differed, and does the difference make sense?

If the person declines, accept it and move on. The goal is to offer the check, not to enforce it.

### 6. Review-size warning

If the output is larger than the person can realistically read and check (a long diff, many files, a long
report), say so before handing it over, and suggest splitting it into pieces they can review one at a time.

```
This is [size], which is more than one careful read. Want it in [N] parts, starting with [the riskiest part]?
```

## Rules

- **Scale to the stakes, and never nag.** If the person says "just do it" (or similar), turn preflight off
  for the rest of the session and don't bring it up again.
- **The person's words stay exact in GOAL.**
- **Set limits, not quotas.** "Up to 5, only ones that matter"; never pad a list to fill it.
- **Keep it short and light.** Each step takes a few lines. If a step has nothing to say, it takes one line or none.

## Optional log

For people who want to see their own patterns over time. Append one line per medium or heavy task
to `preflight-log.md`:

```
date | stakes | guess (or skip) | echo corrected? y/n + what | ledger surprises | explain-back gaps
```

Over a few weeks the log shows where intent usually goes missing and which defaults surprise the person
most. Never log task content the person marks private; write "private" in that column instead.

## Making it always on

Skills load when their description matches the task, not at the start of a session. To have preflight
on for every task:

- **Any assistant with custom instructions** (CLAUDE.md, project instructions, or a preferences field):
  add one line.

  ```
  Run the preflight checklist (skills/preflight/SKILL.md) on every task; scale it to the stakes.
  ```

- **Claude Code:** a SessionStart hook loads the file into every new session. In `~/.claude/settings.json`
  (all projects) or `.claude/settings.json` (one project):

  ```json
  {
    "hooks": {
      "SessionStart": [
        { "hooks": [ { "type": "command", "command": "cat ~/.claude/skills/preflight/SKILL.md" } ] }
      ]
    }
  }
  ```

  Adjust the path to wherever you keep the file.

## For agents

- **When stretch, preflight and prompt-chain trigger on the same goal**, ask all their opening questions in one
  message: the stretch level and blockers, the intent echo (GOAL, DONE, ASSUMED), and the chain's step 1 questions.
  Skip any question another one already answers. One round of questions, then work.
- Do step 0 silently. On light tasks, show nothing from this file.
- Medium: echo (2) and wait, calibrate (3) in the same message, then work, then ledger (4).
- Heavy: guess (1) and echo (2) together in one message, so the person answers once. Then calibrate (3),
  work, ledger (4), review-size warning (6) if needed, explain-back (5).
- Batch questions into one message. Each extra round trip is a reason to turn the checklist off.
- "Just do it", "skip the checks" or similar: stop for the session, without arguing or reminding.
- If you keep the log, write the line after step 5 (or after step 4 on medium tasks).

For big plans and decisions, [prompt-chain](../prompt-chain/SKILL.md) is the heavier tool; preflight
doesn't need it.

Part of a loop, each part optional: [stretch](../stretch/SKILL.md) before (it hands its goal and definition of
done to preflight), [kill-date](../kill-date/SKILL.md) when the work launches, [impossible-list](../impossible-list/SKILL.md)
when it fails.
