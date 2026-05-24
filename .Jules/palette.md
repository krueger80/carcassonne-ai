
## $(date +%Y-%m-%d) - Accessible Toggle Menus
**Learning:** Expanding toggle menus need robust ARIA associations (`aria-controls`, `aria-expanded`) and screen reader-friendly labels to be accessible. Icon-only buttons should hide their internal SVGs with `aria-hidden="true"`.
**Action:** Always link expandable containers with their toggle buttons using `id` and `aria-controls`. Hide purely decorative interior SVGs to prevent noisy screen reader announcements.
