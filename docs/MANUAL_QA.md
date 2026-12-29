# Aster Manual QA Checklist

**Status:** Not yet completed. This document is a test plan, not evidence of a passed manual QA run.

Use the published Aster site: https://matteojose3112-bit.github.io/aster/

## Test record

Record the actual date, browser/version, operating system, device or viewport, and result for each section. Use only public portfolio content; do not include account tokens, private browser data, or other secrets in screenshots.

| Area | Environment / details | Result | Notes |
| --- | --- | --- | --- |
| Desktop layout and navigation |  | Not tested |  |
| Tablet layout and navigation |  | Not tested |  |
| Mobile layout and navigation |  | Not tested |  |
| Keyboard-only operation |  | Not tested |  |
| Rendered contrast and focus visibility |  | Not tested |  |
| Screen-reader labels and landmarks |  | Not tested |  |
| Project and contact destinations |  | Not tested |  |
| Reduced-motion behavior |  | Not tested |  |

## 1. Desktop, tablet, and mobile

- [ ] Open the live site at desktop, tablet, and narrow mobile widths.
- [ ] Confirm all sections remain readable and do not introduce horizontal overflow.
- [ ] Check that headings, cards, project links, experience entries, and contact links do not overlap or clip.
- [ ] Confirm the mobile navigation opens, closes, and exposes the expected links.
- [ ] Confirm the page remains usable at 200% browser zoom.

## 2. Keyboard operation

- [ ] Navigate the complete page using Tab and Shift+Tab only.
- [ ] Confirm the skip-to-content link appears on focus and moves focus to the main content.
- [ ] Confirm every interactive link/control has a visible focus indicator.
- [ ] Confirm mobile navigation can be opened and closed from the keyboard.
- [ ] Confirm Escape closes the mobile menu and returns focus to its toggle, where applicable.
- [ ] Confirm focus order follows the visible reading order and no hidden menu item remains in the tab sequence.

## 3. Contrast and visual accessibility

- [ ] Check rendered text against its actual background; source-level color calculations alone are not a pass.
- [ ] Check muted text, small text, links, buttons, active states, and focus indicators.
- [ ] Confirm information is not communicated by color alone.
- [ ] Confirm content remains understandable with reduced motion enabled.

## 4. Screen reader and semantics

- [ ] Confirm the page exposes a clear document title and meaningful heading hierarchy.
- [ ] Confirm header, navigation, main, section, and footer landmarks are announced appropriately.
- [ ] Confirm project cards and contact links have meaningful accessible names.
- [ ] Confirm mobile-menu state changes are understandable to assistive technology.
- [ ] Check for unlabeled controls, duplicate announcements, or decorative content announced as meaningful.

## 5. Links and interaction

- [ ] Open each project repository and live-demo link.
- [ ] Open email, LinkedIn, GitHub, Upwork, and Fiverr contact links.
- [ ] Confirm links open the intended destinations and no retired project links remain.
- [ ] Confirm any external-link behavior is clear and consistent.

## 6. Reduced motion and browser console

- [ ] Enable the operating system/browser reduced-motion preference and reload the page.
- [ ] Confirm decorative animation and custom cursor behavior are reduced or disabled as intended.
- [ ] Check the browser console for runtime errors and failed asset requests during navigation.

## Completion standard

Only mark a section as passed after performing it in the stated environment. Record failures with reproducible steps and a screenshot where useful. Do not describe Aster as having completed manual responsive or accessibility QA until all applicable checks have been performed and the results are recorded here.

