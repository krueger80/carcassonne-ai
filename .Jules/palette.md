## 2026-05-21 - Add ARIA Labels to Icon-Only Buttons
**Learning:** Discovered icon-only buttons in GameBoard.tsx relying solely on title attributes for accessibility, which is insufficient for screen readers.
**Action:** Replaced title with aria-label for accessibility on icon-only buttons (zoom controls, reset view, territory overlay toggle) across components.
