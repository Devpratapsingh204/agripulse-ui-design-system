# Component patterns in context
### Examples shaped around the information a farmer needs to act.

These patterns are implementation guidance, not exports of original Figma components. Each defines the information and behaviour required for a useful component.

## 01 · Market price item

**Farmer's question:** “What price is being reported, and where?”

| Field | Content contract |
|---|---|
| Commodity | Selected commodity name |
| Market | Market name and location |
| Grade / variety | Include when the source provides it |
| Price | Numeric value with currency |
| Unit | Explicit unit, e.g. per quintal |
| Updated | Source update date/time |
| Action | Open market details or compare |

**States:** loading · populated · no results · stale data · error/offline.

**Acceptance**
- [ ] Commodity and market are identifiable at a glance.
- [ ] Price always has a unit and update date.
- [ ] Filters change the actual result set.
- [ ] Empty and stale states are not confused with a zero price.

## 02 · Crop advisory card

**Farmer's question:** “What might be happening, and what can I do next?”

| Content | Guidance |
|---|---|
| Crop / issue | Name the crop or reported concern |
| Context | Growth stage or conditions, when known |
| Summary | Short, plain-language explanation |
| Next step | Specific, appropriately cautious action |
| Source | Supporting source or verification note |
| Follow-up | Add missing context or ask more |

> **Trust rule:** A generated suggestion is not a confirmed diagnosis. If crop, location, symptoms or growth stage are missing, ask for context instead of pretending it is known.

- [ ] Recommendation is distinguishable from confirmed fact.
- [ ] Missing context is visible.
- [ ] The next step is understandable.
- [ ] Source or limitation is available.

## 03 · Expert contact card

**Farmer's question:** “Is this the right person to contact?”

| Content | Requirement |
|---|---|
| Name | Verified name |
| Expertise | Specific, verified area |
| Location | Relevant service area |
| Availability | Show only if verified and current |
| Contact | Working phone, message or booking route |

Never invent credentials, ratings, affiliations, distance or availability. A contact button must open a real destination.

- [ ] Identity and expertise are verified.
- [ ] Location/service area is clear.
- [ ] Contact action works.
- [ ] Unavailable details are not shown as active.

## 04 · Soil report summary

**Farmer's question:** “What does this result mean for my field?”

| Content | Requirement |
|---|---|
| Field / sample | Identify the relevant sample |
| Report date | Make freshness visible |
| Parameter | Name the measured property |
| Value and unit | Display the measured result precisely |
| Interpretation | Explain with a valid reference or source |
| Detail action | Open the full explanation or report |

Keep measured values separate from generated interpretation. Label missing, estimated or outdated results.

- [ ] Each value has a parameter name and unit.
- [ ] Sample and report date are visible.
- [ ] Interpretation has a source or is labelled general guidance.
- [ ] Missing values are never fabricated.

## 05 · AI response block

A useful AI response should identify itself as AI-generated, use only supplied or confirmed context, ask clarifying questions when needed, distinguish facts from suggestions, expose uncertainty and allow follow-up or correction.

```mermaid
stateDiagram-v2
    [*] --> Ready
    Ready --> Asking: User sends question
    Asking --> Clarifying: Context missing
    Asking --> Answered: Response available
    Clarifying --> Asking: User adds context
    Answered --> Asking: Follow-up
    Asking --> Failed: Request fails
    Failed --> Asking: Retry
```

- [ ] AI label is visible.
- [ ] Missing context triggers a question when needed.
- [ ] Follow-up retains relevant context.
- [ ] Error and retry states work.
- [ ] No response is presented as guaranteed professional advice.

## 06 · Search and filter pattern

**Farmer's question:** “Can I narrow this list to the result I need?”

1. Accept a query or selected filter.
2. Update the visible results.
3. Show active filters clearly.
4. Allow an individual filter or all filters to be cleared.
5. Explain when no results match.

- [ ] Search is functional, not decorative.
- [ ] Filters affect actual results.
- [ ] Clear/reset works.
- [ ] Empty results explain how to recover.

---

## Reusable screen-review checklist

Copy this into a pull request or screen review:

- [ ] User task is clear.
- [ ] Required content is present and labelled.
- [ ] Source, date, location and units are shown where relevant.
- [ ] Primary action works.
- [ ] Loading, empty, error and unavailable states are covered.
- [ ] Mobile and regional-language layouts are checked.
- [ ] Keyboard and assistive-technology behaviour is considered.
- [ ] Unverified assumptions are documented.
