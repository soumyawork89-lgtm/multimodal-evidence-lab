# v7.2 functional test report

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
