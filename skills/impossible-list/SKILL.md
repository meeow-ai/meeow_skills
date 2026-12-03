---
name: impossible-list
description: Keep a short file of tasks an AI failed at, with what was asked, what context it had and how success was checked. Before calling a failure a model limit, ask whether the goal was vague or there was no way to check it; most "impossible" tasks turn out to be one of those. When a new model or tool arrives, rerun the real model-limit entries with a better prompt and a better check, and record what happened. For people using any AI app, and for agents.
trigger: the AI failed a task, the user gave up on a task, or the user switched models or tools (including "this model can't do X", "let's try another AI", a new model release)
last_updated: 2026-12-03
---

# impossible-list

When an AI fails, most people shrug and move on, and the failure is forgotten. Months later a better model
arrives and nobody remembers what to try again.

The impossible list keeps those failures. It's also honest about them: many tasks fail not because the model
can't do them, but because the goal was vague or there was no way to tell a right answer from a wrong one.
Those you can fix today.

In a chat app: keep the list in a note, and paste the prompts below when something fails.

## Where the list lives

One file, `IMPOSSIBLE.md`, in the project folder or your home folder. An agent asks once which one, then
remembers. In a chat app, any note works.

Each entry:

```
## [date] [short task name]
- Model/tool: [name and version, if known]
- Task: [what was asked, in one or two lines]
- Prompt: [the prompt, or a summary of it]
- Context given: [files, examples, background the model had]
- Check: [how you knew it failed: what was wrong, or "no real check"]
- Verdict: underspecified | missing-check | model-limit
- Retries: [date, model, pass | partial | fail, one line why]  (same-day fixes and later reruns)
```

Never write passwords, keys, tokens or personal details into an entry. Summarise around them ("the API key
from my settings"), or write "private" in that field.

## Filing a failure

### 1. Three questions before the verdict

```
This task failed: [task]. Before we file it, answer honestly:
1. Was the goal clear enough that two people would agree on what "done" looks like?
2. Was there a way to check whether the result was right (a test, an example answer, a number)?
3. Did the model have the context it needed (files, background, examples)?
```

### 2. Pick the verdict

| Verdict | When |
|---------|------|
| underspecified | The goal was vague, or the model was missing context. Fix: rewrite the goal, add the context, try again now. |
| missing-check | Nobody could tell right from wrong. Fix: make the check first (a test, a worked example), then try again now. |
| model-limit | Clear goal, a real check, enough context, and it still failed. Only this one waits for a better model. |

If question 2 is "no", it's missing-check: that wins, because the check gets built first. Otherwise, if
question 1 or 3 is "no", it's underspecified. Only three "yes" answers make it model-limit. Note any second
gap in brackets after the verdict.

A check only counts if it can tell right from wrong every time. "I reran it a few times" on something that
fails 1 in 20 runs is not a check; neither is "it looked fine".

### 3. Fix what you can now

For underspecified and missing-check entries, offer to fix the gap and retry today. Record the result under
Retries either way. If the retry happens in another app, the user brings the result back, or adds the line
themselves.

## Rerun mode

When the model or tool changes (a new release, a switch to another app):

```
Here's my impossible list: [paste the model-limit entries].
I now have [new model or tool]. For each entry, write a better prompt and a better check,
then tell me which ones are worth rerunning first and why. Up to 5.
```

Rerun them one at a time. For each, add a line under Retries: date, model, and pass, partial or fail with one
line of why. An entry that passes stays in the file, marked solved, as a record of when it became possible.

## Rules

- **Model-limit is the last verdict, not the first.** Ask the three questions every time.
- **No secrets or personal data** in the file, ever.
- **Keep entries short.** A few lines each; the point is to be able to rerun them, not to write essays.
- **Record reruns, including failures.** A task that fails on three models in a row is useful to know.

## For agents

- Trigger when a task fails, the user gives up, or the user mentions switching models or tools. Offer once, in
  plain words ("Want to note this down as something AI failed at, so you can retry it later?"); if they say no, drop it.
- A failure and a switch together: file the failure first, then check the list for model-limit entries to rerun.
- If you didn't see the failed attempt, ask what prompt and context the other model had before proposing a verdict.
  Ask the three questions in the same message.
- With file access, ask where IMPOSSIBLE.md lives only the first time (in a chat app, the user keeps a note). Append; never rewrite old entries except to add retries.
- Ask the three questions yourself and propose a verdict with reasons. The user confirms it.
- Remove secrets before writing: keys, tokens, passwords, emails, names of private people. When unsure, leave it out.
- On a model or tool change, list the model-limit entries in one message and offer to rerun them. Don't rerun
  without a yes.

Fed by [kill-date](../kill-date/SKILL.md) when something was killed for lack of a capability. Rerun results
feed the next [stretch](../stretch/SKILL.md).

Inspired by Addy Osmani's essay "The 10-100x more ambitious version of your goals" (December 2026). The method and wording here are ours, and so are any mistakes.
