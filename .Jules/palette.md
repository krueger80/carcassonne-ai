## 2024-05-24 - Accessibility attributes on icon-only interactive elements
**Learning:** Purely functional or decorative elements within interactive controls (like a `<svg>` inside a `<button>`) must be explicitly hidden from screen readers using `aria-hidden="true"` to prevent redundant or confusing announcements, while the parent element is given a descriptive `aria-label`.
**Action:** Always check the contents of icon-only buttons. Apply `aria-label` to the button itself, and ensure any inner visual elements (SVG, icon font span) have `aria-hidden="true"`.
