---
name: stretch
description: When someone states a goal, a plan or a time estimate, test a much bigger version of it before they start. Ask what they'd do if making it were 10x or 100x cheaper, cut the timeline to a thirtieth, and sort every blocker into a real limit, an old habit from when building was slow, or a missing check. The result is a stretched goal with a definition of done and a first step for today, framed as an experiment, then handed to preflight. For people using any AI app, and for agents.
trigger: the user states a goal, plan or time estimate ("I'll do X in 3 months", "I want to build Y", "this will take a few weeks")
last_updated: 2026-12-03
---

# stretch

Making things with AI is now cheap and fast. Most plans still carry habits from when it was slow: a three-month
timeline because things used to take three months, a small scope because big used to mean a team. Stretch
tests a bigger version before you start.

But cheap making also means cheap junk. A bigger goal with no way to check it is just more junk, faster. So
stretch always ends with a definition of done, and hands off to preflight.

The result is an experiment, not a promise. If the stretched version doesn't work out, you've lost a day,
and you still know which blockers were real.

In a chat app: paste the prompts below in order, filling the [brackets].

## The steps

### 1. The multiplier question

```
My goal: [goal, in your words]. My estimate: [time or effort].
If making this were 2x cheaper, what would I add? 10x cheaper? 100x cheaper?
Give one short line for each level. Don't shrink anything to be realistic yet.
```

Each level should change the goal itself, not just the pace: more users reached, a harder problem solved, a
whole set instead of one item.

### 2. Divide by 30

Take the whole calendar time, testing and review included, and divide it by 30: three months becomes three
days, seven weeks becomes about a day and a half.

```
Suppose I had to reach [the level I pick: original, 2x, 10x or 100x] by [estimate ÷ 30].
What would have to be true? List the blockers that stand in the way, up to 7, only real ones.
```

### 3. Sort every blocker

Put each blocker in exactly one bucket:

| Bucket | Means | Example |
|--------|-------|---------|
| REAL | A limit that's still there when making is cheap: money, law, other people's time, physics, the waiting time of a real-world process | "The app store review takes a few days." |
| HABIT | Left over from when making was slow, and no longer true | "I need to plan every screen before I start." |
| CHECK | Missing: you couldn't tell if the result is right or good | "I have no way to know the numbers in the report are correct." |

```
Sort each blocker into REAL, HABIT or CHECK, one bucket each, with one line on why.
If you're unsure between two, say which and why.
```

Tie-break: if the blocker is about knowing whether the result is right, it's CHECK. If it would still be
there with unlimited free making, it's REAL. Otherwise it's HABIT.

### 4. Decide what to do with each bucket

- **CHECK first.** Build the missing checks before building the thing: a test, a sample answer to compare
  against, a person who will try it, a number to measure. Without them, a faster build only makes faster junk.
- **HABIT: skip, as an experiment.** Drop one or two habits and see what happens. Keep the ones that turn out
  to matter.
- **REAL: plan around.** Start the slow real-world parts today so they run while you build.

### 5. Output

```
STRETCHED GOAL: [one sentence]
DONE MEANS: [how you'll know it worked: the checks from step 4]
FIRST STEP TODAY: [one action, under an hour]
EXPERIMENT ENDS: [the ÷30 date, or a few days after] (then keep the stretch, or go back to the original plan)
WAITING ON: [REAL waits longer than the experiment, e.g. another team's approval: started today, tracked separately]
```

Then hand off to preflight with this block as the GOAL and DONE.

## Rules

- **Always end with DONE MEANS, then hand off to preflight.** A stretched goal with no definition of done is how
  junk gets made. If there's no way to check the result, the stretch isn't ready; go back to step 4.
- **Don't shrink the goal out of habit.** That applies to the AI too: models tend to trim scope and pad
  timelines to sound sensible. Shrink only for a REAL blocker, and name it. The AI can propose a shrink;
  the user decides.
- **The user picks the level.** Offer 2x, 10x and 100x; don't push the biggest one.
- **It's an experiment.** Give it an end date, and going back to the original plan is a fine result.
- **Set limits, not quotas.** "Up to 7 blockers, only real ones."

## For agents

- **When stretch, preflight and prompt-chain trigger on the same goal**, ask all their opening questions in one
  message: the stretch level and blockers, the intent echo (GOAL, DONE, ASSUMED), and the chain's step 1 questions.
  Skip any question another one already answers. One round of questions, then work.
- Trigger on a stated goal, plan or estimate. For a small task ("fix this typo") or "just do it", skip stretch.
- Write the 2x / 10x / 100x lines yourself (one each, for this user's goal), then ask the user to pick a level
  and name their blockers for the ÷30 date, all in one message. Add any blockers they missed.
- For non-technical users, explain the buckets in plain words in the first message, before asking for blockers ("REAL: still a limit even if
  making were free; HABIT: left over from when it was slow; CHECK: a way to tell if it's right is missing").
- Don't trim the scope on your own because the stretch feels too big. If you think a blocker is REAL, say which
  one and why, and let the user decide.
- Sorting is yours to propose and the user's to correct. Show the table, then wait.
- Finish with the output block and one line on why DONE MEANS matters ("a bigger goal with no way to check it
  just makes junk faster"). Then run preflight on it (intent echo with the stretched goal as GOAL). If preflight
  isn't installed, you ask the user to confirm the goal and DONE MEANS in their own words, and reissue the
  block with any changes.

After the work: [kill-date](../kill-date/SKILL.md) for anything you launch, [impossible-list](../impossible-list/SKILL.md)
for anything that failed. Next in the loop: [preflight](../preflight/SKILL.md).

Inspired by Addy Osmani's essay "The 10-100x more ambitious version of your goals" (December 2026). The method and wording here are ours, and so are any mistakes.
