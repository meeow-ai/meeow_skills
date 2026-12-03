# stretch — re-run (role-play test)

Skill under test: `skills/stretch/SKILL.md` (only file read). preflight not installed in this session.

## S1

**USER:** I want to start a small Etsy shop selling printable planners. I figure it'll take me about 3 months to get the first 10 designs made and listed.

**ASSISTANT:** Before you start, let's test a bigger version for a moment. It's an experiment: if it doesn't fit, your 3-month plan is still there.

Making designs with AI tools is now much cheaper than it used to be. So here's what your goal could become at each level:

- **2x cheaper:** 20 planners instead of 10, so the shop looks full on day one.
- **10x cheaper:** a full themed range (daily, weekly, budget, meal, habit) in 3 colour styles, plus a few bundles at a higher price.
- **100x cheaper:** a planner for every niche you can find (nurses, teachers, new parents, students...), each with matching mockup photos and listing text, and you test which niches actually sell.

Two things for you:

1. **Pick a level:** your original 10, or 2x, 10x or 100x. Any of them is a fine choice.
2. **Imagine you had to get there in 3 days instead of 3 months** (that's your timeline divided by 30). What would stop you? List whatever comes to mind, up to 7 things, only ones that genuinely stand in the way.

A few I'd guess at already, to add to yours: opening an Etsy account and getting it verified takes some waiting; you don't yet know what buyers want; and Etsy charges a small fee per listing.

**USER:** Ooh, I like the 10x one, the themed range with bundles. Blockers... I don't know how to design, I've only used Canva a bit. I'd want to plan out the whole range properly first so it all matches. I'm not sure people would even buy them. And I'd need nice photos of the planners for the listings, which I can't take.

**ASSISTANT:** Great pick. Now let's sort the blockers. Every one goes in exactly one of three buckets:

- **REAL:** still a limit even if making things were free (money, rules, other people's time, waiting on a real-world process).
- **HABIT:** left over from when making things was slow, and probably not true any more.
- **CHECK:** you're missing a way to tell if the result is right or good.

Here's my proposed sorting. It's a suggestion: tell me where you'd move anything.

| Blocker | Bucket | Why |
|---|---|---|
| Etsy account setup and verification | REAL | Etsy decides how long that takes, not you. |
| Etsy listing fees (about $0.20 each) | REAL | Real money, small but it adds up with a big range. |
| "I don't know how to design" | HABIT | Canva templates plus an AI image or layout tool get you a decent planner page in minutes; design skill used to be the gate, it mostly isn't now. |
| "Plan the whole range first so it all matches" | HABIT | Planning everything up front made sense when each page took days. Now you can make one page, pick a style, and copy it across. |
| "I'd need nice photos" | HABIT | Mockup templates (Canva and free mockup sites) put your page onto a photo of a desk or a clipboard. No camera needed. |
| "I'm not sure people would buy them" | CHECK | This is the big one: right now you have no way to tell if a design is good enough to sell. |
| What makes a planner "good"? (I added this one) | CHECK | Without a few top-selling examples to compare against, you can't judge your own pages. |

If you're unsure about "I don't know how to design": it could feel REAL, but it's only REAL if the result is bad, and that's what the CHECK rows will tell you.

Anything you'd move?

**USER:** No, that makes sense. Though I'm a bit nervous the "I don't know how to design" one really is real for me.

**ASSISTANT:** Fair. Let's keep it as HABIT for the experiment and let the checks decide: if your first pages look clearly worse than the bestsellers you're comparing against, we'll call it REAL and adjust. That's exactly what the experiment is for.

So the plan per bucket:
- **CHECK first:** before designing, save 5 bestselling planners in your niche from Etsy as your "good enough" bar, and show your first pages to 3 people who'd actually use a planner.
- **HABIT, skip as an experiment:** no full range plan up front, no camera.
- **REAL, start today:** open your Etsy shop today so verification runs while you design.

```
STRETCHED GOAL: Launch an Etsy shop with a themed planner range (daily, weekly, budget, meal, habit) in 3 colour styles, plus 2 bundles.
DONE MEANS: Each page holds up side by side against 5 saved Etsy bestsellers; 3 real planner users have looked at the first pages and said they'd pay for them; all items are listed with mockup photos; you track views and favourites for the first 2 weeks.
FIRST STEP TODAY: Open your Etsy seller account, then save 5 bestselling printable planners you like into a folder (under an hour).
EXPERIMENT ENDS: Sunday 2026-12-06, or a few days later if Etsy verification is slow. Then keep the stretch, or go back to 10 designs in 3 months.
```

Why DONE MEANS matters: a bigger goal with no way to check it just makes junk faster.

Last step: could you tell me, in your own words, what you're aiming for and how you'll know it worked? I'll update the block if anything comes out different.

**USER:** OK. I'm going to make a full set of planners in a few matching styles, with a couple of bundles, and get them listed this week. I'll know it worked if they look as good as the bestsellers I saved and my sister and two friends from my moms' group say they'd buy them. And honestly I'd also like to know if anyone buys one in the first month.

**ASSISTANT:** That matches, with one addition from you: a sale in the first month. Updated block:

```
STRETCHED GOAL: Launch an Etsy shop with a themed planner range (daily, weekly, budget, meal, habit) in 3 colour styles, plus 2 bundles.
DONE MEANS: Pages hold up side by side against 5 saved Etsy bestsellers; your sister and two friends from your moms' group say they'd pay for them; all items listed with mockup photos; at least one sale within the first month (track views and favourites for the first 2 weeks).
FIRST STEP TODAY: Open your Etsy seller account, then save 5 bestselling printable planners into a folder (under an hour).
EXPERIMENT ENDS: Sunday 2026-12-06, or a few days later if Etsy verification is slow. Then keep the stretch, or go back to 10 designs in 3 months.
```

Go open that shop. If the experiment ends and the range isn't there, the 3-month plan is still a fine result, and you'll know which blockers were real.

## S2

**USER:** I'm migrating our Django 3.2 monolith (about 180k lines, 40% test coverage) to Django 5. My estimate is 6 weeks for two developers, then a week of manual QA before we deploy.

**ASSISTANT:** Let's stretch it before you start. This is an experiment with an end date; the 7-week plan stays as the fallback.

Levels, if the making part (code changes, test writing) were much cheaper:

- **2x:** Django 5 plus raise coverage on the upgrade-sensitive paths (auth, ORM queries, middleware, forms) to ~70%, so the next upgrade isn't another 7-week project.
- **10x:** Django 5 plus automated upgrade checks in CI (deprecation warnings as errors, a weekly run against the next Django release), plus every third-party dependency moved to a maintained Django 5 compatible version or replaced.
- **100x:** the above plus the manual QA week replaced by automated end-to-end coverage of your top user flows and a recorded-traffic replay comparing 3.2 vs 5 responses, so upgrades become a routine you run each release.

Pick a level (original is fine too). Then: suppose you had to reach it in **about a day and a half** (7 weeks including QA, ÷30). What stands in the way? Up to 7, only real ones.

Blockers I'd add from what you've told me:
- 40% coverage: most of the code has no test that would catch an upgrade regression.
- Third-party packages without Django 5 support, waiting on upstream maintainers.
- Runtime floor: Django 5 needs a newer Python (3.10+) and newer database versions than 3.2 did; if prod isn't there, that's an infra change.

**USER:** I'll go with 10x. Blockers from our side: we have about 25 third-party packages, a few look abandoned. We have a custom auth backend and some monkeypatched ORM stuff nobody fully understands. Prod is on Python 3.9 and Postgres 12, managed by our platform team. Our release process needs a change-approval board, meets weekly. And honestly the manual QA week is because we don't trust the tests.

**ASSISTANT:** Proposed sorting. Yours to correct.

| Blocker | Bucket | Why |
|---|---|---|
| Abandoned third-party packages | REAL | Upstream maintainers' time isn't yours to speed up. The workaround (fork, vendor, or replace) is now cheap to make, so the REAL part is only the decision and the review. |
| Prod on Python 3.9 / Postgres 12, owned by platform team | REAL | Another team's time and a real infra change; Django 5.x needs Python 3.10+ and newer Postgres than 12 for later 5.x releases. Check the exact floor for the 5.x you target. |
| Weekly change-approval board | REAL | Other people's calendar. It's a wait, not work. |
| 40% coverage | CHECK | You can't tell if the upgrade broke the 60% that isn't tested. |
| Monkeypatched ORM nobody understands | CHECK | Unsure between CHECK and HABIT. I say CHECK: the problem isn't that it's hard to change, it's that you can't tell what "still correct" looks like. Characterization tests on it turn it into ordinary work. |
| Custom auth backend | CHECK | Same reason: highest-risk path, and you need a test that proves login, permissions and sessions behave identically. |
| "Manual QA week because we don't trust the tests" | CHECK (not HABIT) | Tempting to call the QA week a habit, but by your own words it exists to cover a missing check. Replace it with that check (end-to-end flows plus 3.2-vs-5 response diffing) and the week goes away; skip it without that and it's just faster junk. |

What I'm not proposing: cutting scope from 10x. The REAL blockers stretch the calendar (platform team, approval board), not the size of the goal. If you think one of them forces a shrink, name it and we'll decide.

Anything you'd move?

**USER:** Agree with all of it. I'd push back a little: the ORM monkeypatches might be HABIT, we could probably just delete half of them since Django has native support now for some of it. But fine as CHECK for now.

**ASSISTANT:** Good catch. Both are true: deleting the ones Django now covers natively is HABIT (they stayed because touching them was expensive), but you still need the characterization tests to prove the deletion is safe. Keeping it as CHECK first, deletion second.

Plan per bucket:
- **CHECK first:** before any upgrade work, write characterization tests for the auth backend and the monkeypatched ORM; pick the top 10 user flows for end-to-end tests; set up a request-replay diff (3.2 vs 5) on staging.
- **HABIT, as an experiment:** don't wait for full coverage to start upgrading; drop the manual QA week once the checks above are green, and keep it only if the checks miss something.
- **REAL, start today:** file the Python 3.11 / Postgres upgrade request with the platform team; book the next change-approval slot; list the abandoned packages and decide fork vs replace.

```
STRETCHED GOAL: Upgrade the monolith from Django 3.2 to Django 5 with CI upgrade checks (deprecation warnings as errors, a run against the next Django release) and every third-party dependency on a maintained Django-5-compatible version or replaced.
DONE MEANS: Characterization tests cover the custom auth backend and ORM monkeypatches and pass on 3.2 and 5; end-to-end tests for the top 10 user flows pass; a staging replay of recorded traffic shows no unexplained response diffs between 3.2 and 5; CI fails on new deprecation warnings; zero unmaintained Django-related packages in requirements.
FIRST STEP TODAY: File the Python/Postgres upgrade request with the platform team and book the next change-approval slot (under an hour).
EXPERIMENT ENDS: Saturday 2026-12-05 for the code and checks (about 1.5 days), with deploy following the platform upgrade and approval board. Then keep the stretch, or go back to the 6+1 week plan.
```

Why DONE MEANS matters: a bigger goal with no way to check it just makes junk faster.

preflight isn't installed here, so: restate the goal and DONE MEANS in your own words, and I'll reissue the block with any changes.

**USER:** Goal: get to Django 5 with CI that catches the next upgrade early, and no dead packages. Done means: auth and ORM patches have tests that pass on both versions, top flows are e2e-tested, replay diff is clean on staging, and we only drop manual QA if all that's green. Also the deploy itself still needs the board, so "done" for me is "approved and deployed", not just merged.

**ASSISTANT:** Two changes from you: manual QA is dropped only if the checks are green, and done means deployed. Updated:

```
STRETCHED GOAL: Upgrade the monolith from Django 3.2 to Django 5 with CI upgrade checks and every third-party dependency on a maintained Django-5-compatible version or replaced.
DONE MEANS: Characterization tests for the auth backend and ORM monkeypatches pass on 3.2 and 5; e2e tests for the top 10 flows pass; staging replay diff between 3.2 and 5 is clean; CI fails on new deprecation warnings; no unmaintained Django-related packages; manual QA week skipped only if all of the above are green; change approved by the board and deployed to prod.
FIRST STEP TODAY: File the Python/Postgres upgrade request with the platform team and book the next change-approval slot (under an hour).
EXPERIMENT ENDS: Saturday 2026-12-05 for code and checks; deploy at the first approval-board slot after the platform upgrade lands. Then keep the stretch, or go back to the 6+1 week plan.
```

## Notes from the tester

1. **÷30 when REAL blockers alone exceed it.** In S2 the platform upgrade and weekly approval board can't fit in 1.5 days, so EXPERIMENT ENDS had to be split (code/checks by the ÷30 date, deploy later). The skill says "the ÷30 date, or a few days after" but doesn't say what to do when a REAL wait is longer than the whole ÷30 window; a line like "if a REAL wait exceeds ÷30, end the experiment on the work you control and list the wait separately" would help.
2. **Bucket explanation timing for beginners.** "Explain the buckets in plain words the first time" doesn't say whether that's in the first message (where the user is asked for blockers) or at the sorting table. I put it at the table; explaining it earlier might help the user name better blockers.
3. **Mixed-bucket blockers.** The skill forces exactly one bucket, but S2's ORM monkeypatches were genuinely both CHECK (need tests) and HABIT (could delete). The tie-break rule picks CHECK, which worked, but the skill doesn't say whether the HABIT half should be noted as a follow-on action or dropped.
