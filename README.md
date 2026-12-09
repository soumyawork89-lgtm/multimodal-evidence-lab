# Multimodal Evidence Lab — Paper 636

GitHub Pages edition, v2.2. Dr. Soumya Sankar Ghosh, VIT Bhopal University.

## Funding
Supported by the Indian Council of Social Science Research (ICSSR), New Delhi, under the Major Research Project scheme (Project No. 101/2024-25/ICSSR/RP/MJ/GEN).

## Publish
1. Create a public GitHub repository named `multimodal-evidence-lab`.
2. Extract the ZIP and upload its contents to the repository root, including `index.html`.
3. Settings → Pages → Deploy from a branch → main → /(root) → Save.
4. Open the Pages URL displayed in Settings → Pages. No build, API key or backend is required.

## Inventory
The database includes documented colour anchors and provisional handwritten lexical readings. Unconfirmed readings remain in the review queue until confirmed. Existing browser entries are retained; reset to restore the original seed database. Roman forms are tentative and not speaker-verified IPA. `field_inventory.csv` records active and review entries. `seed_lexicon.json` mirrors the embedded initial database. To update the shared seed, revise the embedded `SEED` array in `index.html` as well as the exported JSON; in-app edits are browser-local.

## Inference
Choose a candidate inventory. Supply a Koda form and any meaning evidence: colour sample or uploaded colour image (mean RGB), manually observed object label, contextual cue, English or Bengali IPA gloss. Run inference. The app calculates all channel scores, interval support, weighted fusion, disagreement and lexical decisions. Speech is optional; no real recordings are bundled. Enroll references for all candidates before attempting speech matching. No automatic non-colour image recognition.

## Test lab
Six controlled conditions, with configurable seed and replicates per candidate. Tests use synthetic visual/context scores and perturbed strings. Results are not natural Koda accuracy, and are separate from the original paper's results. Settings use paper calibration weights for P/V/C/X, with prototype initial interval width and speech weight.

## Privacy and limitations
Static website; no server-side shared database or account system. Data and audio feature templates are stored locally in the browser. Export JSON backups. Do not publish personal recordings without consent. All handwritten forms and added semantic cues require field verification.
