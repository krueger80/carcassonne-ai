
## 2024-05-19 - Hamburger Menu Button Accessibility
**Learning:** Icon-only hamburger menu buttons control expandable state but often lack ARIA attributes in this application's components, which degrades accessibility for screen readers. Toggle buttons need aria-expanded to indicate their state, aria-label to explain their purpose, and decorative SVGs should have aria-hidden="true".
**Action:** When implementing icon-only buttons that toggle UI elements, ensure they have `aria-label`, `aria-expanded={isOpen}`, and set `aria-hidden="true"` on the internal SVG to provide a complete and accessible interaction for screen readers.
