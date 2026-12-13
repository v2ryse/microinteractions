---
name: microinteractions
description: Use automatically whenever building or updating a website, landing page, web app, or web component from a Figma link, frame, prototype, screenshot, or exported mockup. Trigger for requests to copy the UX, match a Figma design 1-to-1, or translate Figma into code even if motion is never mentioned. Also use for explicit microinteraction requests. Exclude static design reviews and unrelated code changes.
---

# Microinteractions

Preserve the design at rest. Inspect component variants and prototype transitions alongside the site's existing components and motion tokens. Follow explicit user constraints first, then reproduce specified states, durations and easing. Fill gaps with subtle feedback that fits the brand. Clearly distinguish inferred motion from verified design details.

## Implement feedback in shared components

- For primary buttons lacking a specified hover, start with Ripen's 2px lift and 90% brightness over 180ms with CSS ease. Apply transitions on the base control for smooth reversal. Adapt for contrast and existing transforms.
- For links, prefer a color or underline change. For clickable cards, use a modest border or shadow change. Keep static content still. Avoid stacking effects on a card and its children.
- Give presses immediate feedback on touch and mouse. Keep focus visible for keyboard users. Prevent disabled or busy controls from responding to presses. Preserve button dimensions while loading and only show success when the action succeeds.
- Tie toggle, disclosure and menu feedback to actual open or selected state. Keep content accessible without hover. Respect reduced motion by removing nonessential movement while retaining visible state changes.
- Reuse existing CSS or motion primitives. Transition only the properties that change. Avoid layout shifts, delays before actions and new dependencies for basic feedback.

Adapt this example to the project's selectors and tokens.

```css
.cta { transition: transform 180ms ease, filter 180ms ease; }
.cta:focus-visible { outline: 2px solid currentColor; outline-offset: 3px; }
@media (hover: hover) and (pointer: fine) {
  .cta:enabled:hover { transform: translateY(-2px); filter: brightness(.9); }
}
.cta:enabled:active { transform: translateY(0); filter: brightness(.85); transition-duration: 80ms; }
@media (prefers-reduced-motion: reduce) {
  .cta, .cta:enabled:hover, .cta:enabled:active { transform: none; transition: none; }
}
```

Use this selector example for native buttons. Adapt it for links and custom controls. Check focus ring contrast against the surrounding surface.

## Verify

Compare the resting page with the reference at desktop and mobile sizes. Test hover in and out, quick repeat presses, keyboard focus and activation, touch without sticky hover, disabled controls and reduced motion. Check for flicker, clipping, shifting neighbors and broken actions. Fix issues and report any untested states briefly.
