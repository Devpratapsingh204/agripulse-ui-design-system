# Spacing & layout system
### A consistent rhythm without forcing every screen into the same shape.

Spacing should show which pieces of information belong together. Related labels and values sit close; separate tasks need enough breathing room. The exact scale must come from the editable Figma source or an explicitly approved implementation decision.

## Verification status

Exact spacing, corner radii, grid values, shadows and responsive breakpoints are **awaiting verification**. Do not treat the token names below as extracted Figma values.

## Layout vocabulary

| Token group | What to define | Where it matters |
|---|---|---|
| Spacing scale | Small, medium, large and section gaps | Reusable component rhythm |
| Page gutters | Horizontal page padding | Mobile and desktop layouts |
| Section rhythm | Vertical gap between content groups | Screen hierarchy |
| Card padding | Internal card spacing | Readability and alignment |
| Control gap | Space between buttons, fields and tabs | Touch accuracy |
| Radius | Input, card, modal and pill corners | Shape consistency |
| Border | Width and semantic use | Separation and focus |
| Elevation | Shadow or layer hierarchy | Overlays and raised surfaces |
| Breakpoints | Layout transition points | Responsive behaviour |
| Content width | Maximum readable line / page width | Tablet and desktop |

## Practical rules

- Keep a related label and value visually grouped.
- Use one spacing scale rather than arbitrary per-screen values.
- Give touch controls enough room and avoid crowded action clusters.
- Align repeated cards and form controls to shared edges.
- Let translated text increase component height.
- Avoid fixed heights for content that can grow.
- Use elevation sparingly; borders and spacing often provide enough structure.

## Responsive layout model

```mermaid
flowchart TD
    A[Content and task] --> B{Available width}
    B -->|Narrow| C[Single-column priority]
    B -->|Medium| D[Grouped two-column where useful]
    B -->|Wide| E[Constrained content with supporting panels]
    C --> F[Preserve reading order and primary action]
    D --> F
    E --> F
```

## Token register

| Token | Value | Source / decision | Verified |
|---|---|---|---|
| `space.xs` | — | — | [ ] |
| `space.sm` | — | — | [ ] |
| `space.md` | — | — | [ ] |
| `space.lg` | — | — | [ ] |
| `space.xl` | — | — | [ ] |
| `radius.control` | — | — | [ ] |
| `radius.card` | — | — | [ ] |
| `layout.mobile-gutter` | — | — | [ ] |
| `layout.content-max` | — | — | [ ] |
| `layout.breakpoint-tablet` | — | — | [ ] |

<details>
<summary><strong>Layout QA checklist</strong></summary>

- [ ] Related content is grouped more tightly than unrelated content.
- [ ] Cards align consistently within the same section.
- [ ] No fixed-height container clips longer content.
- [ ] Controls remain easy to tap and visually separate.
- [ ] Layout adapts without horizontal scrolling for core tasks.
- [ ] Token values have a source or are labelled as implementation decisions.

</details>
