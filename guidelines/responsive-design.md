# Responsive design

Design for the smallest supported phone width first, then progressively enhance the layout for larger screens.

## Mobile

- Keep the primary task and key information near the top.
- Use a single-column layout when multiple columns would make text or data too narrow.
- Ensure controls are easy to tap and do not depend on precise pointer movement.
- Avoid horizontal scrolling for core tasks.
- Keep important actions visible without covering content.

## Tablet and desktop

- Use additional width for comparison, maps or supporting information only when it improves the task.
- Set readable maximum content widths.
- Keep navigation patterns predictable when changing from compact to expanded layouts.
- Do not simply stretch mobile cards across the full desktop width.

## Content resilience

Test long names, large prices, missing images, empty results and translated strings. Components should expand or wrap rather than overlap or truncate important information.

## Verification

Test at representative narrow, medium and wide viewport sizes. Record actual breakpoints from the implementation or editable Figma source; do not assume they are part of the original design until verified.
