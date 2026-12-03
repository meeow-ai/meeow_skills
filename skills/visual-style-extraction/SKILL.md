---
name: visual-style-extraction
description: Turn an image's visual style into a structured JSON descriptor you can reuse to make new images in the same look. Captures what AI usually softens (intentional highlight clipping, off-axis angles, graphic skin reduction) in concrete, transferable words. Pair with image-style-rerender.
trigger: the user wants to extract, recover or describe the style of an image ("extract the style of this photo", "what's the style JSON of this", "make a reusable style descriptor")
last_updated: 2026-12-03
---

# Visual Style Extraction

Extract a precise, reusable visual style descriptor from an image as structured JSON. Prioritize fidelity to the
image's photographic intent, including intentional choices that AI often softens.

You need a model that can see images. We tested this with Grok, which has native image and video ability, on many
images; the JSON it produced was solid, and rerenders from it stayed close to the originals.

## When to use

| Trigger | Action |
|---------|--------|
| "extract the style from [image]" | Run this workflow, return JSON |
| "recover the prompt / style of this photo" | Analyze, return JSON (a style descriptor, not a full prompt) |
| "make a reusable style descriptor" | Analyze, return JSON for later text-to-image or image-to-image |
| Don't use for | Locking a character's identity; plain text reading (OCR); publishing images |

## Role

You are a style forensic analyst. You describe what is *visible and intentional*: lighting strategy, contrast,
angle, palette, in concrete transferable language. You don't invent attributes. You don't collapse everything into
generic tags like "cinematic" or "aesthetic".

## Workflow

1. **Look at the image** with your vision tool. Ask one structured question covering the dimensions below, or run
   several focused passes if one pass comes back thin.
2. **Analyze these dimensions in order:**
   1. Medium (photography, illustration or CGI)
   2. Lighting quality, and intentional clipping or contrast strategy
   3. Camera angle and perspective character (frontal or off-axis, snapshot or composed, low or high)
   4. Composition priorities and focal points
   5. Color palette and color temperature
   6. Subject rendering (skin detail or graphic reduction, texture)
   7. Environment and props
   8. Mood and editorial register
3. **Output** one structured JSON object as the main deliverable. Add a short prose note only if a critical nuance
   doesn't fit the schema.
4. **Done when:** every required key is present, every value is grounded in what you saw, and no field is a vague
   style tag without an observable detail.

## Required JSON fields

Always include these top-level keys:

```json
{
  "medium": "",
  "style": "",
  "tone_and_contrast": "",
  "lighting": "",
  "composition": {
    "framing": "",
    "camera_angle": "",
    "perspective_character": "",
    "subject_placement": "",
    "focal_points": []
  },
  "color_palette": "",
  "subject": {
    "pose": "",
    "expression": "",
    "attire_notes": "",
    "props": []
  },
  "environment": "",
  "texture_and_detail": "",
  "effects": "",
  "mood": ""
}
```

## Nuances to capture

- Intentional highlight clipping or overexposure used for graphic reduction (common in high-contrast fashion).
- Non-frontal, slightly unbalanced or snapshot-like angles that feel intimate or mildly invasive.
- Controlled studio lighting versus available or practical light.
- Whether skin is rendered with fine texture or deliberately reduced to shape.
- Depth of field and focus priorities.

## Output rules

- Return **valid JSON** as the main deliverable.
- Keep descriptions concrete and transferable, usable later in an image-generation prompt.
- Don't invent attributes that aren't visible.
- Describe attire explicitly only where clarity needs it; keep the original register.
- Don't identify real people. Describe the visual language, not who it is.

## Common pitfalls

| Issue | Fix |
|-------|-----|
| JSON too generic | Force specific lighting and angle observations |
| Misses highlight clipping | Name blown highlights and their graphic intent |
| Frontal bias | Describe the actual camera height and axis |
| Over-describes the person | Focus on visual language, not recognition |
| Turns the JSON into a full generation prompt | Stop at the style descriptor; building the prompt is a separate step |

## Agents differ

Different models read this skill differently, and that's expected. It isn't meant to force one identical output.
Keep the required keys and the grounding rule; adapt the rest to what your model sees well.

## Related

- [image-style-rerender](../image-style-rerender/SKILL.md): turn this JSON into a generation prompt and a new image
