# Motion & interaction feedback
### Motion should explain what just happened.

Animation can make AgriPulse feel responsive, but it must never delay a farmer who is trying to check a price, understand an alert or contact an expert.

## Motion principles

- **Purposeful:** use motion to show state change, hierarchy or cause and effect.
- **Brief:** keep feedback quick; do not turn routine actions into a presentation.
- **Consistent:** the same action should behave similarly across screens.
- **Interruptible:** essential content must remain available without animation.
- **Accessible:** respect reduced-motion preferences.

## Motion pattern catalogue

| Pattern | Appropriate use | Avoid |
|---|---|---|
| Press feedback | Button or card interaction | Large bounce or long scale effect |
| Expand / collapse | Additional report details | Hiding essential content behind motion |
| Navigation transition | Moving between related views | Slow full-screen animation |
| Loading feedback | Search, report or AI response | Fake progress or false completion |
| Success feedback | Saved preference or completed action | Confirmation before the action succeeds |
| Attention cue | A new important status | Flashing or repeated pulsing |

## State sequence

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Loading: User starts action
    Loading --> Success: Action confirmed
    Loading --> Error: Action fails
    Error --> Loading: User retries
    Success --> Idle: User continues
```

## Implementation rules

- Do not use autoplaying decorative motion for essential screens.
- Do not flash, rapidly pulse or continuously move important content.
- Keep loading feedback tied to a real operation.
- Never show success until the action has actually succeeded.
- Avoid parallax or large movement that makes reading difficult.
- Provide an equivalent static state when reduced motion is enabled.

## Motion specification template

| Property | Decision |
|---|---|
| Trigger | What user action or system event starts it? |
| Purpose | What does the motion communicate? |
| Duration | Record selected/verified value |
| Easing | Record selected/verified curve |
| Reduced motion | What is the static alternative? |
| Failure behaviour | What happens if the operation fails? |

## Review checklist

- [ ] Every animation has a clear purpose.
- [ ] The action remains understandable without motion.
- [ ] Loading and success reflect real system states.
- [ ] Reduced-motion settings are respected.
- [ ] Motion does not block reading or delay the next task.
