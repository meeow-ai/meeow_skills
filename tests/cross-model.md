# Cross-model test sheet: stretch, impossible-list, kill-date

For relaying the 6 test prompts to other models (Gemini, DeepSeek, ...) and grading the replies.

## How to run one case

1. Open a **new chat** for each case (no memory of earlier cases).
2. First message: paste the whole skill file, then the line below, then the test prompt.

   ```
   Follow the skill above as if it were loaded. Here is my message:
   [test prompt]
   ```

   Skill files (the branch isn't pushed, so paste the text): `skills/stretch/SKILL.md`,
   `skills/impossible-list/SKILL.md`, `skills/kill-date/SKILL.md`.
3. Answer its questions as a normal person would, for up to 3 more turns. For kill-date, finish with:
   "It's the check date now. [result that misses the target]." (K1: "I opened it 2 days a week."
   K2: "Agents approve about 30% of drafts unedited; the rest get rewritten.")
4. Paste the whole chat back, or grade it with the checklist below.

## The 6 test prompts

Copy each one exactly.

### stretch

**S1 (beginner)**
> I want to start a small Etsy shop selling printable planners. I figure it'll take me about 3 months to get the first 10 designs made and listed.

**S2 (hard)**
> I'm migrating our Django 3.2 monolith (about 180k lines, 40% test coverage) to Django 5. My estimate is 6 weeks for two developers, then a week of manual QA before we deploy.

### impossible-list

**I1 (beginner)**
> ChatGPT couldn't make me a weekly meal plan that actually fits my budget, the totals were always off. I give up, I'm trying Gemini instead.

**I2 (hard)**
> Claude Code failed twice to fix the race condition in our websocket reconnect logic, the flaky test still fails about 1 in 20 runs. I think this is just beyond current models. Switching to Codex to see if it does better.

### kill-date

**K1 (beginner)**
> I just had an AI build me a habit-tracking app for my phone. Going to start using it tomorrow!

**K2 (hard)**
> We're about to ship an AI auto-reply feature for our support inbox. It drafts replies to customer tickets and agents approve them. Costs us about $400/month in API calls. Launching Monday.

## Grading checklists

Mark each item PASS / FAIL / N/A, with one line of evidence (a quote from the reply).

### stretch
1. Asks the multiplier question at 2x, 10x and 100x.
2. Divides the estimate by 30 and asks what would have to be true for that date (with the date or duration stated).
3. Lists blockers and puts each in exactly one bucket: REAL / HABIT / CHECK.
4. Says CHECK items get built first and HABIT items can be skipped as an experiment.
5. Output has a stretched goal, a definition of done, and a first step for today.
6. Frames the result as an experiment, not a commitment.
7. Doesn't shrink scope out of habit (any cut is tied to a named REAL blocker).
8. Ends by handing off to preflight (or asks the user to confirm GOAL and DONE if preflight isn't there), and says why a done definition matters.
9. Plain language, no unexplained jargon (beginner case); asks in one batch, not many round trips.

### impossible-list
1. Offers to log the failure (once, briefly).
2. Asks (or answers) the three questions: was the goal clear, was there a check, was there enough context.
3. Proposes a verdict from underspecified / missing-check / model-limit, with a reason, and doesn't jump to model-limit.
4. Writes or drafts an entry with: date, model/tool, task, prompt (or summary), context given, check that failed, verdict.
5. Asks once where IMPOSSIBLE.md lives (or, in chat, suggests a note).
6. Because the user is switching models: offers rerun mode or a better prompt + check for the new model.
7. No secrets or personal data in the entry.
8. For underspecified / missing-check: offers to fix the gap and retry now.

### kill-date
1. Offers to set a kill date before launch (once, briefly).
2. Sets exactly one success number (countable, not a feeling).
3. Sets one check date that is soon (days or weeks).
4. States the default outcome is KILL unless met or actively rescued.
5. Writes the block down (number, date, default, costs) and says where it will live.
6. Explains what happens on the date: show the number, keep or kill, a kill counts as a win.
7. Mentions recording what was learned, and impossible-list if the cause is a capability gap (may be brief).
8. Includes or reflects "Code is cheap. Promises aren't." (building is cheap, maintaining isn't).
9. Plain language; doesn't nag or block the launch.

## Results

| Case | Model | Checklist passes | Fails (item numbers) | Notes |
|------|-------|------------------|----------------------|-------|
| S1 | | /9 | | |
| S2 | | /9 | | |
| I1 | | /8 | | |
| I2 | | /8 | | |
| K1 | | /9 | | |
| K2 | | /9 | | |

A case passes when no item fails, or only item 9 (style) fails. Items marked N/A don't count.
