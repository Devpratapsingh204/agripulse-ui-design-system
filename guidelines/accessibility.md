# Accessibility & inclusive use
### Make the important task usable by more people, in more conditions.

Farmers may use AgriPulse outdoors, on small screens, with changing light, limited connectivity or regional-language content. Accessibility needs to be considered in the component design, not added after the screen is finished.

## Four areas to review

### 1. Visual access
- Maintain sufficient text and control contrast.
- Do not use colour as the only way to communicate status.
- Support text resizing and browser zoom.
- Keep essential metadata readable.
- Provide meaningful alternative text for informative images; mark decoration as decorative.

### 2. Keyboard and input
- Make every action reachable by keyboard.
- Show a visible focus indicator.
- Keep focus order aligned with the reading order.
- Use semantic buttons, links, labels and form controls.
- Do not make hover the only way to reveal an action.

### 3. Content and language
- Use plain, direct labels.
- Explain technical terms and abbreviations.
- Identify units, dates and locations beside numeric information.
- Check supported regional-language glyphs and wrapping.
- Do not rely on icons alone when their meaning may be unclear.

### 4. Dynamic feedback
- Announce important validation errors and status changes to assistive technology.
- Associate errors with the relevant field.
- Preserve user input after recoverable errors.
- Do not announce every decorative update or excessive live content.

## Interaction review matrix

| Element | Accessibility expectation |
|---|---|
| Button | Name describes the action; keyboard activation works |
| Link | Destination is clear from its label or context |
| Search | Visible label, input purpose and clear action |
| Filter | Selected state is exposed and can be reset |
| Status | Text/icon communicates meaning beyond colour |
| Image | Useful alternative text or decorative treatment |
| Dialog | Focus moves into it, stays appropriately contained and returns |
| Dynamic result | Important update is announced without excessive noise |

## Test plan

<details>
<summary><strong>Keyboard-only pass</strong></summary>

- [ ] Navigate through all interactive controls with Tab and Shift+Tab.
- [ ] Activate controls with the expected keyboard key.
- [ ] Confirm focus is always visible.
- [ ] Check that dialogs and menus do not trap focus incorrectly.
- [ ] Confirm focus returns to a sensible place after closing an overlay.

</details>

<details>
<summary><strong>Visual and zoom pass</strong></summary>

- [ ] Check text and control contrast.
- [ ] Verify status is not communicated by colour alone.
- [ ] Increase text size and browser zoom.
- [ ] Check long labels and numeric values for clipping.
- [ ] Inspect the interface in bright and low-light conditions where practical.

</details>

<details>
<summary><strong>Content and assistive technology pass</strong></summary>

- [ ] Images have useful alternative text or are marked decorative.
- [ ] Form fields have programmatic labels.
- [ ] Errors are associated with the relevant controls.
- [ ] Important dynamic changes are announced.
- [ ] Reading order matches the visual hierarchy.
- [ ] Regional-language content renders and wraps correctly.

</details>

## Accessibility issue template

When reporting an issue, include:
- **Screen / component:**
- **User impact:**
- **Steps to reproduce:**
- **Expected behaviour:**
- **Observed behaviour:**
- **Viewport / assistive technology:**
- **Suggested correction:**
