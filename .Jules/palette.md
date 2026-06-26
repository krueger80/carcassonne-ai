## 2024-05-14 - Accessible Hamburger Menu Toggle
**Learning:** Expanding toggle buttons (like the hamburger menu in GameOverlay) often lack critical ARIA attributes out-of-the-box, making them opaque to screen readers which cannot infer state from visual changes.
**Action:** Always ensure toggle buttons that expand content explicitly set `aria-expanded`, link to the container via `aria-controls`, and include a descriptive `aria-label`, especially when the button content is purely visual (e.g. an SVG icon with `aria-hidden="true"`).
