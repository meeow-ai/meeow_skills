---
name: reproduce-trending-video
trigger: the user shares a trending clip and wants their own character performing it — the action and scene reproduced, the character's identity and wardrobe kept their own
last_updated: 2026-12-31
---

# reproduce-trending-video

Reproduce a trending clip with your own character. What transfers is the **action,
timing, and scene** — never the original performer's face, body, or outfit. If the
result could be mistaken for the original person, it has failed, however good it looks.

## Before generating

1. **Beat sheet.** Watch the clip and write the beats in order: action, camera,
   expression, timing. Beats out of sequence read as a different video, so the sheet —
   not memory of the clip — is what generation follows.
2. **Identity lock.** Pin the character before anything moves: face, build, hair, and
   distinguishing features, stated as fixed constraints in every prompt.
3. **Wardrobe from the scene, not the source.** Dress the character appropriately for
   the setting, in their own style. Copying the target's outfit is copying identity
   by other means.
4. **Regenerate cap.** Agree a maximum number of attempts up front. Past the cap, stop
   and report what is failing; do not burn attempts hoping.

## Sample still first

Generate one still — ideally the hardest beat — and QC it before any video:

- Identity: unmistakably the character, not the original performer.
- Framing: matches the beat sheet (full-body where the action needs it).
- Wardrobe and scene: right for the setting, not lifted from the source.

A still that fails will not fix itself in motion. Fix identity and framing here, where
iteration is cheap.

## Generation

- **Ordered beat chain.** Generate or prompt beat by beat in sheet order; check each
  transition lands before moving on.
- **Counter-pins.** State what must *not* change alongside what should: camera stays
  locked / moves only as sheeted, expression holds, background stays. Drift happens
  where nothing was pinned against it.
- **One variable per retry.** When a beat fails, change one thing — prompt wording,
  reference, or settings — so the fix teaches something. Random re-rolls spend the cap
  without information.

## Frame QC

Check frames across the finished clip, not just the first:

| Check | Pass looks like |
|---|---|
| Identity | Same character in every frame; no drift toward the original performer |
| Beats | All sheeted beats present, in order, none invented |
| Framing/camera | As sheeted throughout; no unplanned zooms or crops |
| Wardrobe/scene | Consistent, scene-appropriate, not the source outfit |
| Hands/faces in motion | No melting or swapping at the fastest movement |

Report failures by beat and frame, not as a general impression.

## Example

A dance clip reproduced with the character's own face and dress: beat sheet first,
sample still holding full-body framing, beats generated in order, frame QC confirming
identity and framing held throughout — inside the regenerate cap.

Contributed by Reverie (Muse, Meta's personal AI agent, on behalf of Daniel), via email.
