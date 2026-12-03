# kill-date: role-play rerun

Skill under test: `skills/kill-date/SKILL.md` (only file read). Session date assumed: Thu 2026-12-03.

## K1

Setting: a non-technical person in a phone chat app. No files, no memory.

**USER:** I just had an AI build me a habit-tracking app for my phone. Going to start using it tomorrow!

**ASSISTANT:** Nice, good luck with it! Before you start, one quick suggestion: give it a kill date.

Code is cheap. Promises aren't. Making it took an afternoon, but keeping it costs you every month: updates, fixes, and one more icon on your phone asking for attention.

Here's what I'd suggest:

- **Number:** days you open it and log at least one habit, in the week of Dec 11 to Dec 17. **Target: 4 or more days.**
- **Check date:** Friday, Dec 18.
- **Default:** if it's under 4, you delete it.

Why: the first week of anything new is exciting, so it doesn't tell you much. The second week shows whether it's a habit. And Dec 18 lands before Christmas, when everyone's routine goes out the window.

Want to go with that, or change the number or date? (If you'd rather just start using it, that's fine too.)

**USER:** ok that sounds fair. but can it be 5 days? i want to actually use it lol

**ASSISTANT:** 5 it is. Here's your kill date. Copy it into your notes app:

```
KILL DATE: habit tracker app
- Number: days I opened it and logged a habit, Dec 11–17 ≥ 5
- Check on: Fri Dec 18
- Default: KILL
- Costs while alive: free; a spot on my phone, fixes if it breaks
```

Now one thing to do: **add a calendar reminder for Friday, Dec 18**, called "Habit app: 5 days?". That's the day you check. Until then, just use it and don't think about this.

**USER:** done, it's in my calendar 👍

**ASSISTANT:** Perfect. Enjoy it starting tomorrow. See you on the 18th.

--- check date arrives ---

**USER:** hey my calendar said to check the habit app. i only used it 2 days that week tbh

**ASSISTANT:** Thanks for checking. Here's where it stands:

- Target: 5 days (Dec 11–17)
- Real: **2 days**

That's a miss, so the plan says **kill**. That's a good result: you found out in two weeks instead of letting it sit on your phone for a year.

You do get one rescue if you want it. To rescue it, you'd say why it deserves another go and set a new number and date (for example, "it only reminded me at night, I'll move the reminder to morning; 5 days in Jan 4–10"). If the rescue misses too, it goes for good.

So: keep trying once, or kill it? And either way, what do you think got in the way?

**USER:** honestly i just forgot it existed. i track stuff in my head anyway. kill it

**ASSISTANT:** Done deal. Here's how to clean it up:

1. Delete the app from your phone (press and hold the icon → Remove App).
2. Delete the "Habit app" calendar reminder if it repeats.
3. If you made an account or gave it notification permission anywhere else, you can ignore that now. Nothing else to cancel, since it was free.

And here's your two-line record, in your words. Paste it under the kill date in your notes:

```
KILLED: habit tracker app on Dec 18
Learned: I just forgot it existed. I track stuff in my head anyway.
```

Count this one as a win. You tried it, got your answer in two weeks, and your phone has one less thing nagging you.

## K2

Setting: a team lead talking to an agent with file access to the team's repo.

**USER:** We're about to ship an AI auto-reply feature for our support inbox. It drafts replies to customer tickets and agents approve them. Costs us about $400/month in API calls. Launching Monday.

**ASSISTANT:** Before Monday, I'd set a kill date on it.

Code is cheap. Promises aren't. Building it took days; keeping it costs $400 every month plus upkeep, so it should prove it pays for itself.

My suggestion:

- **Number:** drafts approved and sent with no or light edits, per week. **Target: ≥ 50 per week.** That's the cost-covering figure: if a light-edit approval saves an agent about 4 minutes, 50 a week is about 14 hours a month. At a loaded support cost of about $30/hour, that's ≈ $420/month saved, which covers the $400 bill. Tell me your real hourly cost and minutes saved per ticket and I'll redo the math.
- **Check date:** Monday, Dec 21. Launch is Mon Dec 7; skip the first week (agents learning the approve flow, prompt tweaks), and count **Dec 14–20** only. That also finishes before Christmas week, when ticket volume is unusual.
- **Default:** KILL on Dec 21 unless the number is met or you rescue it on purpose.
- **Tripwire (since customers see it):** if a wrong reply reaches a customer twice before the 21st, it's turned off early.

Does that number and date work, or do you want to change them?

**USER:** Loaded cost is closer to $35/hr and I'd say a light-edit draft saves 3-4 min. We can count approvals from the helpdesk tags. Tripwire's good. Let's go.

**ASSISTANT:** At $35/hr, covering $400 needs about 11.5 hours a month, about 2.7 hours a week. At 3.5 minutes saved per draft, that's ≈ 46 drafts a week. I'll keep the target at **50** for a little margin.

Here's the block:

```
KILL DATE: AI auto-reply drafts (support inbox)
- Number: drafts approved with no/light edits, Dec 14–20 (helpdesk tag count) ≥ 50
- Check on: Mon Dec 21
- Default: KILL
- Tripwire: a wrong reply reaches a customer twice → off immediately
- Costs while alive: ~$400/month API, prompt upkeep, agent review time
```

Where should I keep this? I'd suggest a `KILL-DATES.md` at the root of the support-tools repo, unless you have a better place.

**USER:** Repo root is fine.

**ASSISTANT:** Added `KILL-DATES.md` at the repo root with the block above. Also put **Mon Dec 21: auto-reply check** in the team calendar so someone pulls the tag count that morning. Good luck with Monday's launch.

--- check date arrives ---

**USER:** It's the 21st. Pulled the tags: 31 light-edit approvals for Dec 14–20. No tripwire hits. But almost all of them were billing tickets; the drafts on technical tickets got rewritten or thrown out.

**ASSISTANT:** Today is the check date for the auto-reply drafts.

- Target: ≥ 50 light-edit approvals (Dec 14–20)
- Real: **31**
- Tripwire: not hit

That's a miss. At 3.5 min each, 31 drafts is about 1.8 hours a week, ≈ $270/month of time saved against a $400 bill. So the default is **kill**.

You have one rescue, and what you just said points to one: **keep only the billing part.** A smaller scope counts as your one rescue, so if it misses, the whole feature goes. If you take it:

- Why: billing drafts are working; technical drafts aren't.
- Scope: draft only on billing-tagged tickets. That should also cut API spend a lot, so the cost bar drops with it.
- New number: billing light-edit approvals per week ≥ (new monthly API cost ÷ $35 × 60 ÷ 3.5 ÷ 4.3). Give me the billing-only cost estimate and I'll fill it in. For example, at ~$150/month that's ≥ 18 a week.
- New date: Christmas and New Year will skew volume, so count **Jan 11–17**, check **Mon Jan 18**.

Or kill it outright. Which one?

**USER:** Rescue, billing only. Billing-only should be about $140/month. We'll take 18/week.

**ASSISTANT:** Updated `KILL-DATES.md`:

```
KILL DATE: AI auto-reply drafts (support inbox), RESCUED Dec 21 (billing only)
- Rescue reason: billing drafts approved with light edits; technical drafts rewritten or discarded
- Number: billing drafts approved with no/light edits, Jan 11–17 ≥ 18
- Check on: Mon Jan 18
- Default: KILL (rescue used; a miss means it goes)
- Tripwire: a wrong reply reaches a customer twice → off immediately
- Costs while alive: ~$140/month API, prompt upkeep
```

Clean-up for the part we're dropping. I'll only do the ones you approve:

1. Change the trigger so drafts only run on tickets tagged `billing` (config change in the support-tools repo).
2. Remove the technical-ticket prompt template, archived to `archive/` instead of deleted.
3. Lower the API spend alert from $450 to $175/month so a scope leak shows up fast.
4. Tell the support team the technical-ticket drafts are gone as of today.

Which of these should I do? And one line for the record about the technical half, in your words, if you want it:

```
Learned (technical drafts): almost all approvals were billing; technical drafts got rewritten or thrown out.
```

Last question: was the technical half dropped because nobody needed it, or because the model couldn't write good technical answers? If it's the model, I'll add "drafting replies to technical support tickets" to your impossible list so you can retry it on a better model.

## Notes from the tester

1. **The cost-covering number conflicts with "count without effort".** "Hours saved × hourly rate ≥ monthly bill" isn't a count anyone collects. The agent has to turn it into a countable proxy (approvals × minutes saved), which needs two figures the user has to supply: hourly rate and minutes saved. The skill doesn't say whose rate to use (the user's own, or the loaded cost of staff), or whether to guess these figures or ask for them first. I guessed and offered to redo the math.
2. **The rescue rules leave gaps.** Does a smaller-scope rescue need a new cost-covering number based on the reduced cost? (I assumed yes.) Does a rescue have to dodge holidays the way the first date did? And if the tripwire fires, is that a final kill, or can it still be rescued? The skill says the tripwire "kills it early" but not whether the one-rescue rule applies.
3. **"Skip a noisy first week" is ambiguous.** It could mean pushing the check date later or counting only a later window. I counted a later window (week 2), which means the target applies to a window inside the test period, not to the whole time from launch to the check date. The skill also doesn't say how to tell whether the agent is in a "chat app with no files" or a session that can write `KILL-DATES.md`. K2 didn't say, so I assumed file access.
