# Salvatore: anonymizer step 5, word lists

Salvatore ran step 5 of the anonymizer Pass 1 plan in Claude Code in the developer's own terminal. The result:

- **anonymizer**: new `anonymizer/data/jargon.txt` (detector and operations terms, kept by the team), `anonymizer/data/common_en.txt` (a frozen English list, 11,113 words, from SCOWL 2020.12.07 with its source and license in the header), and `anonymizer/wordlists.py`: `load_word_lists(*paths) -> frozenset[str]` of folded forms, and `common_words()`, both tracked lists loaded once.
- **Tests**: `tests/test_wordlists.py`, 10 tests. 4 commits: one per box, plus the CMS WorkBook glossary terms.
- **Gate green** in the image, run by the session: 108 + 253 passed.
- **PR** (pushed and opened by the session): [anonymizer#6](https://github.com/operations-orchestra/anonymizer/pull/6). The dev-log changes went to `main`.

## Goal

[Anonymizer Pass 1 plan](../anonymizer/dev-plan.md), step 5: Word lists.

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Started the session with "Start step 5 in plan anonymizer". Step 4 (#5) was merged, so the step branch is based on `main`.<br>led_to: #A1–#A4 |
| ☐ H2<br>⚖️ Decision | The staged-diff check flagged the SCOWL license notice in `common_en.txt`, because it names the list's copyright holder. Decided to commit the notice as it is: it is a public license attribution the license requires, not anyone on shift.<br>depends_on: #A1 |
| ☐ H3<br>⚖️ Decision | Asked to record the level 10 and 20 choice as a known limitation: names such as Dean and Victor exist in the collaboration but are not in the list, and may have to be handled in Pass 2. Asked whether the SCOWL license limits distribution: it does not (permissive, notice kept in the file header; compatible with the repository's Apache-2.0).<br>depends_on: #A1 |
| ☐ H4<br>🎯 Direction | Asked to add all the jargon in the CMS WorkBook glossary (twiki CMSPublic/WorkBookGlossary) to `jargon.txt`.<br>led_to: #A5 |
| ☐ H5<br>⚖️ Decision | The glossary terms that are also personal names stay out of `jargon.txt`; telling the term from the person will likely move to Pass 2. Logged as feature debt and a known limitation.<br>depends_on: #A5 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **English source: SCOWL 2020.12.07, sizes 10 and 20** (the most common words; the license is permissive, and sizes 10 and 20 come from public-domain lists). Built from the `english`, `american`, `british`, `british_z`, `canadian` and `australian` word files, so both spellings are in; entries with an apostrophe dropped; the proper-name, upper-case, abbreviation and contraction files not used. The result holds mark, will, hope, grant, rose, bill, frank, grace, ray, may, joy, art, but not dean, victor, june or lee. Size 35 (37,000 words) was not used, because a larger list sends more names to Pass 2 as hints. The archive's sha256 is in the header.<br>depends_on: #H1 |
| ☐ A2 | **Where the lists live:** `anonymizer/anonymizer/data/`, inside the package, found from `__file__`, so they load from the `PYTHONPATH` checkout with no packaging step.<br>depends_on: #H1 |
| ☐ A3 | **Jargon content:** the plan's terms (HB, HE, HF, HO, DQM, DCS, DOC, HCAL, ECAL, RPC, CSC, DT) plus HCAL parts (HPD, SiPM, QIE, RBX, RM, uTCA), subdetectors (ES, EB, EE, GEM, ME, MB, YB, YE, PPS, BRIL, BCM, PLT, Tracker, Pixel) and online terms (DAQ, HLT, L1, TCDS, FED, RCMS, OMS, WbM, DSS, HV, LV, LHC, CMS, SL, DSL, DOCs, BX, LS, PU). The header asks the team to add terms and never to list a person.<br>depends_on: #H1 |
| ☐ A4 | **Loader:** `load_word_lists(*paths)` folds every entry with `normalise` and strips it; `#` starts a comment anywhere on a line; blank entries, and entries that fold to nothing, are skipped. Multi-word entries are allowed (Li-Hua → "li hua"). `common_words()` loads both tracked lists once (`lru_cache`), for steps 6 and 7.<br>depends_on: #H1 |
| ☐ A5 | **Glossary terms:** all 754 headwords read from the full page (fetched 2026-12-02). Kept: one-word headwords, parenthesised acronyms (Analysis Object Data (AOD) → AOD), and the acronym-like tokens inside multi-word headwords (Bare ROOT → ROOT); multi-word English phrases dropped; terms already in `jargon.txt` or `common_en.txt` skipped. 549 terms added. **Held back** because they are also personal names (checked against SCOWL's proper-name lists): ALICE, ANN, BRAN, BU, FU, MAO, PInG, ROB, RoI, SUSY, Victor. They are listed in the file's comment, and a test keeps them out.<br>depends_on: #H4 |

<details><summary>Minor details (4)</summary>

- M1 AI: the anonymizer checkout was on `main` at `910ebc3` (step 4 merged). No step 5 branch existed on GitHub. Git identity from the developer's git config.
- M2 AI: tests ran in `operations-orchestra:latest` with the skill's `docker run` command.
- M3 AI: every box started red for the right reason: `jargon.txt` missing (box 1), `common_en.txt` missing (box 2), `anonymizer.wordlists` missing (box 3).
- M4 AI: graph rebuilt with `graphify update .` (code only). The report names nothing from private material.

</details>

## Feature debt added
- Name-like jargon (ALICE, Victor, …) is not handed to Pass 2 yet (#H5).

## Known limitations added
- The English list holds only SCOWL levels 10 and 20, so a name that is a rarer word (Dean, Victor) is not flagged as a common word: over-redaction of the word while that person is on shift, and Pass 2 must catch them otherwise (#A1, #H3).
- Word-list entries are folded like names, so case is lost: ME = "me", DOC = "doc" (#A4).
- Glossary terms that are also personal names are matched as names only; Pass 2 must tell them apart (#H5).

## Open questions
- **Next task:** anonymizer step 6, Variants.

<details><summary>Links and evidence</summary>

- PR → [anonymizer#6](https://github.com/operations-orchestra/anonymizer/pull/6)
- Box 1, A3 → anonymizer `aa2275c`
- Box 2, A1, H2 → anonymizer `21408e0`
- Box 3, A2, A4 → anonymizer `c5adb9d`
- Glossary terms, A5 → anonymizer `1e3c2f9`
- graph → [2026-12-02-graph-report.md](2026-12-02-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-02-anonymizer-step5-wordlists |
| member | salvatore |
| product | anonymizer (step 5) |
| product_type | code |
| span | 2026-12-02 |
| approval | individual |
</details>
