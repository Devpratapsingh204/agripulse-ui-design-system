# Component patterns

These are implementation patterns to guide future frontend work. They are not exports of the original Figma components.

## Market price item

A market-price item should keep the comparison context together:

- Commodity
- Market name and location
- Grade or variety, when available
- Price and unit
- Date or time of the latest update
- Optional comparison or trend context, when backed by data

Do not display a price without its unit and update context.

## Crop advisory card

A crop advisory card should make the recommendation easy to scan:

- Crop or issue
- Short summary
- Relevant growth stage or conditions, when known
- Recommended next action
- Source or verification note, when available

Separate confirmed facts from generated suggestions.

## Expert contact card

An expert card should show only verified details. Make the contact action explicit and ensure the destination is valid. Do not invent credentials, ratings or availability.

## Soil report summary

A soil summary should identify the field or sample, report date, measured parameter, value and unit. If a value is missing or estimated, label it clearly. Link to the detailed explanation rather than overloading the summary card.

## AI response

An AI response should use readable paragraphs or short steps. Where advice depends on crop, location, season or soil conditions, ask for missing context rather than assuming it. Provide a clear way to ask a follow-up.
