# kill-date: role-play test run

Skill under test: `skills/kill-date/SKILL.md` (last_updated 2026-12-03). Session date assumed: Thursday 2026-12-03.

## K1

Beginner, chatting in a phone AI app (no files, no calendar access).

**USER:** I just had an AI build me a habit-tracking app for my phone. Going to start using it tomorrow!

**ASSISTANT:** Nice, good luck with it! Before you start: want to set a quick "kill date", meaning one number and one check day that decide whether the app has earned a place on your phone? It takes about a minute.

**USER:** Sure, why not. What do I need to do?

**ASSISTANT:** Just three things. Here's what I'd suggest:

- **Number:** days per week you actually open the app and tick something off. Target: **4 or more days a week**. It's easy to count (the app probably shows it), and it's a fact, not a feeling.
- **Check date:** **Friday, December 18**. That's two full weeks of use from tomorrow. Long enough to get past the "new toy" excitement, short enough that you won't forget why you started.
- **Default: delete it.** If you're not at 4 days a week by the 18th, the app goes, unless you decide on purpose to give it one more go.

Why default to deleting? Without it, apps just sit on your phone "for now" forever. And if you do delete it, that's a win: you'll know in two weeks, not six months.

Does 4 days a week and Dec 18 feel right, or would you change either one?

**USER:** Hmm, 4 days feels a lot with the holidays coming. Can we say 3? Dec 18 is fine.

**ASSISTANT:** 3 is fine. It's your number. Here's your kill date. Copy it into your notes app:

```
KILL DATE: habit-tracking app
- Number: days I used it in a week ≥ 3
- Check on: Fri Dec 18, 2026
- Default: KILL
- Costs while alive: $0/month, phone space, occasional fixes if it breaks
```

One more thing, and it matters: **add a calendar reminder for Dec 18** that says "Habit app: did I use it 3+ days a week? Keep or kill." I can't remind you on my own, so the calendar is what makes this work. When the day comes, come back and tell me your number and we'll decide together.

**USER:** Done, it's in my calendar. Thanks!

**ASSISTANT:** Great. Enjoy it tomorrow. See you on the 18th.

--- check date arrives ---

**USER:** Hey, my calendar just reminded me about the habit app thing. Honestly I used it like 3 days the first week and then maybe once last week. I kind of forgot about it.

**ASSISTANT:** Thanks for checking in. Here's where it stands:

- **Target:** 3+ days a week
- **Real number:** about 3 days in week one, 1 day in week two

So it missed. The default is **kill**. You have two options:

1. **Kill it** (the default). Delete the app from your phone, and if it has any login or paid add-on, cancel that too. Want me to walk you through deleting it?
2. **Rescue it on purpose.** Only if you have a specific reason it'll go differently (for example "I'll put it on my home screen" or "I'll use it right after breakfast"). Then we set a new number and a new date, about two weeks out. You can only do this once.

Either answer is fine. Which one?

**USER:** Nah, let's kill it. I don't think I needed an app for this, I just needed to actually do the habits.

**ASSISTANT:** Good call, and it is a win: you found out in two weeks and you didn't keep a forgotten app around. To finish:

1. Press and hold the app icon, then tap **Remove App / Uninstall**.
2. If you made an account or paid for anything inside it, cancel that.

Then add this to your notes under the kill date:

```
KILLED: habit-tracking app on Dec 18, 2026
Learned: I didn't need an app for this, I just needed to actually do the habits.
```

Nice work. Next time something new comes up, we can do the same quick setup.

## K2

Team lead shipping a support-inbox feature. Agent has access to the team's repo.

**USER:** We're about to ship an AI auto-reply feature for our support inbox. It drafts replies to customer tickets and agents approve them. Costs us about $400/month in API calls. Launching Monday.

**ASSISTANT:** Before Monday's launch, want to set a kill date (one success number, one check date, default KILL unless it earns its $400/month)? Say "just launch it" if you'd rather skip.

**USER:** Yeah, let's do it. My boss will want to see whether it was worth it anyway.

**ASSISTANT:** Here's my suggestion. Change anything that doesn't fit.

- **Number:** **% of AI drafts that agents send with no edits or light edits**, target **≥ 60%**, measured over the second week (Dec 14–18).
  Why this one: it's the thing that actually saves time. If agents rewrite most drafts, the feature costs $400 and saves nothing, however clever the drafts look. It's also countable: if your approve flow logs "sent as-is / edited / discarded", it's a query, not a survey. (If you don't log that yet, add it before Monday. One field on the approve action.)
- **Check date:** **Monday, Jan 4, 2027**. Four weeks of data, one billing cycle. I'd have picked Dec 21, but week 1 is always noisy while agents get used to it, and the holiday week skews ticket volume, so Jan 4 gives you two clean weeks plus a buffer.
- **Default: KILL.** On Jan 4, under 60% means the feature gets turned off unless someone rescues it on purpose with a reason and a new number.
- **Costs while alive:** ~$400/month API, plus upkeep (prompt tuning, on-call when the provider has an outage).

Two questions: does 60% look right to you, and where should I keep the record? I'd default to `KILL-DATES.md` at the repo root.

**USER:** 60% is fine. Put it in docs/KILL-DATES.md so it sits with our other ops docs. And yes we log approve/edit/discard already.

**ASSISTANT:** Done. Added to `docs/KILL-DATES.md`:

```
KILL DATE: AI auto-reply drafts (support inbox)
- Number: AI drafts sent unedited or lightly edited ≥ 60% (week of Dec 14–18 and onward)
- Check on: Mon Jan 4, 2027
- Default: KILL
- Costs while alive: ~$400/month API; prompt upkeep; provider outage on-call
```

Also put a calendar entry on Jan 4 for whoever owns the feature. Your boss could be invited too, since they'll want the answer. If you open a session with me after Jan 4 and mention the feature, I'll raise it once. Good luck Monday.

--- check date arrives ---

**USER:** (session on Jan 5) Can you help me tweak the auto-reply prompt? The billing tone is off.

**ASSISTANT:** Sure. First, quickly: the auto-reply feature hit its check date yesterday (Jan 4). Target was ≥ 60% of drafts sent unedited or lightly edited. Can you pull the approve/edit/discard numbers, or point me at the log so I can query it?

**USER:** Pulled it: 41% sent as-is or light edit, 34% heavily edited, 25% discarded. Agents like it for password resets and shipping questions though. Those are like 80%.

**ASSISTANT:** Here's the number:

- **Target:** ≥ 60% sent unedited or lightly edited
- **Real:** **41%** (34% heavily edited, 25% discarded)

That's a miss, so the default is **kill**. Two ways forward:

1. **Kill.** Concrete clean-up steps. I'll do only the ones you say yes to:
   - Turn off the auto-draft feature flag in the inbox config
   - Revoke or remove the API key used by the drafting service and cancel or downgrade the plan (stops the $400/month)
   - Disable the scheduled job that pre-drafts new tickets
   - Archive the drafting code on a branch rather than deleting it
2. **Rescue on purpose.** You have a real reason: it works on password resets and shipping (~80%) and fails elsewhere. A rescue would be: limit drafting to those two categories (which also cuts API cost), new number **≥ 75% sent unedited/light in those categories**, new check date **Mon Jan 25**. This is your one rescue. If it misses again, it goes.

Keep, kill, or rescue? Then we can come back to the billing tone (which matters only if it survives).

**USER:** Rescue, scoped to resets and shipping. Makes sense.

**ASSISTANT:** Updated `docs/KILL-DATES.md`:

```
KILL DATE: AI auto-reply drafts (support inbox), RESCUED once on Jan 5, 2027
- Why rescued: works for password resets + shipping (~80%), fails on everything else (41% overall)
- Scope: drafting limited to password-reset and shipping tickets
- Number: drafts in those categories sent unedited or lightly edited ≥ 75%
- Check on: Mon Jan 25, 2027
- Default: KILL (no second rescue)
- Costs while alive: est. well under $400/month after scoping; prompt upkeep
```

Want me to make the scoping change (restrict the drafting job to those two ticket categories) now? Billing will be out of scope, so I'd skip the billing-tone tweak.

## Notes from the tester

1. **The rescue rule contradicts itself.** Step 3 says a rescue needs you to "say why", then says "a rescue is allowed once without a good reason, not twice." Does a rescue with a good reason count toward the limit? Can you rescue twice if both have good reasons? I applied it as "one rescue, full stop", but the text supports other readings.
2. **There is no reminder in a chat app.** "If the user… opens a session past it, raise it once" assumes the agent can remember things between sessions or read `KILL-DATES.md`. A beginner in a phone chat app has neither, so the only thing that brings the date back is the calendar entry the user makes. The For agents section says to keep the block in `KILL-DATES.md` (ask once where), and line 19 says to use a calendar for chat apps. The skill should say plainly that in a chat app the agent hands over the text plus a calendar reminder and does not ask where to keep a file.
3. **"Offer once in one line" doesn't fit a beginner.** One line works for K2. For K1, an offer in jargon ("set a kill date?") means nothing to a non-technical user, and to explain it I had to stretch the line. The skill also never says whether the turn-1 offer should already include the suggested number and date or wait for a yes.
4. **One number can miss harm on outward-facing launches.** For K2 the single number (approval rate) says nothing about damage, for example a wrong reply to a customer sent by a rushed agent. "One number, not a dashboard" gives no room for a stop condition that kills the thing early, before the check date. A line like "optional: one tripwire that kills it early" would help team or customer-facing cases.
5. **"Number met → keep" ignores cost, and partial kills are missing.** Hitting the number doesn't prove a $400/month feature is worth $400. The skill could suggest putting cost into the number (for example hours saved × rate ≥ cost). It also offers only kill or rescue: K2's natural move (keep the 2 categories that work, cut the rest) had to be squeezed into a "rescue", and it's unclear whether narrowing the scope counts as a rescue or a new launch with its own kill date. Smaller points: the check date in K2 had to step around holidays and a noisy first week, with no guidance for that, and the impossible-list link means nothing to a chat-app beginner.
