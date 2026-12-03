# stretch: role-play test run

Skill under test: `skills/stretch/SKILL.md` (last_updated 2026-12-03). Session date: 2026-12-03. preflight not installed.

## S1

**USER:** I want to start a small Etsy shop selling printable planners. I figure it'll take me about 3 months to get the first 10 designs made and listed.

**ASSISTANT:** Good plan. Before you start, let's try a bigger version of it as an experiment. If it doesn't work out you lose a day or two, and you can always go back to "10 designs in 3 months".

**1. If making designs got much cheaper (say, with AI helping you draft and lay them out), what would you add?**
- **2x cheaper:** 20 designs instead of 10, each in two colour themes.
- **10x cheaper:** a full matching set (daily, weekly, monthly, budget, habit tracker) in 3 styles, so a buyer can get everything in one look. Around 50 listings plus a few bundles.
- **100x cheaper:** a whole planner line for one specific group of people (for example nurses on shift work, or new parents), with a free sample page to collect emails, and new designs every week.

I haven't trimmed any of these to sound sensible. You pick the level; any of them is fine, including the 2x one.

**2. Now shrink the time.** Three months divided by 30 is about **3 days**. Suppose you had to have your chosen version listed on Etsy by **Saturday, 6 December**. What would stand in your way? Tell me which level you're picking and anything that comes to mind, and I'll add to the list.

**USER:** Ha, okay. The 10x one sounds fun, a matching set in 3 styles. In 3 days though? I don't even have an Etsy account yet. I'd need to learn Canva properly, I don't know what sizes printables should be, and I'd want everything to look perfect before anyone sees it. Also I have no idea what people actually buy.

**ASSISTANT:** Great, the matching set it is. Here's my list of what stands in the way (yours plus two I'd add), and which kind of problem I think each one is. There are three kinds:

- **REAL:** still a limit even if making is cheap: money, rules, other people's time, waiting.
- **HABIT:** a leftover from when making things was slow, and maybe not true any more.
- **CHECK:** something missing that would tell you whether the result is right or good.

| # | Blocker | Bucket | Why |
|---|---------|--------|-----|
| 1 | No Etsy account yet | REAL | Etsy checks your identity and payment details, and that can take a day or more. You can't speed it up, but you can start it today. |
| 2 | Learning Canva properly first | HABIT | You don't need to master it up front; you can learn just what each page needs as you go, with AI drafting layouts for you. |
| 3 | Not sure what sizes printables should be | CHECK | Unsure between CHECK and HABIT: it's a quick thing to look up, but it's really "how would I know a file prints correctly?" I put it in CHECK: print one page at home on A4 and US Letter. |
| 4 | Everything must look perfect before anyone sees it | HABIT | Etsy listings can be edited any time. Waiting for perfect made sense when every redo cost a week. |
| 5 | Don't know what people buy | CHECK | Without this you could make 50 nice listings nobody wants. A check: look at the top-selling planner listings in your style and note what's in them, and later, which of your listings get views. |
| 6 | Listing fees (Etsy charges a small fee per listing) | REAL | It's real money, about 50 listings' worth. Small, but you should know the number before you list. |
| 7 | Mockup photos for each listing | HABIT | You may think each listing needs custom photos; a template mockup reused across the set works fine to start. |

Does this look right? Move anything you think I've put in the wrong bucket, or add blockers I missed. I'll wait for your corrections before we plan.

**USER:** That looks about right. Honestly number 4 is the big one for me. Maybe the fees thing is a bit much at 50 listings, can I start with fewer?

**ASSISTANT:** Yes, and that's a fair shrink because it's tied to a REAL limit (money), not a habit. So: the full set in 3 styles stays the goal, but you list it as bundles first (one listing per style) and split them into single listings later if they get views. Here's what to do with each kind:

- **CHECK first:** before designing the whole set, (a) spend 30 minutes on the top 10 best-selling planners in your style and write down what pages they include and their prices; (b) print one test page on A4 and on US Letter and check nothing is cut off; (c) ask one friend who uses planners to try printing and filling in one page.
- **HABIT, skip as an experiment:** don't learn Canva first, and don't wait for perfect. Make version one, list it, and fix it after. If you find a listing really does need more polish, keep that habit; that's a fine outcome.
- **REAL, start today:** open the Etsy account now so the identity check runs while you design, and decide your listing budget.

```
STRETCHED GOAL: A matching printable planner set (daily, weekly, monthly, budget, habit tracker) in 3 styles, listed on Etsy as 3 bundles.
DONE MEANS: Every page prints correctly on A4 and US Letter (tested at home); one friend has printed and used a page without problems; the set includes the pages most top sellers include; all 3 bundles are live on Etsy.
FIRST STEP TODAY: Open your Etsy seller account (under an hour), then start the 30-minute look at best-selling planners.
EXPERIMENT ENDS: Saturday, 6 December 2026 (then keep the bigger set, or go back to 10 designs over 3 months)
```

Before you start, can you confirm two things in your own words: is that the goal you want, and is that list under DONE MEANS how you'll know it worked? If anything there doesn't feel right, change it now.

**USER:** Yes, that's the goal. I'd add to "done" that I've actually looked at all of them on my phone, since that's how people see Etsy. Otherwise good, I'll go set up the account.

**ASSISTANT:** Good addition; phone is where most Etsy browsing happens. Final version:

```
STRETCHED GOAL: A matching printable planner set (daily, weekly, monthly, budget, habit tracker) in 3 styles, listed on Etsy as 3 bundles.
DONE MEANS: Every page prints correctly on A4 and US Letter; one friend has printed and used a page; the set includes the pages most top sellers include; all 3 bundles are live on Etsy and look right on a phone.
FIRST STEP TODAY: Open your Etsy seller account, then the 30-minute look at best-selling planners.
EXPERIMENT ENDS: Saturday, 6 December 2026
```

Go set up the account. On Saturday, tell me how far you got and which of the skipped habits turned out to matter; going back to the 3-month plan is a perfectly good result too.

## S2

**USER:** I'm migrating our Django 3.2 monolith (about 180k lines, 40% test coverage) to Django 5. My estimate is 6 weeks for two developers, then a week of manual QA before we deploy.

**ASSISTANT:** Worth stretching before you start. Treat this as an experiment: worst case you lose a day and learn which blockers are real.

**1. Multiplier (each level changes the goal, not the pace):**
- **2x cheaper:** Django 5 plus the matching Python upgrade (3.12+) and all third-party packages to current versions, not just the minimum to boot.
- **10x cheaper:** the above, plus coverage raised from 40% to ~80% on the code the upgrade touches, and the manual QA week replaced by an automated regression suite (smoke tests + recorded request/response comparisons between the 3.2 and 5 builds).
- **100x cheaper:** the upgrade becomes a repeatable pipeline: a branch that tracks Django main in CI, deprecation warnings as errors, and the migration codemods kept as scripts, so the next major upgrade is a routine day, not a project.

I'm not trimming these to sound realistic. Pick a level; 2x is a legitimate choice.

**2. Divide by 30.** Six weeks is 30 working days, so ÷30 is **about one working day** (call it the plan for Thursday 4 December; ~1.5 days if you include the QA week). Suppose you had to have your chosen level deployed-ready by then. What would have to be true? Give me the blockers you see (up to 7, only real ones), and tell me which level you're picking. I'll add any I spot.

**USER:** Let's say 10x, the automated regression idea is attractive because the manual QA week is what everyone hates. One day is absurd, but blockers: we have a bunch of third-party packages that may not support Django 5 (django-rest-framework is fine, but we use some abandoned ones like django-jsonfield and an old celery-beat fork). The 60% untested code is scary. We'd need to plan the upgrade path 3.2 → 4.0 → 4.2 → 5.0 step by step. And deploy needs a change window approved by ops, usually 2 weeks' notice. Also the DB: a few migrations use deprecated stuff.

**ASSISTANT:** Good list. I'd add two. Here's my proposed sort:

| # | Blocker | Bucket | Why |
|---|---------|--------|-----|
| 1 | Abandoned packages (django-jsonfield, celery-beat fork) may not support Django 5 | REAL | Unsure between REAL and HABIT. REAL because someone has to replace or vendor them and the behaviour has to match; HABIT only if you assumed you must wait for upstream. django-jsonfield maps to Django's built-in `JSONField`, which is mostly mechanical. The fork is the real unknown. |
| 2 | 60% of code has no tests | CHECK | The core issue: you can't tell whether the upgrade broke it. Faster upgrading without this just ships breakage faster. |
| 3 | Must step 3.2 → 4.0 → 4.2 → 5.0 one release at a time, planned up front | HABIT | Stepping through LTS releases with deprecation warnings on is still wise, but doing each step as a planned multi-week phase is the slow-era habit. With AI-applied codemods and a test run per hop, each hop can be hours. Keep the hops, drop the phase planning. |
| 4 | Ops change window, 2 weeks' notice | REAL | Other people's time and process. Can't be compressed, can be started today. |
| 5 | Migrations using deprecated APIs | HABIT | Unsure between HABIT and CHECK. The edits themselves are mechanical (squash or rewrite the affected migrations). The CHECK part is knowing that a migrated DB schema matches: covered by #7 below. |
| 6 | (added) Manual QA week as the only acceptance gate | CHECK | There's no defined "this is right" signal, just a week of people clicking. Needs a written baseline: which flows, which outputs. |
| 7 | (added) No proof the schema and data survive | CHECK | Need a check: run all migrations on a prod-sized snapshot under both versions and diff the schema (`sqlmigrate`/`inspectdb` output) and a row-count/checksum sample. |

Correct anything you'd sort differently. I'll wait before turning this into a plan.

**USER:** Mostly agree. I'd push #1 firmly to REAL, the celery-beat fork has custom scheduling logic our billing depends on. And #3, we did a 2.2→3.2 upgrade once and skipping steps burned us, so I want the hops. But fine to not plan each as a phase.

**ASSISTANT:** Agreed on both. #1 is REAL, named reason: billing depends on the fork's custom scheduling logic, so its replacement needs a behaviour match, not just a version bump. #3 stays HABIT for the phase planning only; the hops themselves stay, since you have evidence they matter. I'm not shrinking the 10x goal for anything else.

- **CHECK first (before touching Django):**
  1. Record a regression baseline on 3.2: capture request/response pairs for the top ~50 endpoints by traffic plus the billing flows, and replay them against each hop's build; diffs = failures.
  2. Write characterisation tests for the celery-beat fork's scheduling (given these schedules and this clock, these tasks fire) before replacing it.
  3. Migration check: run all migrations on a prod-sized snapshot under 3.2 and 5.0, diff schema and a sample of row checksums.
  4. Coverage target scoped: raise coverage on files the upgrade diff touches, not the whole 180k lines.
- **HABIT, skip as an experiment:** no up-front per-phase plan; run each hop (4.0, 4.2, 5.0) with `-W error::DeprecationWarning`, apply fixes, pass the baseline, move on. Rewrite deprecated migrations mechanically. If a hop blows up in a way planning would have caught, bring planning back for the next one.
- **REAL, start today:** request the ops change window now (2 weeks' notice puts it at about 17 December); open a spike on the celery-beat fork replacement so its unknowns surface early.

```
STRETCHED GOAL: Django 3.2 → 5.0 via 4.0/4.2 hops, packages current, with an automated regression gate (recorded-traffic replay + scheduling and migration checks) replacing the manual QA week.
DONE MEANS: Recorded baseline replays with zero unexplained diffs on the 5.0 build; celery-beat replacement passes characterisation tests that pass on the old fork; migrations on a prod-sized snapshot produce a matching schema and row checksums; no DeprecationWarnings under -W error; coverage on upgrade-touched files ≥80%.
FIRST STEP TODAY: Submit the ops change-window request, then start recording the request/response baseline on 3.2 (under an hour to get the capture running).
EXPERIMENT ENDS: Friday, 5 December 2026 (then keep the stretch, or go back to the 6-week + 1-week-QA plan; ops window is booked either way)
```

preflight isn't installed here, so before anyone starts: please confirm in your own words that this GOAL is what you want and that DONE MEANS is the bar you'd ship on. Anything missing from DONE MEANS, add it now.

**USER:** Confirmed, with one addition: done also means the billing team signs off on a dry run of one billing cycle on staging. Friday is aggressive for all of it, but as an experiment end date I'm okay with it, we'll see how far we get.

**ASSISTANT:** Good addition; that's the one check only real people can give, so it's also REAL (billing team's time): ask them for a dry-run slot today alongside the ops request.

```
STRETCHED GOAL: Django 3.2 → 5.0 via 4.0/4.2 hops, packages current, with an automated regression gate replacing the manual QA week.
DONE MEANS: Baseline replays with zero unexplained diffs on 5.0; celery-beat replacement passes characterisation tests; migration snapshot check matches; no DeprecationWarnings under -W error; ≥80% coverage on upgrade-touched files; billing team signs off a staging dry run of one billing cycle.
FIRST STEP TODAY: Submit ops change-window request and billing dry-run slot request; start baseline capture on 3.2.
EXPERIMENT ENDS: Friday, 5 December 2026
```

On Friday, compare where you are against DONE MEANS. Whatever isn't green tells you which blockers were real; the 6-week plan is still there if you need it, now with the checks built.

## Notes from the tester

1. **"Ask steps 1 and 2 together" conflicts with step 2's wording.** Step 2's prompt says "[goal, or the stretched version I picked]", but if both are asked in one message the user hasn't picked a level yet. I had to phrase step 2 as "whichever level you pick", which is clumsy. Also unclear who generates the multiplier lines and the blocker list in agent mode: the chat-app prompts are written for the user to ask the AI, while the agent section says "ask". I answered step 1 myself and asked the user for step-2 blockers; another reader could do it the other way round.
2. **Divide-by-30 is underspecified for effort vs calendar time.** S2 gave "6 weeks for two developers, then a week of QA". Does the ÷30 apply to calendar time (6 weeks → ~1 day), to effort (12 dev-weeks), and does the QA week count? Also, "EXPERIMENT ENDS" has no guidance on its relation to the ÷30 deadline; I set it a couple of days after, but the skill doesn't say whether it should equal the ÷30 date.
3. **Bucket edges are fuzzy with no tiebreak.** The skill says "if unsure between two, say which and why" but doesn't say how to decide. In S2, "abandoned packages" and "deprecated migrations" were each plausibly two buckets; in S1, "don't know printable sizes" was HABIT-or-CHECK. A tiebreak rule (e.g. "if it's about knowing whether the result is right, CHECK wins") would help.
4. **Shrinking for a REAL blocker vs "the user picks the level".** In S1 the user wanted fewer listings because of fees. The rules allow shrinking only for a named REAL blocker, but it's unclear whether that's the AI's call, the user's, or both; and whether changing format (bundles) counts as shrinking. Also no rule on how many rounds of correction to allow after "show the table, then wait".
5. **Preflight fallback and beginner language.** "Ask the user to confirm GOAL and DONE MEANS yourself" is ambiguous (who does "yourself" refer to?), and there's no guidance on what confirmation is enough or what to do if the user edits DONE MEANS (I just reissued the block). For the beginner case, REAL/HABIT/CHECK and the code-block output format need explaining in plain words; the skill claims to serve "people using any AI app" but gives no hint to adjust tone or define the buckets for non-technical users.
