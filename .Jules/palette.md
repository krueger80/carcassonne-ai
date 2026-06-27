## 2024-06-27 - Icon-only Buttons Need ARIA Attributes
**Learning:** Found an icon-only button without an ARIA label. Added `aria-label`, `aria-expanded`, and `aria-haspopup` to improve screen reader accessibility. Also added `aria-hidden="true"` to the internal SVG icon to prevent redundant announcements.
**Action:** When adding or reviewing icon-only buttons, ensure they have proper ARIA attributes to describe their function and state to screen readers.
