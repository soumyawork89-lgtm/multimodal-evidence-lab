# v7.3 functional test report

Browser: Chromium headless, Playwright, inline page with in-memory storage adapter. Direct file navigation blocked by environment policy, so native storage persistence and GitHub hosting were not verified.

| Target | Description / additional evidence | Result |
|---|---|---|
| মের্ম | It eats grass, চারটি পা আছে | ACCEPT goat |
| মের্ম | এটা grass খায় | ACCEPT goat |
| মের্ম | grazing | ACCEPT goat |
| মেরম | It does not eat grass | UNRESOLVED |
| মেরম | এটা grass খায় না | UNRESOLVED |
| হাকু | It swims in water এবং জলে থাকে; gloss fish | ACCEPT fish |
| সিতা | It barks at night | ACCEPT dog |
| পুসি | বাড়িতে থাকে and meows | ACCEPT cat |
| হেঁন্দে | coal এর মতো কালো | ACCEPT black |
| ঝুমঝুমকা | It eats grass, চারটি পা আছে; visual label I saw a goat / ছাগল | Tentative goat; no lexical ACCEPT |
| মেরম | It lays eggs; visual a hen; gloss goat | UNRESOLVED |
| ঝুমঝুমকা | maybe goat or dog | UNRESOLVED |

The unknown-word string is invented for testing. The UI was exercised through three submitted responses: `It eats grass`, `চারটি পা আছে and it has horns`, `I saw a goat / ছাগল`. Context accumulated across turns, a tentative concept was returned after independent visual-label evidence, and undo removed that evidence and the tentative concept. The existing verification queue was tested using a synthetic confirmation record (not genuine speaker validation). Seven-model synthetic benchmark completed. Exact lookup, original incomplete-form and conflict regression cases also passed. No JavaScript page errors were observed. These are functional checks, not empirical accuracy measurements.

## v7.3 regression and UI checks
All 12 v7.2 test cases and the three-turn dialogue/undo sequence were rerun successfully. New UI assertions passed for hidden initial context editor, direct Bengali word lookup, Add clues conversation from recorded BLACK and GOAT, mixed-language contextual inference, editing prior observations, clearing clues on new lexical input, visible education description, and narrow mobile viewport without horizontal overflow. No JavaScript page errors. These tests used the same storage adapter; they do not establish speaker validation or educational effectiveness.

## v7.4 UI regression
Chromium with in-memory storage adapter: normal search hides the standalone advanced evidence section; known word lookup, contextual dialogue, review and close, new word reset, unknown word conversation and mobile layout passed. No JavaScript errors. GitHub deployment and native storage persistence remain unverified.

## v7.5 bilingual cover and dialogue checks
Chromium headless with the existing in-memory storage adapter: both inline illustrations and Bengali/English cover text visible; no-match Bengali notice visible above the first question; duplicate initial output card hidden in ordinary search; known BLACK and GOAT lookup, conversational inference, clue review, reset, mobile no-overflow and subsequent conversation passed. The v7.2 conversation test was rerun: three-turn mixed-language dialogue returned tentative goat, undo removed the concept; no JavaScript page errors. No live GitHub deployment, native storage persistence or educational efficacy testing.

## v7.6 branding regression
Chromium with an in-memory storage adapter: animated message reveal and replay verified; Bengali unknown notice precedes the first follow-up; known black and goat lookup, contextual inference, clearing old clues, review controls and mobile search width checks passed without JavaScript exceptions. Existing inference algorithm and data are unchanged. Native file navigation is blocked by the test environment; actual GitHub deployment and persistence were not tested.
