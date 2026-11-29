# Responsive design
### Start narrow. Preserve the task at every width.

AgriPulse should remain usable on the phones farmers are likely to use in the field. Responsive design is not simply shrinking a desktop layout; it is deciding what matters most when space is limited.

## Layout strategy

| Context | Layout approach | Keep visible |
|---|---|---|
| Narrow phone | Single-column, clear reading order | Main task, key value, primary action |
| Large phone | Single-column with selective grouping | Main task and supporting context |
| Tablet | Two columns only when comparison benefits | Primary content and useful secondary panel |
| Desktop | Constrained content area with supporting panels | Clear hierarchy; avoid stretched cards |

Exact breakpoint values must be measured from the editable Figma file or selected and documented as implementation decisions.

## Responsive priorities

1. Preserve the user's primary task.
2. Keep important data and its context together.
3. Move secondary information below the main action rather than hiding it.
4. Avoid horizontal scrolling for core workflows.
5. Let content grow vertically when translations or long names need space.
6. Do not make controls dependent on hover or precise pointer movement.

## Content stress cases

| Test case | Failure to look for |
|---|---|
| Long commodity name | Overflow or clipped label |
| Long market / village name | Broken card alignment |
| Large price value | Number collides with unit |
| Punjabi / Hindi text | Missing glyphs or clipped lines |
| No image available | Broken layout or empty image box |
| No search results | Blank screen without recovery |
| Offline state | Stale data shown as current |
| Large text setting | Hidden actions or overlapping controls |

## Responsive verification flow

```mermaid
flowchart TD
    A[Start with narrow viewport] --> B[Complete primary task]
    B --> C[Test long and translated content]
    C --> D[Test empty, loading and error states]
    D --> E[Expand to tablet]
    E --> F[Expand to desktop]
    F --> G[Check hierarchy and reading order]
```

## Review checklist

- [ ] Core task works at the narrowest supported width.
- [ ] No important action is hidden behind hover.
- [ ] No horizontal scrolling is required for primary content.
- [ ] Cards and forms can expand with longer text.
- [ ] Tables have an intentional small-screen presentation.
- [ ] Navigation remains understandable at every width.
- [ ] Breakpoints are recorded with their source.
