# AgriPulse AI — Design & Implementation Skill

> Use this playbook when creating, reviewing or implementing AgriPulse AI screens. The goal is a usable farmer-support product, not a collection of attractive mockups.

## 01 · Product mindset

AgriPulse should help a farmer move from **question → understandable information → confident next step**.

A screen is successful when:
- its main purpose is clear without reading a wall of text;
- the information is specific to the user's crop, location or context when that context is available;
- the next action is visible and works;
- uncertainty, source and freshness are communicated honestly.

Never invent crop diagnoses, mandi prices, soil measurements, scheme eligibility, expert credentials or Figma specifications.

## 02 · Before touching a screen

- [ ] Read the relevant [component guidance](design-system/components.md).
- [ ] Read the applicable [responsive](guidelines/responsive-design.md), [motion](guidelines/animations.md) and [accessibility](guidelines/accessibility.md) rules.
- [ ] Open the [Figma prototype](https://www.figma.com/proto/fs78fm8kNAoyHuYmTJqiZM/AgriPulseAI-%E2%80%93-CA3-Interactive-Prototype?node-id=3-2&starting-point-node-id=3%3A2).
- [ ] Identify the screen's entry point, primary task, exit paths and related screens.
- [ ] Check for an existing component before introducing a new one.
- [ ] Separate verified Figma properties from proposed implementation choices.

If you cannot inspect the editable Figma file, say what is unknown. Do not turn assumptions into design tokens.

## 03 · Product areas and task intent

| Area | Core task | Important context |
|---|---|---|
| Today's Pulse | Find the most relevant update | Date, location, priority |
| Crop Care | Understand a crop issue | Crop, growth stage, symptoms, source |
| Mandi & Market | Compare market prices | Commodity, market, grade, unit, update date |
| Soil Health | Interpret a soil report | Sample/field, report date, measured value, unit |
| Local Experts | Find appropriate help | Verified expertise, location, contact method |
| Ask AgriPulse AI | Ask and clarify | User context, uncertainty, source notes |
| Government Schemes | Explore support options | Official source, eligibility, deadline |
| Farmer profile | Maintain farm context | Consent, editable details, validation |

## 04 · Design principles

1. **Task-first hierarchy** — lead with the farmer's immediate question, not a decorative banner.
2. **Plain language** — use familiar terms; explain unavoidable technical language.
3. **Evidence before confidence** — show where time-sensitive information came from and when it was updated.
4. **Useful visual hierarchy** — use imagery to support recognition, not as repeated decoration.
5. **One clear primary action** — secondary actions should not compete with it.
6. **Honest system states** — distinguish confirmed, estimated, stale, unavailable and AI-generated information.
7. **Mobile-first resilience** — long names, regional languages and narrow screens must not break the layout.

## 05 · Interaction contract

Every control that looks interactive must do something meaningful.

| Control | Expected behaviour |
|---|---|
| Navigation item | Opens the correct destination and shows active location |
| Search | Accepts input, handles no-results and supports clear/reset |
| Filter | Changes the visible result set and can be reset |
| Data card | Opens a relevant detail view only if the whole card is one action |
| Primary button | Performs the labelled action and reports success or failure |
| AI follow-up | Preserves relevant context and allows correction |
| Contact action | Opens a verified contact route; never a placeholder |
| Back action | Returns to the expected previous context |

Avoid dead buttons, fake loading, misleading success messages and controls that only change their own appearance.

## 06 · Build workflow

```mermaid
flowchart TD
    A[Review source screen] --> B[Write the user task]
    B --> C{Existing component?}
    C -- Yes --> D[Reuse and extend variants]
    C -- No --> E[Specify new component]
    D --> F[Implement content and states]
    E --> F
    F --> G[Wire real interactions]
    G --> H[Test responsive and accessible behaviour]
    H --> I[Update docs and evidence]
```

### Component definition template

Before creating a reusable component, record:

- **Name and purpose**
- **User task it supports**
- **Anatomy and content order**
- **Variants and sizes**
- **States:** default, hover, focus, pressed, loading, disabled, error, success
- **Responsive behaviour**
- **Accessibility requirements**
- **Figma frame/component reference**
- **Screens using the component**

## 07 · Screen acceptance checklist

<details>
<summary><strong>Content and trust</strong></summary>

- [ ] The screen answers one primary user question.
- [ ] Prices show currency, unit, market and update date.
- [ ] Soil values show parameter, unit, sample/report date and interpretation.
- [ ] Crop guidance states its context and source where available.
- [ ] AI content is labelled and uncertainty is not hidden.
- [ ] Missing or stale data is not silently replaced with invented values.

</details>

<details>
<summary><strong>Visual and responsive quality</strong></summary>

- [ ] One clear visual focal point.
- [ ] Images are relevant, varied and have a defined purpose.
- [ ] Text hierarchy is consistent with the type system.
- [ ] Cards align to a consistent spacing rhythm.
- [ ] Narrow layouts do not require horizontal scrolling for core tasks.
- [ ] Long translations and large numeric values do not overlap.

</details>

<details>
<summary><strong>Functional and accessible behaviour</strong></summary>

- [ ] Every visible action works.
- [ ] Empty, loading, error, offline and success states are handled.
- [ ] Keyboard focus is visible and ordered logically.
- [ ] Controls have meaningful accessible names.
- [ ] Status is not communicated by colour alone.
- [ ] Reduced-motion preferences are respected.

</details>

## 08 · Output expectations

When asked to design or implement a screen, return:
1. the user task and key UX decision;
2. the components reused or introduced;
3. the interactions and states implemented;
4. responsive and accessibility considerations;
5. anything still unverified or intentionally out of scope.

Do not claim a feature is complete unless it has been implemented and tested. Update the relevant documentation whenever a shared rule changes.
