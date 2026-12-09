# KodaKotha (কোড়া কথা) v7.5
ICSSR-funded research prototype — Dr. Soumya Sankar Ghosh, VIT Bhopal University.

## Deployment
Replace index.html in the existing GitHub Pages repository. It is standalone. The remaining files document the seed inventory and tests. Publish only field data cleared for release. Lexical edits and verification records are stored on the device; export them from Research tools to transfer or back them up. This is not a shared multi-user database.

## Public use
The three public pages remain Home, Explore words and How it works. Enter Bengali-script Koda or Roman forms. Exact word-only lookup retrieves a recorded meaning; independent clues activate lexical inference. Unknown forms lead to follow-up questions. Possible semantic concepts are not accepted lexical mappings. Both requested repetitive provenance sentences have been removed from results and packaged data. Provenance remains in research records, and existing field forms are not automatically speaker-verified.

## Research extensions
- Feature-class-weighted edit distance (rule-based approximation, not an acoustic model).
- Bengali/English clause and attribute matching, including limited negation and multi-clue descriptions. Not unrestricted semantic understanding.
- Adaptive attribute questions use weighted binary entropy and candidate coverage. Multiple answers contribute to the contextual channel, not independent modalities. Users can skip a question.
- Live evidence-quality-dependent support widths; heuristic and not statistically calibrated. Original fixed-width decision function retained for controlled reference testing.
- Comparative benchmark: exact retrieval, approximate form matching, point fusion, point fusion with abstention, paper-style interval fusion, adaptive-width fusion, and a scripted oracle-question extension. The first six use the same synthetic observations; the seventh receives up to three additional synthetic attribute answers. Report coverage, selective accuracy, false commitment and mean questions. The benchmark uses original form similarity scores as a common input, not a test of phonological feature-model improvements.
- Unknown-word observations can be sent to the review queue. Nothing is added automatically. A researcher must enter a confirmed meaning and independent confirmation record to add a lexical mapping. Raw contextual/visual clues are not automatically enrolled as verified cues. The system cannot authenticate a speaker or confirmation record. Manual lexicon editing remains available for documented vocabulary.
- Saved pre-verification predictions can be compared to subsequent confirmed concepts. The review sample is not an independent test set. Reliability estimates use top-score correctness and a small prior; at least 20 reviewed cases per channel are required before optional application. No such field observations are bundled.
- Photo-reference matching and RGB processing retained; no general object recognition. Speech enrollment remains a future provision.

These features are post-paper prototype extensions, not results reported in the submitted manuscript. Natural Koda speech, natural images, speaker-verified evaluation, calibration and independent comparison are outstanding. GitHub deployment and native local-storage persistence have not been tested here.

## v7.2 — Bengali–English conversational edition

Enter the target Koda lexical form in Bengali script or Roman transcription. Describe the observation in Bengali, English or a combination, using words, phrases or sentences. Examples: `grazing`, `এটা grass খায়`, `It eats grass, চারটি পা আছে`. The conversation retains multiple answers; typed yes/no, uncertainty (`জানি না`, `not sure`), correction (`সংশোধন: ...`, `correction: ...`) and undo are supported. An unknown form may receive a tentative concept only when independent semantic evidence converges. A confirmed lexical mapping still requires independent review. Repeated contextual replies are one context channel, not multiple independent modalities.

The parser is a local bilingual rule/attribute matcher, not unrestricted multilingual natural-language understanding. It handles selected inflections, synonyms, code-switched patterns and simple clause-local negation. It cannot translate arbitrary sentences in Koda, reliably handle all complex negation or discourse, or infer meanings outside the knowledge base. Keep the target lexical form distinct from the free-text description. Prior paper simulation and verification tools remain available. GitHub deployment is not performed by this package.

## v7.3 — Word-first conversation and Koda education
The initial search now shows only the lexical-form field; descriptions are collected during follow-up dialogue. Advanced observation editing is hidden from normal search and can be opened only through explicit review or visual-upload actions. Known words can also enter a conversation through Add clues. The landing page and How it works describe potential teacher-guided vocabulary exploration and home-language learning. These are intended educational uses, not demonstrated learning outcomes.

## v7.5 — Cleaner dialogue
Removed the standalone clue expander from the public search. Follow-up questions remain active; requested evidence editing can be closed.

## v7.5 — Unknown-word notice
An unmatched word first displays a bilingual Word not found notice, followed by the existing adaptive dialogue. Exact matches and ambiguous recorded entries are handled separately.

## Bilingual cover and first message
The Bengali/English cover includes original inline SVG conversation and educational illustrations and an explicitly illustrative sample dialogue. The first no-exact-match message is in Bengali and is displayed before the first question. The existing inference, verification, and language-learning functions are unchanged.

## v7.6 branding
KodaKotha is the public name. The warm bilingual cover has a replayable illustrative dialogue and supports reduced-motion preferences. Inference and stored database identifiers are retained from v7.5.
