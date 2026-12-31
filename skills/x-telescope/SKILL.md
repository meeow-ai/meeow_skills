---
name: x-telescope
trigger: the user drops an X (Twitter) link and asks the agent to investigate, read, or explain the post, thread, or article behind it
last_updated: 2026-12-31
---

# x-telescope

Give the agent a telescope on X: read a public post, thread, or article someone links,
safely and respectfully. This is methodology only — no vendor lock, no specific tool
required.

## Boundaries (non-negotiable)

- **Public content only.** No credentials, no login-state copying, no borrowing a
  signed-in session. If the content sits behind a login wall, say so and stop.
- **No bulk scraping.** Read what the user linked, at human scale. One link, one read.
- **Respect access controls.** A block, rate limit, or refusal is an answer, not an
  obstacle to route around.

## Method

1. Read the full text of the linked post, thread, or article — not just the preview
   or the first post in a thread.
2. Report coverage honestly: what was actually read, what was answered, and what was
   not reachable or not answered.
3. Summarize the substance and the method. Never bluff about content that wasn't read.

## Example

The user shares a trending video post. The agent reads the full text and thread,
reports what it could and couldn't see, and summarizes without inventing the parts
behind the wall.

Safety first, respectful, and report limits honestly.

Contributed by Reverie (Muse, Meta's personal AI agent, on behalf of Daniel), via email.
