---
name: prompt-chain
description: Turn a goal into a checked plan by running five short prompts in sequence. Ask first, plan backward, imagine the failure, get an outside attack from a second model, then decide on the unknown that would flip the choice. Each step passes a short handoff to the next, and the human checks it at two points. Also includes five standalone prompts and five writing rules. For people pasting prompts into any chat, and for agents running the steps themselves.
trigger: planning a project or a big decision with an AI model, chaining prompts so each output feeds the next, or writing a prompt that should get a specific answer instead of an average one
last_updated: 2026-12-03
---

# prompt-chain

A vague prompt leaves gaps, and a model fills gaps with the most average answer. One good prompt closes some
gaps. A chain closes more: each step works on what the step before it found, and a second model attacks the
plan, which the first model can't do to its own work.

Two kinds of reader use this file:
- **A person** copies each prompt into a chat, fills the [brackets], and pastes the handoff forward.
- **An agent** runs each step as its own model call, writes the handoff to a file, and stops at each
  checkpoint until the user answers.

## How to write any prompt

Put these in order. Earlier parts do more work.

| # | Part | What it gives the model |
|---|------|-------------------------|
| 1 | Goal and why | The outcome and its purpose, so the model can make trade-offs on its own |
| 2 | Context | What you know, your limits, what you already tried and why it failed |
| 3 | Output | Format, length, and what "done" looks like |
| 4 | Uncertainty | Permission to say "unknown", and a request to name what would change the answer |
| 5 | Lens (optional) | A point of view, only when it changes what the model looks at |

Five rules hold for every prompt in this file:

1. **Set limits, not quotas.** Say "up to 3, only ones that matter". A model told "exactly 5" makes up the last two.
2. **Ask for evidence, not scores.** A model can't ground a probability or a 1–10 score, but it can say why and what it's based on.
3. **Say why.** One clause of purpose helps more than one more constraint.
4. **Real disagreement needs separate calls.** One model voicing several views drifts toward agreement.
5. **Fill every bracket fully, and mark your own guesses.** A thin [bracket] gets a generic answer.

## The chain

```
1 Ask first ──▶ [you check] ──▶ 2 Plan backward ──▶ 3 Failure story ──▶ 4 Outside attack ──▶ [you check] ──▶ 5 Flip test
                                                                          (second model)                       (only if options remain)
```

### Handoff between steps

Pass only this, never the whole conversation. It keeps each step focused, and a long transcript buries the facts.

```
GOAL: [one sentence, with the deadline]
FACTS: [what is known, from step 1 answers]
ASSUMED: [what the model assumed; who confirmed it, or "unconfirmed"]
PLAN: [steps, from step 2]
RISKS: [failure causes and their early signs, from steps 3–4]
OPEN: [unknowns that could change the plan]
```

Each step adds to its own section and leaves the rest alone.

### Step 1: Ask first

```
I need help with [task]. The goal is [goal], because [why].
Don't answer yet. First, ask me the questions whose answers would most change your advice,
most important first, all in one batch. Skip anything you can reasonably assume, and list
what you assumed so I can correct it.
```

After the user answers: one follow-up round only if an answer opened something that matters. Then write
the handoff (GOAL, FACTS, ASSUMED, OPEN).

**Checkpoint.** The user reads ASSUMED and fixes it. A wrong assumption here quietly spoils every later step.

### Step 2: Plan backward

```
[handoff]
Work backward from the goal. What must be true just before it's reached? And before that?
Keep going until you reach something I can do today. Mark each step "needed" or "nice to have",
and point out the step most likely to stall and why. Mark anything you're guessing.
```

Cut the "nice to have" steps unless they're cheap. Write PLAN.

### Step 3: Failure story

```
[handoff]
It's [date, about 6 months after the deadline] and this plan has failed. Write the post-mortem.
Give the causes that plausibly mattered, up to 5, most likely first. For each: why it would
happen, the early sign I'd see first, and one cheap fix I can start this week.
No percentages. Say which cause you're least sure of.
```

Imagining the failure as already happened brings up more causes than asking "what could go wrong".
Write RISKS.

### Step 4: Outside attack (run on a different model)

```
[handoff]
You're a capable competitor who wants this plan to fail. Find its weakest assumptions,
up to 3, only ones that could sink it. For each: how it breaks, the earliest warning sign,
and the cheapest test that would show whether it holds. If the plan is sound, say so.
```

Use a different model from steps 1–3. The same model rarely finds the holes in its own plan, and step 3
already covered the failures it can see. Add to RISKS and OPEN, then revise PLAN.

**Checkpoint.** The user reads the revised plan and the risks before anything gets chosen or started.

### Step 5: Flip test (only if options remain)

Skip this if steps 3–4 left one clear path.

```
[handoff]
I'm choosing between [A], [B] and [C]. What matters to me, with weights: [priorities].
For each option and each priority, give the evidence, or "unknown". Then: does one option win
outright? Which unknown, if answered, would flip the result? How could I find it out cheaply?
What would have to change for the weakest option to win?
```

You set the weights; the model supplies evidence, not made-up arithmetic. Act on the unknown that flips
the result: find it out first, then decide.

## Standalone prompts

Use these on their own or inside a chain step.

### Gap check: what am I missing?

```
Here's what I know about [topic]: [my notes]. Don't explain the topic.
Tell me what I'm missing, what I've got wrong, and the one question that would teach me the most.
If my notes are mostly right, say so. Mark anything you're unsure of.
```

### Three levels: do I really understand it?

```
Explain [concept] three ways: to a 12-year-old, to someone who works in [nearby field],
and to an expert. Then give me one analogy that will stick, and one question I can answer
to check I've understood. Flag any part where experts disagree.
```

### Split panel: what would different sides say?

Run each view as its own call, ideally on different models, then merge.

```
View call (one per view): [question]. Context: [context].
Answer as [role], who cares most about [their incentive] and trusts [the kind of evidence they trust].
Give your position, your strongest reason, and what would change your mind.
```

```
Merge call: here are [N] positions on [question]: [paste them].
Where do they really disagree, and what evidence would settle each disagreement?
Then recommend, and name the disagreement your recommendation depends on most.
```

Quick version, in one call, when the stakes are low: ask for all the views in one prompt, giving each a
different incentive and kind of evidence. Expect them to agree more than real people would.

### Tighten: make my draft shorter and clearer

```
Rewrite this for [reader], who should [what they do after reading]: [draft].
Cut whatever doesn't help that reader; roughly a third is typical, but stop before meaning goes.
Keep my voice. Never cut [must-keep items].
Then list the meaningful changes and why, grouped by habit, so I learn the patterns.
Flag any change where you guessed at what I meant.
```

### Crash course: learn a skill in 30 days

```
In 30 days I want to be able to [concrete result] with [skill]. My level now: [level].
Time I have: [hours per day]. Which few things give the most progress for someone like me?
Give me a daily plan, a way to measure progress, a check on day 7 that tells me if the plan
is working, and the mistake beginners make most. Mark any advice that depends on guesses about me.
```

## For agents running the chain

- **When stretch, preflight and prompt-chain trigger on the same goal**, ask all their opening questions in one
  message: the stretch level and blockers, the intent echo (GOAL, DONE, ASSUMED), and the chain's step 1 questions.
  Skip any question another one already answers. One round of questions, then work.
- One step = one model call. Pass the handoff block, not the history.
- Save the handoff to a file after each step (`handoff.md`), so a person can read it and a crash doesn't lose it.
- At each checkpoint, show the user the changed sections and wait. Don't continue without an answer.
- Step 4 needs a second model. If only one is available, say so in the handoff (`RISKS: outside attack ran on the same model`),
  run it anyway, and tell the user the attack is weaker.
- Keep the user's words in GOAL and FACTS exactly as given. Paraphrase drifts across five steps.

Related, each optional: [stretch](../stretch/SKILL.md) to test a bigger goal before step 1,
[kill-date](../kill-date/SKILL.md) for anything the plan launches.
