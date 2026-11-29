# Typography system
### Readable hierarchy for real-world information.

Typography in AgriPulse must support quick scanning, numeric comparison and regional-language content. A beautiful heading is not useful if a mandi price, unit or warning becomes hard to read.

## Verification status

Font family, weights, sizes and line heights are **not yet verified** from the editable Figma source. The roles below define the system to extract and implement; they are not claims about the current Figma measurements.

## Type roles

| Role | Use | Content guidance | Value status |
|---|---|---|---|
| Display | Key page or feature heading | Keep short and specific | To verify |
| H1 / page title | Screen title | One clear topic per screen | To verify |
| H2 / section | Group related content | Use descriptive labels | To verify |
| Card title | Identify a card's purpose | Avoid generic “Details” | To verify |
| Body | Explanations and instructions | Plain language, short paragraphs | To verify |
| Supporting | Context and descriptions | Do not put essential warnings here | To verify |
| Label | Field and control names | Always pair with the relevant control | To verify |
| Numeric / price | Prices, counts and measurements | Align and format consistently | To verify |

## Content and hierarchy rules

- Use heading levels in a logical order; do not skip levels for visual styling.
- Keep paragraphs short and put the action near the information that explains it.
- Use tabular numerals for values users compare, where the typeface supports them.
- Always label units: ₹/quintal, %, kg, days, or the appropriate measurement.
- Do not use all caps for long labels or sentences.
- Avoid using colour or font weight as the only signal for status.
- Allow body text to wrap; do not truncate critical crop, market or scheme details.

## Regional-language resilience

The layout must be checked with the actual languages the product intends to support. Do not assume English text length predicts Hindi or Punjabi wrapping.

| Test string type | What to inspect |
|---|---|
| Long crop / variety names | Card width and line wrapping |
| Punjabi / Hindi labels | Font glyph coverage and line height |
| Mixed-script prices | Numeric alignment and punctuation |
| Long scheme names | Navigation and button overflow |
| Large values | Clipping, alignment and readable units |

## Type token register

| Role | Family | Weight | Size | Line height | Figma reference | Verified |
|---|---|---|---|---|---|---|
| Display | — | — | — | — | — | [ ] |
| Page title | — | — | — | — | — | [ ] |
| Section heading | — | — | — | — | — | [ ] |
| Body | — | — | — | — | — | [ ] |
| Supporting | — | — | — | — | — | [ ] |
| Label | — | — | — | — | — | [ ] |
| Numeric | — | — | — | — | — | [ ] |

<details>
<summary><strong>Typography review checklist</strong></summary>

- [ ] One consistent type family or documented pairing.
- [ ] Heading hierarchy is clear and repeatable.
- [ ] Body copy remains readable on a phone.
- [ ] Numeric values and units are easy to compare.
- [ ] Hindi and Punjabi glyphs render correctly where supported.
- [ ] Text resizing does not break layout or hide actions.

</details>
