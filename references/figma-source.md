# Figma source & evidence log
### What we have observed, what is still unknown, and how to verify it.

## Source

**Prototype:** [AgriPulseAI — CA3 Interactive Prototype](https://www.figma.com/proto/fs78fm8kNAoyHuYmTJqiZM/AgriPulseAI-%E2%80%93-CA3-Interactive-Prototype?node-id=3-2&starting-point-node-id=3%3A2)

The prototype is the visual and journey reference currently available to this repository. For exact design-token extraction and editable component inspection, use the source Figma Design file rather than relying on prototype playback alone.

## File structure observed

| Page | Role |
|---|---|
| `01 · Foundations + Components` | Design foundations and reusable component area |
| `02 · Wireframes` | Structure and early layout exploration |
| `03 · Final UI + Prototype` | Final interface and interactive prototype |

## Product areas observed

- Home / Today's Pulse
- Crop Care
- Mandi & Market
- Local Experts
- Soil Health
- Ask AgriPulse AI
- Government Schemes
- Farmer profile and related account screens

## Evidence boundary

| Item | Current status | What is needed to verify |
|---|---|---|
| Page names | Observed | No further verification needed for this note |
| Product areas | Observed in prototype scope | Screen-by-screen inventory |
| User journeys | Partially represented by prototype | Test each prototype connection |
| Exact colour values | Not verified | Editable styles / variables |
| Font family and scale | Not verified | Text styles and rendered inspection |
| Spacing and radii | Not verified | Component properties and measurements |
| Responsive breakpoints | Not verified | Responsive source frames or implementation |
| Original images and icons | Not exported here | Approved asset export |
| Reusable component definitions | Not exported here | Editable component inspection |

## How to extract the real design system

1. Open the editable Figma Design file with permission to inspect it.
2. Visit **01 · Foundations + Components**.
3. Inspect published variables, colour styles, text styles and effects.
4. Open representative components and record variants, properties and states.
5. Inspect **02 · Wireframes** to understand structure and **03 · Final UI + Prototype** to understand intended composition.
6. Record the exact Figma page, frame, node or variable reference beside each extracted value.
7. Compare the extracted token with the rendered screen before marking it verified.

## Screen inventory template

| Screen | Entry point | Main task | Primary action | Exit / next screen | Verified |
|---|---|---|---|---|---|
| Today's Pulse | Home | Review relevant updates | Open an update | Related feature | [ ] |
| Crop Care | Home / navigation | Understand crop issue | View guidance | AI / detail | [ ] |
| Mandi & Market | Home / navigation | Compare market prices | Filter / open market | Market detail | [ ] |
| Soil Health | Home / navigation | Interpret soil report | View report | Parameter detail | [ ] |
| Local Experts | Home / navigation | Find local support | View/contact expert | Expert detail | [ ] |
| Ask AgriPulse AI | Home / feature entry | Ask a contextual question | Send question | Follow-up | [ ] |
| Government Schemes | Home / navigation | Explore support options | View official details | Scheme detail | [ ] |
| Farmer profile | Profile entry | Review farm context | Edit details | Saved profile | [ ] |

## Evidence update log

| Date | Change | Evidence / reference | Owner |
|---|---|---|---|
| Initial documentation | Recorded prototype pages and product scope | Figma prototype link above | Project team |

<details>
<summary><strong>Do not mark these as complete until evidence exists</strong></summary>

- [ ] Exact colour palette extracted
- [ ] Typography styles extracted
- [ ] Spacing, radius and effect values extracted
- [ ] Component variants and states inspected
- [ ] Main prototype links tested end to end
- [ ] Approved image/icon assets exported
- [ ] Responsive behaviour documented

</details>

**Important:** This repository is a design-system documentation project, not a Figma export or deployed frontend. Unknown values are intentionally left unknown.
