# impossible-list: role-play test run (2026-12-03)

Skill under test: `skills/impossible-list/SKILL.md`. The tester played the assistant with the skill loaded and invented the user replies. No IMPOSSIBLE.md was written to disk; entries are shown inline.

## I1

**USER:** ChatGPT couldn't make me a weekly meal plan that actually fits my budget, the totals were always off. I give up, I'm trying Gemini instead.

**ASSISTANT:** That's annoying, especially when the whole point was the budget. Do you want to add it to your impossible list before you switch? It's a short note of things AI failed at, so you can try them again later.

**USER:** sure I guess. what do I need to do? I don't have a list or anything

**ASSISTANT:** Any note on your phone works. Call it "Impossible list". Before we write it down, here's the honest check: a lot of "AI can't do this" turns out to be "the AI wasn't told enough". Here are my three questions:

1. **Was the goal clear?** Mostly yes: a week of meals under a set budget.
2. **Could you check it?** Yes. You added up the totals and saw they were wrong. That's a real check.
3. **Did it have what it needed?** This is the one I'm unsure about. Did you give it your actual budget, how many people you're feeding, and what things cost where you shop? If it had to guess the prices, the totals were never going to match your receipts.

What did you tell it, roughly?

**USER:** I said $80 a week for me and my partner. I didn't give it any prices, I figured it would know.

**ASSISTANT:** Then my verdict is **underspecified**, not a model limit. It was guessing prices, and it probably never showed its working, so the totals drifted. Both of those can be fixed today. Does that sound right to you? If so, paste this into your note:

```
## 2026-12-03 Weekly meal plan on a budget
- Model/tool: ChatGPT (version unknown)
- Task: 7-day meal plan for 2 people, under $80/week
- Prompt: "make me a weekly meal plan for 2 for $80" (roughly)
- Context given: budget and number of people; no prices, no store, no list of foods we like
- Check that failed: added up the totals myself, and they didn't match the plan's own numbers or real prices
- Verdict: underspecified (no prices given, totals not shown item by item)
- Reruns:
```

Want to fix it now? Try this prompt in Gemini, or here:

> Make a 7-day dinner plan for 2 people. Budget: $80 total for the week, groceries only. First list every ingredient I need to buy, with a price for each, assuming [your store]. Put it in a table with a running total. If the total goes over $80, swap meals until it fits. Reuse ingredients across days.

Then check one thing: does the running total in the last row match what you get when you add the column yourself? Tell me how it goes and I'll add the result to the entry.

**USER:** ok tried it in Gemini with Aldi as the store. The table adds up to $76 and I checked it with my calculator, it's right. Some prices look a bit low but close enough.

**ASSISTANT:** Good, that's a pass on the math and a partial on the prices. Add this line under Reruns in your note:

```
- Reruns: 2026-12-03, Gemini, partial: totals now add up ($76, checked by calculator); some prices look low, check against one real receipt
```

The next step is to buy the list once and compare the receipt. If it's within a few dollars, change "partial" to "pass" and mark the entry solved. Keep the entry in the note anyway; it's your record that this works once the AI is given prices and asked to show the math.

## I2

**USER:** Claude Code failed twice to fix the race condition in our websocket reconnect logic, the flaky test still fails about 1 in 20 runs. I think this is just beyond current models. Switching to Codex to see if it does better.

**ASSISTANT:** Add this to your impossible list before you switch? It makes the Codex attempt a real comparison instead of a vibe.

**USER:** yeah fine, put it in the repo root.

**ASSISTANT:** Noted. I'll use `IMPOSSIBLE.md` in the repo root from now on. Before calling it a model limit, here's my answer to the three questions:

1. **Clear goal?** Partly. "Fix the race" never said what "fixed" means. Is it zero failures in N runs, or that a specific interleaving can no longer happen?
2. **A real check?** No, not a usable one. A test that fails 1 in 20 passes 95% of the time unfixed, so "I ran it and it passed" proves nothing. To be about 99% sure a fix works you need roughly 100 clean runs in a row, and neither attempt did that as far as I know. There is also no deterministic repro (a forced delay or ordering that makes the race happen every time).
3. **Enough context?** Unknown. Did both attempts see the server-side close/heartbeat handling and the failing test's output, or only the client reconnect module?

Proposed verdict: **missing-check**. Q1 also leans "no", which would make it underspecified, but the missing check is the bigger gap and the one to fix first. Do you agree, and what context did the two attempts have?

**USER:** Agree. It only had the client reconnect module and the test file, not the server code. And yeah we never looped the test, I just reran it a few times.

**ASSISTANT:** Appending this to `IMPOSSIBLE.md`:

```
## 2026-12-03 Websocket reconnect race (flaky test)
- Model/tool: Claude Code (2 attempts)
- Task: fix race in client websocket reconnect so the reconnect test stops flaking (~1 in 20 fails)
- Prompt: "fix the race condition in the reconnect logic, test X is flaky" (summary)
- Context given: client reconnect module + the test file; no server close/heartbeat code, no failure logs
- Check that failed: test reran by hand a few times; still failed ~1/20. No looped run, no deterministic repro
- Verdict: missing-check (also missing server-side context)
- Reruns:
```

Fix the check before anyone attempts the fix again, Codex included:

1. **Loop check:** run the test 200 times and count failures, e.g.
   `for i in $(seq 200); do npx vitest run test/reconnect.test.ts >/dev/null 2>&1 || echo FAIL; done | wc -l`
   (swap in your test runner). The baseline today should be about 10. "Fixed" = 0 out of 200.
2. **Deterministic repro (better):** add a test that forces the bad ordering, for example a socket `close` arriving while a reconnect timer is pending, using fake timers. It should fail on every run before the fix.

Give Codex the same task plus the server close/heartbeat code and the 200-run check as the definition of done. That's a fair rerun. Want me to write the deterministic repro test first? That's the most useful thing I can hand over.

**USER:** Yes write the repro, then I'll hand both to Codex.

**ASSISTANT:** *(writes `test/reconnect.race.test.ts` using fake timers to fire `close` during a pending reconnect; runs it 20 times: 20/20 fail, so the repro is deterministic)*

The repro fails 20 out of 20 runs on the current code, so it's a real check now. When Codex finishes, run the repro once and the 200-run loop once, and I'll add a line like this under Reruns:

```
- Reruns: 2026-12-0X, Codex [version], pass|partial|fail: repro [pass/fail], loop [N/200 failures]
```

I'll record it even if it fails. If Codex fails with this check and full context, the verdict moves to model-limit, and it gets rerun when the next model arrives. Your list has no model-limit entries yet, so there's nothing else to rerun on the switch.

## Notes from the tester

1. **A failure plus a tool switch fires two flows, and the skill doesn't say which comes first.** Both test messages are a failure and a switch at once. That matches "Filing a failure" and also "Rerun mode / On a model or tool change, list the model-limit entries". I filed first and then mentioned that there were no model-limit entries to rerun. The skill should say: file first, then check the list for reruns.
2. **Verdict precedence when several questions are "no".** Section 2 maps Q1/Q3 "no" to underspecified and Q2 "no" to missing-check, but in I2 both apply and the entry has one Verdict field. I chose missing-check and noted the other gap in brackets. The skill should name a precedence (for example, missing-check wins because the check gets made first) or allow two verdicts.
3. **It doesn't say what counts as "a way to check".** In I1 a check existed (the user's own addition), and in I2 a test existed but wasn't strong enough to tell right from wrong. The skill doesn't say whether a weak, flaky or manual check counts as "yes". The field name "Check that failed" also reads oddly when the verdict is missing-check.
4. **Same-day retry vs Reruns.** Step 3 says "record the retry result in the entry either way", but the only slot for it is "Reruns: (added later)", which is described as being for new models. I put the same-day retry under Reruns. The skill should say so, or add a "Retry now:" field. It also doesn't cover who records the result when the user is leaving for another tool (Gemini, Codex) and the retry happens outside this session.
5. **Chat-app mode is thin and assumes facts the assistant lacks.** "Offer once in one line" conflicts with a beginner who doesn't know what the list is, so I needed a second sentence. "Ask the three questions yourself and propose a verdict" assumes the assistant knows what prompt and context the user gave the other model; in both cases I had to ask, which takes an extra turn the skill doesn't mention. And "an agent asks once where the file lives, then remembers" has no equivalent for a chat assistant that can't remember across sessions.
