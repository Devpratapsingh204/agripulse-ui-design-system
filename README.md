# AgriPulse AI — UI Design System

A design-system and implementation reference for the AgriPulse AI farmer-support interface, based on the [CA3 interactive Figma prototype](https://www.figma.com/proto/fs78fm8kNAoyHuYmTJqiZM/AgriPulseAI-%E2%80%93-CA3-Interactive-Prototype?node-id=3-2&starting-point-node-id=3%3A2).

## What this repository contains

- A reusable agent skill for working with the AgriPulse interface
- Documentation for design tokens, components, responsive behaviour, motion and accessibility
- A map of the prototype's main screens and user journeys
- Implementation patterns and a checklist for keeping the interface consistent

## Product scope

AgriPulse AI is a farmer-oriented support experience. The prototype covers these areas:

- Home / Today's Pulse
- Crop Care
- Mandi & Market
- Local Experts
- Soil Health
- Ask AgriPulse AI
- Government Schemes
- Farmer profile and related account screens

The design should make practical actions easy to find: checking crop guidance, understanding soil information, comparing mandi prices, reaching local experts and getting help from the AI assistant.

## Source of truth

The Figma prototype is the visual reference. This repository does **not** claim to contain a complete export of the original Figma assets or exact design tokens. Add verified values only after inspecting the editable Figma design file. Do not guess colour hex codes, font names, spacing values or component dimensions.

## Repository map

```text
.
├── SKILL.md
├── design-system/
│   ├── colors.md
│   ├── typography.md
│   ├── spacing.md
│   └── components.md
├── guidelines/
│   ├── responsive-design.md
│   ├── animations.md
│   └── accessibility.md
├── references/
│   └── figma-source.md
└── examples/
    └── component-patterns.md
```

## Working with this system

1. Check the Figma source before changing an established screen.
2. Reuse documented tokens and components rather than creating near-duplicates.
3. Keep navigation and calls to action connected to real destinations.
4. Make farmer-facing information readable, scannable and clear on mobile.
5. Verify every interaction, empty state, loading state and error state.
6. Update the relevant documentation when a shared pattern changes.

## Status

This repository starts as a documentation and implementation-guidance foundation. It is not a deployed frontend application, and it does not yet include exported Figma images, fonts or source components.
