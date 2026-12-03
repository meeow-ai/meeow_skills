# Impossible list

Tasks that didn't work reliably, kept so they can be retried. Format: `skills/impossible-list/SKILL.md`.

## 2026-12-03 kill-date: remind the user on the check date
- Model/tool: Claude Code (Opus 5.5) writing the skill; any agent or chat app running it
- Task: make kill-date bring up the check on the date itself, without the user starting the conversation
- Prompt: skill text "If the user ... opens a session past [the date], raise it once" (summary)
- Context given: the skill file only; no scheduler, no calendar access, no memory between chats
- Check: role-play test K1 (phone chat app): the assistant could not remind anyone; only the user's own calendar entry brought the date back
- Verdict: model-limit (a tool limit, not a prompt problem: a skill is text and can't run on a timer)
- Retries:
- Workaround in the skill: the user puts the date in their own calendar; agents with file access check KILL-DATES.md when a session opens, which works only if the user opens one.
