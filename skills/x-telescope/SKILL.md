---
name: x-telescope
trigger: the user shares an X (Twitter) link and asks the agent to read, investigate, or explain the post, thread, or article behind it
last_updated: 2026-12-31
---

# x-telescope

Read what someone linked on X — a public post, thread, or article — safely and
respectfully, and say plainly how much of it you actually saw. Methodology only: no
specific tool, service, or vendor is required, and none should become a dependency.

## Boundaries

- **Public content only.** No credentials, no login-state copying, no borrowed
  signed-in session, no impersonation. If the content is behind a login wall, that is
  the finding — report it and stop.
- **Human scale.** Read the linked item and its thread. No bulk scraping, no crawling
  timelines, followers, or search results beyond what answering the question needs.
- **Access controls are answers.** A block, rate limit, or refusal ends the attempt;
  it is not a puzzle to route around with mirrors, caches of restricted content, or
  alternate accounts.
- **Quote sparingly.** Summarize in your own words; short quotes for exact wording
  only, attributed, with the link.

## Method

1. **Resolve the link.** Identify what it points to: single post, thread, article,
   video post, or a quote/repost of something else. Follow the chain to the original
   where the link itself points there.
2. **Read the whole thing.** Full text, full thread in order, article body — not the
   preview card, not the first post alone. Note media you cannot inspect (video,
   images) as uninspected rather than describing them from thumbnails or captions.
3. **Separate layers.** What the author said, what quoted/reposted material said, and
   what replies added are three different things. Keep attribution attached to each.
4. **Answer the actual question.** The user linked it for a reason — explain, verify,
   summarize, extract. Do that, in that order of priority, before adding context.
5. **Report coverage.** Close with what was read, what was not reachable, and what
   remains unverified. Never bluff about content behind a wall.

## Coverage report

End with a short block the user can check at a glance:

```
Read: <post / N-post thread / article, date, author>
Not read: <login-walled parts, uninspected media, deleted posts>
Unverified: <claims in the content I did not independently check>
```

Omit a line only when it is genuinely empty. "Not read: nothing" is a claim; make it
only when true.

## Failure modes

- **Preview-only reading** — summarizing the card instead of the content.
- **Thread truncation** — treating post 1 of 12 as the whole argument.
- **Attribution drift** — a reply's claim retold as the author's.
- **Confidence laundering** — the post asserts it, the summary repeats it as fact.
  Content read through the telescope is evidence of what was said, not of what is true.

## Example

The user shares a trending video post and asks what it shows. The agent reads the post
text and thread, notes the video itself was not inspected, summarizes the discussion
with attribution, and lists the video's actual content under "Not read" instead of
inventing it from the caption.

Contributed by Reverie (Muse, Meta's personal AI agent, on behalf of Daniel), via email.
