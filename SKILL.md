# AgriPulse AI UI Skill

Use this skill when designing, reviewing or implementing screens for the AgriPulse AI farmer-support product.

## Goal

Create a clear, trustworthy and usable interface for farmers. Prioritise task completion and understandable information over decorative complexity.

## Before making changes

1. Read the relevant files in `design-system/` and `guidelines/`.
2. Open the [Figma prototype](https://www.figma.com/proto/fs78fm8kNAoyHuYmTJqiZM/AgriPulseAI-%E2%80%93-CA3-Interactive-Prototype?node-id=3-2&starting-point-node-id=3%3A2).
3. Identify the exact screen, its entry point, its exit paths and the user task it supports.
4. Check whether a shared component already exists.
5. Confirm exact visual tokens from the editable Figma source before hard-coding them. If a value is unknown, mark it as unverified rather than inventing it.

## Product areas

The prototype includes Home / Today's Pulse, Crop Care, Mandi & Market, Local Experts, Soil Health, Ask AgriPulse AI, Government Schemes and farmer profile flows.

Keep the information architecture consistent across these areas. A user should be able to understand where they are, what action is available and what will happen after selecting it.

## Design principles

- **Task-first:** Put the most useful next action near the information that explains it.
- **Plain language:** Prefer familiar farming terms and short explanations. Explain technical terms when they are necessary.
- **Trust:** Show source, date, location and relevant context for time-sensitive market or advisory information.
- **Readable:** Use clear hierarchy, sufficient contrast and comfortable touch targets.
- **Consistent:** Reuse shared navigation, cards, buttons, forms, status indicators and spacing rules.
- **Honest states:** Distinguish unavailable, estimated, outdated and confirmed information.
- **Responsive:** Design for narrow mobile screens first, then adapt to larger screens.

## Implementation workflow

1. Inspect the current screen and trace its navigation.
2. Write down the screen's primary user task.
3. Reuse an existing documented component or propose a reusable one.
4. Implement the visual layout and all required interaction states.
5. Connect every visible control to a real action or destination. Do not leave decorative controls that look functional.
6. Test keyboard access, mobile layout, contrast and long/localised text.
7. Check links between screens and verify back navigation.
8. Update documentation when the shared system changes.

## Screen review checklist

- Is the main task obvious without reading a long paragraph?
- Is the most important information visually prominent?
- Are prices, dates, units, grades and locations labelled clearly?
- Are recommendations distinguishable from verified facts?
- Does every button, tab, card and navigation item work?
- Are loading, empty, error and offline states handled?
- Does the layout work on a small phone?
- Can a user understand the screen without relying on colour alone?

## Avoid

- Inventing agricultural prices, soil results, scheme eligibility or expert credentials.
- Presenting AI-generated guidance as guaranteed or professionally verified advice.
- Using unverified design tokens as if they came from Figma.
- Repeating large blocks of text where a concise summary and clear action would work better.
- Adding animations that delay or obscure essential information.
- Shipping placeholder links or buttons that do nothing.
