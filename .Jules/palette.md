## 2026-06-12 - Added ARIA attributes to Main Menu Toggle
**Learning:** Icon-only buttons for critical functionality like the main menu require `aria-label`, `aria-expanded`, and `aria-controls` properties for screen readers, and the inner `<svg>` element requires `aria-hidden='true'` to avoid redundancy.
**Action:** Always ensure UI toggle components are mapped to a descriptive localized label and correctly manage their expanded state and controlled elements.
