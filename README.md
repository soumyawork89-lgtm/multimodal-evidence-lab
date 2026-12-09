# কোড়া কথা · KodaKotha v9.0 — Conversational Knowledge Discovery

This is the complete merged release of v7.6, v8.0 and v9.0. Replace the current GitHub Pages `index.html` with this standalone HTML file. No intermediate installation or repository rename is needed. The JSON and CSV files are reference exports, not runtime dependencies. Existing local-storage keys are retained. Export existing user records before replacing the site, and publish field vocabulary only with appropriate research clearance.

## What makes it different from exact-match retrieval?
Known entries retrieve documented meanings. Uncertain lexical forms can use the original reliability-weighted interval inference engine. Unknown forms trigger Bengali follow-up questions, accept mixed-language descriptions and may suggest a concept from a separate local concept catalogue. Local concept profiles contain no invented Koda mappings. New in v9.0: after supplying descriptive clues, users can optionally select “অনলাইনে ধারণা খুঁজুন” to generate candidate concepts dynamically through English and Bengali Wikipedia Action API search. The application displays matched description terms, a source excerpt and link, and a tentative interpretation or competing candidates. It can ask for further observations and search again. In the absence of supporting evidence it withholds a prediction or retains the observation for later review.

Online lookup sends extracted search terms only on an explicit click (the UI shows which terms will be sent); no audio, images, lexical database or full transcript is transmitted. Do not enter personal or sensitive information. The target lexical form is excluded from search terms. Internet access is required only for the external retrieval path. If unavailable, local inference remains usable. Wikipedia article retrieval is implemented using the public Action API with `origin=*`; source excerpts remain attributed to their source. No API key is necessary. API documentation: https://www.mediawiki.org/wiki/API:Search and https://www.mediawiki.org/wiki/Extension:TextExtracts.

The external layer is open-ended candidate retrieval and heuristic term-overlap ranking, not a general language model, calibrated probability model or guarantee of arbitrary concept discovery. Automatic external hypotheses require multiple matched terms, a score threshold and separation from competitors; ambiguous or explicitly negated input suppresses automatic external hypotheses. An external candidate is always a tentative concept, not a lexical ACCEPT. No new mapping becomes active without a recorded researcher/speaker confirmation. The original closed-set interval fusion engine and research controls are preserved; dynamic retrieval is a separate post-submission development, not part of the published simulation.

## Try these workflows
1. হেঁন্দে → documented black meaning.
2. মের্ম → answer ঘাস খাচ্ছে → evidence-supported goat inference.
3. ঝুমঝুমকা (invented form, not a Koda word) → It has four legs. → It has a long trunk and large ears. → tentative elephant from the independent local catalogue.
4. Another invented word → It tells time using the shadow cast by the sun. → select অনলাইনে ধারণা খুঁজুন. Sundial is a plausible candidate, subject to live retrieval and ranking. This workflow was tested using a mocked API response, not a live Wikipedia query.
5. Save a tentative association for verification; use Research tools / Lexical verification to record independent confirmation before adding it to the lexicon.

The public interface remains word-first, with animated bilingual cover, simple navigation, no public inventory statistics and no computational pipeline. Research tools preserve the field inventory, verification, comparative tests and future speech provision. Educational effectiveness, natural-data accuracy and general-purpose object recognition remain unvalidated.

Developed by Dr. Soumya Sankar Ghosh, VIT Bhopal University. Funded by the Indian Council of Social Science Research (ICSSR), New Delhi.

## v9.1 — Conversational response wording
Adds natural Bengali prediction sentences to the animated cover and live lexical and concept results. Exact lookup is explicitly described as documented; unknown-word concept hypotheses remain unverified. No inference algorithm changes or unified interval extension are included in this wording release.

## v9.2 — grammatical routing
Explicit adjective, verb, adverb, pronoun and particle cues route questions away from noun categories. A small curated property inventory supports tentative adjective concepts. No fixed question count. External retrieval is optional, requires sufficiently descriptive terms and a user click, and is currently suppressed for explicitly non-noun inputs to prevent entity misclassification. Non-noun semantic coverage is limited; no complete POS-aware external inference engine is claimed.

## v9.3 — four binary replies
After four consecutive standalone affirmative/negative replies (including mixed yes/no and Bengali equivalents), evaluate accumulated evidence using existing decision rules; stop repetitive questioning. A binary reply to an open question is logged but not treated as semantic evidence. If unresolved, permit an optional descriptive clue, consent-based external retrieval when eligible, or verification. A nonbinary reply or new session resets the streak; undo recalculates it. No forced lexical prediction or lowered confidence threshold.

## v9.4 — automatic OOV escalation
After four consecutive Bengali/English binary replies, unresolved local inference automatically initiates external semantic candidate retrieval if sufficiently descriptive search terms exist and the on-screen automatic online search switch is enabled (default on). The notice appears before lexical input; users can turn automatic external retrieval off. Only selected descriptive query terms, not the unknown Koda input as such or a complete transcript, are sent to Wikipedia. Avoid entering private information. No network query is made for bare yes/no replies to open questions or grammatical-category labels alone. Known local predictions take priority. Non-noun retrieval is enabled at the checkpoint, but Wikipedia articles are not treated as verified grammatical-class matches; users may inspect/select tentative candidates. Negative observations and insufficient evidence inhibit automatic external concept acceptance. New Koda mappings remain unverified. This is a post-submission prototype extension, not a fully unified implementation of the paper's interval model.
