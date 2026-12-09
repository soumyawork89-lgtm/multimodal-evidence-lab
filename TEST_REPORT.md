# v6.0 functional checks
Chromium via Playwright, embedded HTML and local-storage adapter (direct file navigation blocked in test environment). No JavaScript errors in tested paths.

- Live exact-match comparison: মেরম → recorded Goat.
- Incomplete word মের্ম + ঘাস খাচ্ছে → ACCEPT Goat; exact-match comparison: no match.
- মেরম + ডিম পাড়ছে + visual মুরগি + gloss ছাগল → UNRESOLVED; exact-match comparison returns Goat.
- Invented form ঝুমঝুমকা → UNRESOLVED, sequential contextual question.
- Invented form + ঘাস খাচ্ছে → UNRESOLVED, visual follow-up.
- Add independently observed label ছাগল → tentative Goat concept, lexical decision remains UNRESOLVED.
- হেঁন্দে → recorded Black.
- Skip question → next unused clue.

Tests demonstrate UI and decision behavior in constructed scenarios. No natural-data accuracy claim, native storage persistence or live GitHub deployment tested. Seed forms remain provisional. Existing simulation controls retained, not rerun for this update.

## v6.1 interface regression
Chromium with storage adapter: three visible public navigation buttons; all six research pages reachable via the menu; menu closes on selection and Escape; desktop and 390px mobile navigation checked. Exact Bengali lookup, approximate-form contextual inference, conflicting clues, unknown-word sequential questioning and tentative-concept output passed. Comparison collapsed for ordinary lookup and expanded for demonstrations. No JavaScript errors observed. Direct file navigation was blocked by the test environment; live GitHub deployment and native persistence remain unverified.
