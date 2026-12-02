# Salvatore: anonymizer step 15, `SpacyModel`

Salvatore ran step 15 of the anonymizer plan in Claude Code in the developer's own terminal. The step gives Pass 2 its first real model: spaCy named-entity recognition, option D of the design vote (Q32). The result:

- **`text-anonymizer` is gone** from `example-device/pixi.toml`, `pixi.lock` and the import check in `utils/Dockerfile`; spaCy and `en_core_web_sm` stay (Q33). The image was rebuilt from the new lock.
- **`SpacyModel(model="en_core_web_sm")`** in `anonymizer/model.py`, a `SpanModel`: it loads its pipeline once, when built, and raises `ModelLoadError` if it does not load (Q40, Q41). It runs in-process, so no endpoint is involved.
- **PERSON entities only** become `Span(kind="name", reason="model")`; organisations, places, dates and the other types are left alone (Q35). A PERSON span whose text is a `jargon.txt` entry, as written, is dropped (Q39).
- **The model is a required setting** of `Pass1Anonymizer`; tests and the toy experiment pass `StubModel()`.
- **The `model` test runs against `SpacyModel`** with `--run-model` (pays back the step-9 feature debt).
- **Tests**: `tests/test_spacy_model.py`, 18 tests, synthetic text only.
- **Gate green** in the rebuilt `operations-orchestra:latest` image, run by the session: 120 passed, then 679 passed and 1 skipped (the `model` test, which passes with `--run-model`).
- **PRs**: anonymizer, example-device and utils, each `feature/anonymizer-step15`.

## Goal

[Anonymizer plan](../anonymizer/dev-plan.md), step 15: `SpacyModel` (`model.py`), decisions Q32–Q35 and Q39–Q41 (round 5).

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Started the step ("start step 15 in plan anonymizer").<br>led_to: #A1, #A2, #A3, #A4, #A5 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **Jargon is compared case-sensitively, with the entries as written** (a new `wordlists.jargon_terms()`), not with Pass 1's folded forms. `jargon.txt` holds `OSCAR`, `HECTOR` and `LEE`; a folded comparison would drop Oscar, Hector and Lee written as names. Only a span whose whole text is an entry is dropped. Logged as a known limitation.<br>depends_on: #H1 |
| ☐ A2 | **The model is a required argument of `Pass1Anonymizer`**, with no default. A stub default would let a production caller run without Pass 2 without noticing; every test now passes `StubModel()` explicitly.<br>depends_on: #H1 |
| ☐ A3 | **The toy experiment keeps the stub until step 17.** `anonymizer.toy` passes `StubModel()`, so step 11's numbers do not move before step 16 clips model spans to Pass 1 tokens.<br>depends_on: #A2 |
| ☐ A4 | **Model tests run in the gate.** spaCy and `en_core_web_sm` are pinned in `pixi.lock`, so `tests/test_spacy_model.py` runs the real pipeline unmarked; `@pytest.mark.model` stays for the end-to-end test of `test_model.py`. A failed load raises a new `ModelLoadError`, distinct from `Pass2Unavailable` (one record held back).<br>depends_on: #H1 |
| ☐ A5 | **The full spaCy pipeline is loaded** (tagger, parser, lemmatizer, NER), the simplest correct choice; trimming it is feature debt until step 17 measures the time per record.<br>depends_on: #H1 |

<details><summary>Minor details (6)</summary>

- M1 AI: no `feature/anonymizer-step15` branch existed on GitHub; the branches start from `main` in anonymizer, example-device and utils (step 14 is merged).
- M2 AI: the box-1 test (`text_anonymizer` not installed) went red in the old image and green after rebuilding it from the new lock. The lock diff only removes `text-anonymizer`.
- M3 AI: the jargon test sentence "Pixel restarted the crate." was found by running `en_core_web_sm` on every jargon entry in three synthetic sentences; Pixel is tagged PERSON there.
- M4 AI: the box-6 tests passed at once (the behaviour came with boxes 2–4). To show they bite, `SpacyModel.find` was broken two ways (exceptions swallowed, sentence-start names dropped): three tests went red; the code was restored.
- M5 AI: the first gate run was red on `test_types.py::test_anonymized_counter_notes_follow_q10`: box 4 had reworded the `found_by_model` note, which that test pins to Q10's words. The note was put back (commit `01c7338`); no grilling round was needed.
- M6 AI: the graph report names nothing from private material.

</details>

## Feature debt added
- `SpacyModel` runs the whole spaCy pipeline although only the entities are used.
- Paid: the `model` test now runs against `SpacyModel` (step 9 entry). Partly paid: "Pass 2 is a stub".

## Known limitations added
- Pass 2 drops a person span only when its whole text is a `jargon.txt` entry, as written (Q39).

## Open questions
None.

<details><summary>Links and evidence</summary>

- PRs → [anonymizer#16](https://github.com/operations-orchestra/anonymizer/pull/16), [example-device#6](https://github.com/operations-orchestra/example-device/pull/6), [utils#4](https://github.com/operations-orchestra/utils/pull/4)
- Commits → anonymizer `5fe5464` (box 1), `1637533` (box 2), `781ba60` (box 3), `bad03e5` and `01c7338` (box 4), `a50c833` (box 5), `b91bf19` (box 6); example-device `24d8194` (box 1); utils `ae80f86` (box 1)
- [Known limitations](../known-limitations.md) · [Feature debt](../feature-debt.md)
- graph → [2026-12-02-graph-report.md](2026-12-02-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-02-anonymizer-step15-spacy-model |
| member | salvatore |
| product | anonymizer (step 15) |
| product_type | code |
| span | 2026-12-02 |
| approval | individual |
</details>
