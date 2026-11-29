# 🌾 AgriPulse AI
### A farmer-first interface system for clearer decisions, not prettier screens alone.

<p align="center">
  <a href="https://www.figma.com/proto/fs78fm8kNAoyHuYmTJqiZM/AgriPulseAI-%E2%80%93-CA3-Interactive-Prototype?node-id=3-2&starting-point-node-id=3%3A2"><img src="https://img.shields.io/badge/Figma-Explore%20prototype-7B61FF?style=for-the-badge&logo=figma&logoColor=white" alt="Explore Figma prototype"></a>
  <img src="https://img.shields.io/badge/Project-Design%20system-0F766E?style=for-the-badge" alt="Design system">
  <img src="https://img.shields.io/badge/Status-Documentation%20foundation-EA580C?style=for-the-badge" alt="Documentation foundation">
</p>

AgriPulse AI brings crop guidance, market information, soil reports, local expertise and AI-assisted help into one farmer-oriented experience. This repository is the working design reference for keeping those experiences consistent, understandable and useful across screens.

> **The design question behind every screen:** Can a farmer understand what this information means, decide what to do next, and trust where the information came from?

---

## Start here

| I want to… | Open |
|---|---|
| Understand the product and its principles | [Product & UX principles](#-product-at-a-glance) |
| See how the main journeys connect | [User journey map](#-how-the-product-connects) |
| Build or review a screen | [Implementation playbook](#-implementation-playbook) |
| Check reusable UI patterns | [Component library guide](design-system/components.md) |
| Review colours, type and layout | [Design foundations](#-design-foundations) |
| Work with the AI design instructions | [SKILL.md](SKILL.md) |
| Verify what came from Figma | [Figma source notes](references/figma-source.md) |

## 🌱 Product at a glance

AgriPulse is organised around real farmer tasks, not around a collection of unrelated feature pages.

| Product area | Farmer's question | Intended next step |
|---|---|---|
| **Today's Pulse** | What needs my attention today? | Open a relevant crop, market or local update |
| **Crop Care** | What is happening to my crop? | Review an issue and understand possible actions |
| **Mandi & Market** | Where can I compare prices? | Filter by commodity, location and market |
| **Soil Health** | What does my soil report tell me? | Understand measured values and next steps |
| **Local Experts** | Who can help me nearby? | Review verified expertise and contact options |
| **Ask AgriPulse AI** | Can someone explain this to me? | Ask a contextual question and follow up |
| **Government Schemes** | Which support programmes may apply? | Check official details and eligibility criteria |
| **Farmer profile** | Is my farm context correct? | Review and update personal/farm details |

## 🧭 How the product connects

The diagram describes the intended information architecture. It is a product map, not a claim that every route is already implemented.

```mermaid
flowchart TD
    A[Home · Today's Pulse] --> B[Crop Care]
    A --> C[Mandi & Market]
    A --> D[Soil Health]
    A --> E[Local Experts]
    A --> F[Ask AgriPulse AI]
    A --> G[Government Schemes]
    H[Farmer Profile] --> A
    B --> F
    C --> F
    D --> F
    E --> F
    G --> F
```

<details>
<summary><strong>Explore a typical farmer journey</strong></summary>

1. A farmer opens **Today's Pulse** and sees a relevant update.
2. They open the related feature, such as Crop Care or Mandi & Market.
3. The detail view explains the information, its date, location and source.
4. A clear action lets them compare, save, contact, or ask a follow-up question.
5. If the information is incomplete or unavailable, the interface says so rather than filling the gap with a guess.

</details>

## 🎨 Design foundations

The system separates **verified source tokens** from **proposed implementation guidance**. This matters: the repository must not invent Figma values and then present them as original design specifications.

| Foundation | Documentation | Current confidence |
|---|---|---|
| Colour roles | [colors.md](design-system/colors.md) | Exact values awaiting editable-file verification |
| Type hierarchy | [typography.md](design-system/typography.md) | Font and measurements awaiting verification |
| Spacing & layout | [spacing.md](design-system/spacing.md) | Exact values awaiting verification |
| Components & states | [components.md](design-system/components.md) | Behavioural guidance documented; component exports pending |
| Responsive behaviour | [responsive-design.md](guidelines/responsive-design.md) | Principles documented; breakpoints pending |
| Motion | [animations.md](guidelines/animations.md) | Interaction principles documented; timings pending |
| Accessibility | [accessibility.md](guidelines/accessibility.md) | Review criteria documented |

## 🧩 Repository map

```text
agripulse-ui-design-system/
├── README.md                         # Project entry point and navigation
├── SKILL.md                          # Instructions for AI-assisted design work
├── design-system/
│   ├── colors.md                     # Semantic colour roles and verification log
│   ├── typography.md                 # Type hierarchy and content rules
│   ├── spacing.md                    # Layout rhythm and responsive foundations
│   └── components.md                 # Reusable components, variants and states
├── guidelines/
│   ├── responsive-design.md          # Small-screen-first layout rules
│   ├── animations.md                 # Motion principles and reduced-motion rules
│   └── accessibility.md              # Inclusive interaction and review checklist
├── references/
│   └── figma-source.md               # Prototype scope, evidence and open questions
└── examples/
    └── component-patterns.md         # Farmer-task examples and acceptance criteria
```

## 🛠️ Implementation playbook

```mermaid
flowchart LR
    A[Inspect Figma] --> B[Identify user task]
    B --> C[Reuse or define component]
    C --> D[Build all states]
    D --> E[Connect real actions]
    E --> F[Test mobile and accessibility]
    F --> G[Update docs and evidence]
```

Before calling a screen complete, check:

- [ ] The primary task is obvious at first glance.
- [ ] Important information includes its unit, date, location and source where relevant.
- [ ] Every visible control has a real destination or action.
- [ ] Loading, empty, error, offline and success states are considered.
- [ ] The screen works with long text and a narrow viewport.
- [ ] AI-generated suggestions are distinguishable from verified facts.
- [ ] The related documentation and screenshots are updated.

## 🔎 Evidence and honesty

The reference prototype is available here:

**[Open AgriPulse AI — CA3 Figma prototype](https://www.figma.com/proto/fs78fm8kNAoyHuYmTJqiZM/AgriPulseAI-%E2%80%93-CA3-Interactive-Prototype?node-id=3-2&starting-point-node-id=3%3A2)**

The repository currently documents the prototype scope and design approach. It does **not** yet contain a complete export of Figma assets, editable components, verified token values or a deployed frontend. See [the source and verification log](references/figma-source.md) for what is known and what still needs inspection.

## 🗺️ Roadmap

- [x] Establish product areas and documentation structure
- [x] Document design principles and reusable UI guidance
- [x] Add user-journey and implementation diagrams
- [ ] Verify exact colour, typography and spacing tokens from editable Figma
- [ ] Capture screen-level references and export approved assets
- [ ] Add component anatomy, variants and state examples
- [ ] Implement the design system in the frontend
- [ ] Add visual regression and accessibility checks

## Contributing to the system

When a shared pattern changes, update its documentation in the same change. Include the reason, affected screens, states reviewed and a Figma or implementation reference. Prefer a small, traceable decision over an unexplained visual tweak.

---

<p align="center"><strong>AgriPulse AI · Design with clarity. Build with care. Verify before you claim.</strong></p>
