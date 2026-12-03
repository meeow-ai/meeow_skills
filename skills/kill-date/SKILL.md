---
name: kill-date
description: Before launching anything new (a feature, side project, automation, subscription, AI-built app), set one success number, one check date, and a default outcome of KILL unless it is actively rescued. On the date, show the number, ask keep or kill, and treat a kill as a win. Record what was learned, and send capability gaps to the impossible list. For people using any AI app, and for agents.
trigger: the user is about to launch, ship, start or subscribe to something new: a feature, side project, automation, subscription, or an app an AI built
last_updated: 2026-12-03
---

# kill-date

Code is cheap. Promises aren't.

Making a new app, automation or feature now takes an afternoon. Keeping it running takes much longer: fixing
it, paying for it, remembering it exists. Cheap making fills your life with things nobody uses, and each one
costs a little every month.

A kill date fixes that at the start. Before you launch, you decide what success looks like and when you'll
check. If it hasn't earned its place by then, it goes. Killing it isn't failure; it's the plan working.

In a chat app: paste the prompts below, and put the check date in your calendar.

## Before launch

### 1. Set the three things

```
I'm about to launch [thing]. It's for [who / what for].
Help me set:
- ONE number that shows it's working (something I can count, not a feeling),
- ONE check date (soon: days or weeks, not months),
- the default: KILL on that date unless the number is met or I rescue it on purpose.
Suggest a number and a date that fit, and tell me why.
```

Good numbers are things you can count without effort: times used per week, people who came back, money
saved, hours saved. One number, not a dashboard. If it costs money, pick a number that covers the cost
(times used × minutes saved × hourly cost ≥ the monthly bill), so "met" also means "worth it". Ask the user
for the minutes and the hourly cost; don't guess them.

Pick a date that gives a fair test: if the first week or a holiday would skew the count, count only a later
window (for example "week 2 only") and say so in the block.

**Optional tripwire** for things other people see (customers, a team): one event that kills it early, before
the date. Example: "a wrong reply reaches a customer twice". A tripwire kill is final: no rescue.

Example: "If I don't open my habit app 4 days a week by Jan 15, I delete it."

### 2. Write it down

```
KILL DATE: [thing]
- Number: [what is counted] ≥ [target]
- Check on: [date]
- Default: KILL
- Costs while alive: [money per month, upkeep]
```

Put it where you'll see it on the date: a calendar entry, a note in the project, or a file the agent keeps
(`KILL-DATES.md`).

## On the date

### 3. Show the number, then choose

```
Today is the check date for [thing]. The target was [number]. The real number is [result].
Keep or kill? If keep: what's the new number and date? If kill: what did I learn?
```

- **Number met → keep**, and set the next check date. Things that stay still get checked.
- **Number missed → kill**, unless you rescue it on purpose: say why, set a new number and a new date.
  One rescue per thing. Keeping only the part that worked (a smaller scope) counts as that rescue.
  If the rescue misses too, it goes.

### 4. Kill it properly

Delete it, cancel the subscription, turn off the automation, archive the code. Then write two lines:

```
KILLED: [thing] on [date]
Learned: [what this taught you, one or two lines]
```

A kill is a win: you got your answer quickly and stopped paying for it. Mark it as one.

If it died because the AI couldn't do part of it (not because nobody used it), add that part to
[impossible-list](../impossible-list/SKILL.md) so you can retry it on a better model.

## Rules

- **One number, one date, default KILL.** Without the default, everything drifts into "keep for now".
- **Short dates.** Days or weeks. If it needs six months to prove anything, launch a smaller test first.
- **Count, don't feel.** "I like it" isn't a number.
- **Celebrate kills.** A quick kill frees money, time and attention for the next thing.

## For agents

- Trigger when the user is about to launch, ship, start or subscribe to something new. Offer once, in plain
  words, with your suggested number and date already in the offer, and one line on why: "Code is cheap.
  Promises aren't. Making it took an afternoon; keeping it costs every month." "Just launch it" means skip.
- In a chat app with no files or memory: give the user the block and ask them to put the date in their
  calendar. Don't ask where to keep a file.
- Let the user change the number and date. With file access, keep the block in `KILL-DATES.md` (ask once where).
- If the user mentions the thing after its check date, or opens a session past it, raise it once: show the
  number if you can get it, otherwise ask for it.
- On kill, list the concrete clean-up steps (files, subscriptions, scheduled jobs) and do the ones the user
  approves. Never delete or cancel anything without a yes.
- Write the Learned lines in the user's words.

The loop goes on: what you learned feeds the next [stretch](../stretch/SKILL.md).

Inspired by Addy Osmani's essay "The 10-100x more ambitious version of your goals" (December 2026). The method and wording here are ours, and so are any mistakes.
