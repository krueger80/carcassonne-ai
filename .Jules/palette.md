## 2024-05-24 - Accessibility for Icon-Only Dropdowns
**Learning:** When adding ARIA labels to icon-only buttons that control dropdowns (like hamburger menus), it's crucial to not just add `aria-label`, but also `aria-expanded` and `aria-controls` linked to the dropdown's `id`. This provides a complete and correct experience for screen readers.
**Action:** Always link the button to its controlled container using `aria-controls` and manage its expanded state with `aria-expanded` in addition to providing an `aria-label` and hiding inner SVG decorations with `aria-hidden="true"`.
