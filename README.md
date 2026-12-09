# Multimodal Evidence Lab v4.0

**Words beyond the corpus** — an interactive, evidence-seeking lexical inference prototype for Koda.

Developed by Dr. Soumya Sankar Ghosh, VIT Bhopal University. Funded by the Indian Council of Social Science Research (ICSSR), New Delhi, Major Research Project No. 101/2024-25/ICSSR/RP/MJ/GEN.

## Deploy
Upload the extracted files to the root of your existing GitHub Pages repository, replacing `index.html`. In Settings > Pages, deploy from the `main` branch and `/ (root)`. The HTML contains the seed inventory, styles and JavaScript; it does not need external libraries or a server-side API. Existing locally saved vocabulary and settings are retained by design. Export your database before updating or clearing browser data. Publish field vocabulary only if cleared for public release.

## Guided inference
1. Open Explore words. Enter a Koda form, for example `merm` (constructed variation of `merom`).
2. The app withholds an inference until usable form and meaning evidence are available. An exact recorded match may be inspected separately; it is not accepted as multimodal inference. Possible spellings are not asserted to be confirmed forms.
3. Answer the neutral follow-up question with independently observed information, e.g. context `grazing`. Do not copy a recorded meaning back into the evidence fields.
4. Alternatively, add visual evidence (colour sample, average RGB from a colour image, manually observed object label, or enrolled photo comparison), context, or a cross-lingual gloss. Clues can be omitted. The app evaluates the available evidence and returns ACCEPT or UNRESOLVED. Change clues and rerun; previous output is invalidated when the inputs change.
5. If still unresolved, correct an uncertain input, add another independent clue, or leave the result unresolved. Add field knowledge opens the editor for manual recording; no inferred word or meaning is automatically added to the lexicon.

## What corresponds to the paper
The application implements candidate-specific normalized string similarity, colour matching, contextual associations, gloss similarity, evidence availability, reliability-weighted support intervals, disagreement adjustment and the separation-based acceptance rule. It uses the reported four channel reliability weights and decision settings. Initial interval half-width is an implementation choice, not a statistically calibrated confidence interval. The speech module is reserved for future isolated-word reference enrollment; authentic Koda audio is not bundled.

The adaptive follow-up question ranks currently unused channels by candidate metadata coverage, distinctiveness and reliability, with a usability preference for contextual or visual information rather than a translation. It does not invent evidence, train a language model or autonomously discover undocumented words. The live interface adds a conservative minimum raw support threshold of 0.50 for at least one available channel in each of the form and meaning groups. This is a prototype safeguard, not the manuscript's reported decision rule. The original fusion function remains unchanged, and the controlled-test module evaluates that original rule rather than the extra live safeguard. Exported live results include the inputs, settings, scores, interval results, and whether the safeguard withheld the decision.

## Visual references (optional)
The image tool works locally. For colour terms, the colour image input extracts the average RGB. For non-colour reference matching, enroll labelled reference photographs for every candidate in an independently selected domain. The app compares a 64-bin RGB histogram and 4-by-4 spatial RGB averages with enrolled exemplars. It is a lightweight appearance matcher, not a general object classifier. Similar-looking scenes, cropping and lighting may confound it; its scores and reliability have not been separately calibrated. No authentic reference photographs are bundled. Only numerical features are saved in the browser; export the lexicon JSON to back them up.

## Lexical data and limitations
The manuscript colour terms and the provisional readings from the full handwritten sheet are retained. Ambiguous unreadable entries remain in the review queue. The semantic cue associations and colour prototypes were constructed for this prototype; they are not documented field observations. The system performs closed-set lexical inference, not open-vocabulary discovery. Database entries may be added or corrected after independent speaker/researcher verification. Browser-local edits are not automatically shared across users or committed to GitHub.

## Verification
See TEST_REPORT.md for browser checks. Controlled simulations and synthetic image checks are software demonstrations, not estimates of accuracy on natural Koda data. Deployment and native browser storage were not tested because browser navigation is blocked in the test environment; a storage adapter was used instead.
