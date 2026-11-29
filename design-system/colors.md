# Colour system
### Semantic roles first. Verified values second.

Colour should make the interface easier to scan and help users recognise actions and status. It should never be the only way to understand important information.

## Verification status

<blockquote>
**Source status:** Exact colour values have not yet been verified against the editable Figma design file. This page defines the token structure and usage rules; it does not claim guessed hex values are original AgriPulse colours.
</blockquote>

## Semantic token architecture

| Token | Purpose | Example use | Value status |
|---|---|---|---|
| `color.brand.primary` | Main brand action | Primary CTA, selected navigation | Awaiting Figma verification |
| `color.brand.secondary` | Supporting brand accent | Secondary highlights | Awaiting Figma verification |
| `color.text.primary` | Main readable text | Titles, body copy | Awaiting Figma verification |
| `color.text.secondary` | Supporting text | Metadata, descriptions | Awaiting Figma verification |
| `color.surface.page` | Page background | Main canvas | Awaiting Figma verification |
| `color.surface.card` | Raised/content surface | Cards, panels | Awaiting Figma verification |
| `color.border.default` | Separation | Inputs, cards, dividers | Awaiting Figma verification |
| `color.status.success` | Positive state | Saved, completed | Awaiting Figma verification |
| `color.status.warning` | Caution state | Stale or attention-needed data | Awaiting Figma verification |
| `color.status.danger` | Error or destructive state | Failed action, validation error | Awaiting Figma verification |
| `color.status.info` | Neutral information | Help and contextual notes | Awaiting Figma verification |

## Usage rules

- Use semantic roles in code; avoid scattering raw colour values across components.
- Pair status colour with text, an icon or another non-colour cue.
- Check text and control contrast in the actual rendered state.
- Define hover, focus, pressed and disabled colours as state tokens.
- Do not use a warning colour for decoration; status colour should carry meaning.
- Check charts and maps for distinguishable categories and accessible labels.

## Colour extraction workflow

1. Open the editable Figma file, not only the prototype playback.
2. Inspect the Foundations + Components page and any published colour styles or variables.
3. Record the exact name, colour value, opacity and mode (if applicable).
4. Record the Figma node or variable reference.
5. Compare the token against the rendered component before marking it verified.

## Token register

| Token | Value | Mode / opacity | Figma reference | Verified |
|---|---|---|---|---|
| `color.brand.primary` | — | — | — | [ ] |
| `color.brand.secondary` | — | — | — | [ ] |
| `color.text.primary` | — | — | — | [ ] |
| `color.surface.page` | — | — | — | [ ] |
| `color.surface.card` | — | — | — | [ ] |
| `color.status.success` | — | — | — | [ ] |
| `color.status.warning` | — | — | — | [ ] |
| `color.status.danger` | — | — | — | [ ] |

<details>
<summary><strong>Before approving a palette</strong></summary>

- [ ] Primary text is readable on every surface.
- [ ] Interactive controls have visible hover, focus and disabled states.
- [ ] Success, warning and error states are distinguishable without colour alone.
- [ ] Charts remain understandable for common colour-vision differences.
- [ ] Light/dark modes are documented separately if both exist.
- [ ] Every value has a Figma source reference.

</details>
