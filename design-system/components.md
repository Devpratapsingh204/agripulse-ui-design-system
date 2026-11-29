# Component guidelines

Build shared components around repeated user tasks, not just visual similarity. Each component should have a clear purpose, documented variants and defined interaction states.

## Navigation

Use consistent navigation patterns across the product. Clearly indicate the active destination, preserve a predictable back path and ensure every navigation item opens the correct screen.

## Cards

Cards should present one coherent piece of information or one clear action. Keep titles descriptive, supporting copy short and action labels specific. Avoid making an entire card clickable if it contains multiple independent controls.

## Buttons

Document primary, secondary, tertiary and destructive roles where needed. Include default, hover, focus, pressed, loading and disabled states. Button labels should describe the result, such as “View soil report” rather than “Click here”.

## Forms and selectors

- Associate each field with a visible label.
- Explain expected units and formats.
- Validate input with actionable error messages.
- Preserve user input when a recoverable error occurs.
- Make location and commodity selections searchable when lists are long.

## Status and data display

For mandi and crop information, show relevant context such as market, commodity, grade, unit and update date. Distinguish observed values from estimates and AI-generated suggestions.

## AI assistant

Show that the response is AI-generated. Make it easy to ask a follow-up or correct the context. Do not present uncertain advice as a guarantee. Provide source or verification context when available.

## Component specification template

For every shared component, document:

1. Purpose and intended user task
2. Anatomy and content order
3. Variants and sizes
4. Interaction states
5. Responsive behaviour
6. Accessibility requirements
7. Figma component / frame reference
