# Component library
### Reusable patterns built around farmer tasks.

A component is not complete because it looks consistent. It is complete when its purpose, content, behaviour, states and responsive rules are clear—and the controls work.

## Component quality contract

Every shared component should answer:

1. What user task does it support?
2. What information must it display?
3. What happens when the user interacts with it?
4. What does it look like while loading, empty, unavailable or failed?
5. How does it behave on a narrow screen and with regional-language content?

## Component catalogue

| Component | Purpose | Important content | Key interaction |
|---|---|---|---|
| Primary navigation | Move between product areas | Destination and active state | Open destination |
| Action card | Present one useful task | Title, short context, action | Open one destination |
| Market price row | Compare a market quote | Commodity, market, grade, price, unit, date | Open market detail |
| Crop advisory card | Summarise crop guidance | Crop, issue, context, next step, source | View guidance |
| Soil metric card | Explain one measured value | Parameter, value, unit, range/context | Open explanation |
| Expert contact card | Find relevant local help | Verified name, expertise, area, contact route | Contact / view profile |
| AI answer block | Present an AI response | Answer, context, caveat, source if available | Follow up / correct context |
| Search and filter | Narrow a large set | Query, selected filters, clear action | Update results |
| Status banner | Communicate system state | Icon, label, explanation, optional action | Retry / learn more |

## Anatomy and behaviour

<details>
<summary><strong>Navigation</strong></summary>

**Anatomy:** brand/home entry, primary destinations, active state, compact/mobile treatment.

**Rules:** keep labels understandable; preserve a clear active destination; never route a profile avatar to Home; ensure back navigation returns to the expected context.

**States:** default, active, focus, compact, expanded.

**Acceptance:** every destination resolves to the correct screen and current location is clear.

</details>

<details>
<summary><strong>Cards</strong></summary>

**Anatomy:** optional image/icon, title, concise context, metadata, one clear action.

**Rules:** one card should represent one idea. If a card contains multiple independent controls, do not make the entire card one giant click target. Avoid repeating the same decorative image across unrelated cards.

**States:** default, hover, focus, pressed, loading, unavailable.

**Acceptance:** the action is clear and the card remains readable without relying on the image.

</details>

<details>
<summary><strong>Market price components</strong></summary>

**Required context:** commodity, market and location, grade/variety where relevant, price, unit, update date.

**Rules:** never show a price without its unit and date. Filters must actually change the results. Empty results need a useful reset or edit-filter action.

**States:** loading, populated, no results, stale data, unavailable, error.

**Acceptance:** the user can tell which market and commodity a price belongs to.

</details>

<details>
<summary><strong>Crop advisory components</strong></summary>

**Required context:** crop or issue, relevant stage/conditions when known, concise explanation, suggested next step, source/verification note.

**Rules:** distinguish general information from a diagnosis. Do not imply that an AI suggestion is a confirmed treatment.

**States:** normal, needs attention, incomplete context, unavailable, error.

**Acceptance:** the user understands both the suggestion and its limits.

</details>

<details>
<summary><strong>Soil report components</strong></summary>

**Required context:** field/sample, report date, measured parameter, value and unit, interpretation source.

**Rules:** separate measured values from explanatory guidance. Label missing or estimated values.

**States:** report available, partial report, no report, processing, failed.

**Acceptance:** a farmer can identify what was measured and what the value means.

</details>

<details>
<summary><strong>AI assistant components</strong></summary>

**Required context:** visible AI label, response, relevant assumptions, uncertainty and source context where available.

**Rules:** ask for missing crop/location/stage context instead of guessing. Let users correct their context and ask a follow-up. Never present generated guidance as guaranteed professional advice.

**States:** idle, composing, response, clarification needed, error, offline.

**Acceptance:** the user can distinguish AI-generated content from verified records and can continue or correct the conversation.

</details>

## Interaction state matrix

| State | Visual feedback | Required behaviour |
|---|---|---|
| Default | Normal control appearance | Ready for input |
| Hover | Subtle pointer feedback | No information hidden |
| Focus | Clear visible outline | Keyboard interaction works |
| Pressed | Immediate feedback | Action is not duplicated |
| Loading | Progress indicator and context | Do not imply completion |
| Disabled | Clearly unavailable | Explain why when useful |
| Empty | Helpful explanation | Offer a relevant next step |
| Error | Plain-language issue | Preserve recoverable input and offer retry |
| Success | Confirmation | Reflect a real completed action |

## New component proposal template

```md
## Component name

- **User task:**
- **Problem it solves:**
- **Anatomy:**
- **Variants:**
- **States:**
- **Responsive behaviour:**
- **Accessibility:**
- **Figma reference:**
- **Screens using it:**
- **Acceptance criteria:**
```

## Definition of done

- [ ] Component has a clear task and content contract.
- [ ] Variants and interaction states are documented.
- [ ] Controls are connected to real actions.
- [ ] Responsive and regional-language cases are checked.
- [ ] Keyboard and screen-reader behaviour are considered.
- [ ] Figma or implementation reference is recorded.
