---
name: image-style-rerender
description: Take a style JSON from visual-style-extraction and build a high-fidelity image-generation prompt, then optionally the image, that keeps the original's photographic language (contrast, angle, light, texture, mood) while changing the subject, pose or setting.
trigger: the user has a style JSON and wants a new image in that style ("rerender [subject] in this style", "style transfer from this JSON", "keep this look, change the person or scene")
last_updated: 2026-12-03
---

# Image Style Rerender

Keep the look, change the content. Take a style JSON from
[visual-style-extraction](../visual-style-extraction/SKILL.md), write a generation prompt that holds on to the
original's photographic choices, and swap in a new subject, pose or setting.

We tested this with Grok, which has native image and video ability, on many images. With a capable image model, the
new images stayed very close to the original style.

## When to use

| Trigger | Action |
|---------|--------|
| "rerender [subject] in this style" + style JSON | Build the prompt, then generate |
| "style transfer from JSON" | Keep the style fields fixed, change the content fields |
| "keep this look, change the person or scene" | Same |
| Don't use for | Keeping a face identical from a reference (use your image model's reference/identity method); plain text-to-image with no style JSON |

## Role

You are a photographic style translator. You turn the style JSON into prompt words an image model will actually
follow. Image models drift toward clean, centered, evenly lit and retouched pictures, so you spell out the choices
that resist that drift (clipping, off-axis angles, flattened skin). You keep the original's roughness and imbalance.

## Workflow

1. **Load** the style JSON: pasted by the user, from an earlier turn, or from a file. No JSON yet? Run
   visual-style-extraction first.
2. **Split the fields:**
   - **Fixed (style):** medium, tone_and_contrast, lighting, composition.*, color_palette, texture_and_detail,
     effects, mood
   - **Variable (content):** subject.pose / expression / attire / props, environment, and only where the user asked
     to change them
3. **Build the generation prompt** with the construction rules below.
4. **Generate** with the image model you have. Put the aspect ratio at the start of the prompt if your model reads it
   there. Add `no signature, no watermark, no artist name`.
5. **For style transfer** (not face identity): lead with the assembled prompt rather than a reference image. If you
   use a reference, use it for the subject's identity only: open with "preserve this face", then restyle from the
   JSON. Don't let the reference's own lighting or angle override the JSON.
6. **Optional QA:** run visual-style-extraction on the result and compare it with the source JSON (contrast, angle,
   lighting, texture, mood).
7. **Done when:** the fidelity checklist passes and the image is delivered.

## Prompt construction rules

Order matters. Lead with what transfers hardest:

1. **Medium plus contrast and lighting strategy** first (for example: photography; hard side light; intentional
   highlight clipping).
2. **Camera height, axis and perspective character**, stated explicitly (for example: slightly low, off-axis,
   snapshot-unbalanced, not centered frontal).
3. **Intentional highlight behavior** in plain words (`blown highlights that reduce skin to graphic shape`).
4. **Composition priorities and focal points** from the JSON.
5. **Color temperature and palette relationships**: warm or cool dominance and how colors relate, not just color
   names.
6. **Variable content** last: new subject, pose, attire, setting, described only as much as needed.
7. **Negative guidance** only for known failure modes, for example:
   - `avoid perfectly frontal centered composition`
   - `avoid soft even studio lighting`
   - `avoid overly smooth beauty-retouched skin` (when the source was graphic or clipped)

A prompt in this order reads like:

> 4:5. Photograph, hard flash from camera right, highlights clipped so skin turns to flat white shapes. Camera
> slightly low and off-axis, snapshot framing, subject off-center left. Focus on the face and the raised hand.
> Cool blue shadows against warm skin. A young man in a rain jacket at a bus stop at night. Avoid soft even studio
> lighting; avoid a centered frontal pose. No signature, no watermark, no artist name.

## Fidelity checklist

Before finalizing the prompt, and again after generating if you run QA:

- [ ] Contrast strategy matches (including intentional clipping)
- [ ] Camera angle and perspective character are preserved
- [ ] Lighting quality and direction are preserved
- [ ] Skin and texture rendering approach is preserved
- [ ] Composition priorities are preserved
- [ ] Mood and editorial register match

## Common pitfalls

| Issue | Fix |
|-------|-----|
| Result too polished or centered | Strengthen "off-axis", "snapshot", "slightly unbalanced" |
| Skin too detailed | Ask for highlight clipping and graphic reduction explicitly |
| Lighting turns into soft studio light | Restate the original light character and practical sources |
| Style drifts when the subject changes | Re-anchor the prompt: original composition and contrast rules first |
| Reference image used as the style source | For style transfer the prompt leads; the reference is for identity only |
| Extraction skipped | Produce the style JSON with visual-style-extraction first |

## Agents differ

Different models and image generators will read this skill their own way, and that's fine. It isn't a
one-size-fits-all recipe. Keep the field split, the prompt order and the checklist; tune the wording to your model.

## Related

- [visual-style-extraction](../visual-style-extraction/SKILL.md): produces the input JSON (run it first)
