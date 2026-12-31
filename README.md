# meeow_skills

A public library of reusable Claude skills and agent templates — drop them into any project and skip the setup.

---

## What's a skill?

A skill is a plain Markdown file (`SKILL.md`) that tells Claude how to run a specific workflow. Copy the file into your project, reference it in your system prompt or `CLAUDE.md`, and Claude knows what to do.

Each skill has a `trigger` field — a plain-English description of when to load it.

---

## Skills

### `design/`

Skills for creative and brand work. Bilingual (EN / 中文).

| Skill | What it does |
|-------|-------------|
| [`design/client_discovery`](design/client_discovery/SKILL.md) | Full agency discovery session — extracts the client's goals, taste, values, and audience before any design begins. Produces a Client DNA document. |
| [`design/style_profiling/en`](design/style_profiling/en/SKILL.md) | Visual identity session — defines aesthetic direction when the project scope is already known. |
| [`design/style_profiling/cn`](design/style_profiling/cn/SKILL.md) | 视觉风格发现 — 适用于项目方向已定、需要确定视觉语言的场景。 |
| [`design/style_self_profiling/en`](design/style_self_profiling/en/SKILL.md) | Self-directed style discovery — for solo exploration, no interviewer, at your own pace. |
| [`design/style_self_profiling/cn`](design/style_self_profiling/cn/SKILL.md) | 自我风格发现 — 内向者友好，自主探索个人审美，无需访谈压力。 |

### `skills/`

Skills about working with Claude itself.

| Skill | What it does |
|-------|-------------|
| [`skills/multi-agent-design`](skills/multi-agent-design/SKILL.md) | Multi-agent architecture patterns — 4 failure modes and the Orchestrator model. |
| [`skills/meta-skill`](skills/meta-skill/SKILL.md) | How to evaluate, create, and maintain skills in this library. |
| [`skills/stills-to-film`](skills/stills-to-film/SKILL.md) | One coding agent orchestrates an image model + a music model; code animates the stills and renders a vertical short film. No orchestration framework, no video model. |
| [`skills/prompt-chain`](skills/prompt-chain/SKILL.md) | Turn a goal into a checked plan with five prompts in sequence: ask first, plan backward, imagine the failure, attack it with a second model, decide on the unknown that flips the choice. Plus five writing rules and five standalone prompts. |
| [`skills/preflight`](skills/preflight/SKILL.md) | A short checklist around any agent task: echo the intent before, list the choices made and explain the result back after. Scales to the stakes; "just do it" turns it off. |
| [`skills/stretch`](skills/stretch/SKILL.md) | Before you start a goal: test a 10x bigger version, cut the timeline to a thirtieth, and sort each blocker into a real limit, an old habit or a missing check. Ends with a definition of done. |
| [`skills/kill-date`](skills/kill-date/SKILL.md) | Before you launch anything new: one success number, one check date, default KILL. Code is cheap; promises aren't. |
| [`skills/impossible-list`](skills/impossible-list/SKILL.md) | Keep a list of what AI failed at, sorted honestly (vague goal, missing check, or a real model limit), and rerun it when a new model arrives. |
| [`skills/visual-style-extraction`](skills/visual-style-extraction/SKILL.md) | Turn an image's visual style into a reusable JSON descriptor: light, contrast, angle, palette, texture, mood, including the choices AI usually softens. |
| [`skills/image-style-rerender`](skills/image-style-rerender/SKILL.md) | Turn that style JSON into a generation prompt and a new image: keep the look, change the subject or scene. |
| [`skills/self-evolving-lexicon`](skills/self-evolving-lexicon/SKILL.md) | After each creative job, extract reusable prompts, terms, and results into a dated lexicon — tested vs untested, with boundary maps of what works and what gets blocked. |
| [`skills/x-telescope`](skills/x-telescope/SKILL.md) | Read a public X post, thread, or article someone links — safely and respectfully, no credentials or bulk scraping — and report coverage honestly. |
| [`skills/reproduce-trending-video`](skills/reproduce-trending-video/SKILL.md) | Reproduce a trending clip's action and scene with your own character: identity lock, sample-still QC, ordered beat chain, regenerate cap, frame QC. |

The five work as a loop: stretch → preflight → prompt-chain → (the work) → kill-date → impossible-list → back to stretch. Each one also works alone.

visual-style-extraction → image-style-rerender form a pair: extract a look, then reuse it.

---

## Templates

### `SOUL/`

Agent personality templates — define how an agent thinks, prioritizes, and communicates.

| Template | Language |
|----------|----------|
| [`SOUL/zh_CN_template`](SOUL/zh_CN_template/SOUL.md) | 中文 |

---

## Usage

**In Claude Code** — add a reference to `CLAUDE.md`:
```
- [client_discovery](design/client_discovery/SKILL.md) — run before any design project
```

**In any Claude chat** — paste the contents of `SKILL.md` into your system prompt or first message.

---

## Contributing

Skills are welcome. One skill per directory, `SKILL.md` as the entry point, frontmatter with `name`, `trigger`, and `last_updated`. See [`skills/meta-skill`](skills/meta-skill/SKILL.md) for the full spec.
