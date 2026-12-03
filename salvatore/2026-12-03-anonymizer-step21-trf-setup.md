# Salvatore: anonymizer step 21, the `trf` setup

Salvatore started step 21 in Claude Code in the developer's own terminal. The result:

- **`en_core_web_trf` is the default Pass 2 pipeline** (`model.DEFAULT_PIPELINE`, Q53). `en_core_web_sm` stays a setting, and the step 15 tests now pin it explicitly.
- **`trf` and a CPU `torch` are in the environment and the image.** `pytorch-cpu` 2.15 from conda-forge and the `en_core_web_trf` 3.8.0 wheel. `utils/Dockerfile` checks that both pipelines load and that torch has no CUDA. Making it load took two pins: `srsly <2.5.3` (which holds spaCy at 3.8.11) and `click`.
- **Named setups** (`anonymizer.setups`): `trf` = `SpacyModel("en_core_web_trf")` + `TagReferee` on the same loaded pipeline. `python -m anonymizer.toy --setup trf` is the toy's default; `--model` stays for a single pipeline or `stub`.
- **A finder span that holds a digit or is a detector name is dropped**, for every finder, in `run_pass2` (`model.not_a_name`).
- **Gate green** in the rebuilt `operations-orchestra:latest` image: example-device 123 passed; anonymizer 830 passed, 1 skipped (the `--run-model` test also passes with `trf`: 66 passed).
- **PRs** → [operations-orchestra/anonymizer#22](https://github.com/operations-orchestra/anonymizer/pull/22), [operations-orchestra/example-device#8](https://github.com/operations-orchestra/example-device/pull/8), [operations-orchestra/utils#5](https://github.com/operations-orchestra/utils/pull/5)

## Goal

[Anonymizer plan](../anonymizer/dev-plan.md), step 21: The `trf` setup (`model.py`, `example-device/pixi.toml`, `utils/Dockerfile`) (Q53).

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Started step 21 of the anonymizer plan.<br>led_to: #A1, #A2, #A3, #A4, #A5, #A6 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **Two dependency pins make `trf` load.** `en_core_web_trf` 3.8.0 needs `spacy-curated-transformers` <1.0. Its 0.3.1 fails at import with conda-forge's `srsly` 2.5.3 and 2.5.5 (`'_MsgpackEncoderExtensions' object is not callable`). `srsly <2.5.3` makes the solver take spaCy 3.8.11 (from 3.8.16) and thinc 8.3.11. That spaCy imports `click`, which the current `typer` no longer brings, so `click` is listed too. Logged as feature debt.<br>depends_on: #H1 |
| ☐ A2 | **torch comes from conda-forge `pytorch-cpu`**, not from PyPI, so no CUDA wheels come in and all four platforms solve. The image grows from about 0.96 GB to 2.86 GB, logged as feature debt.<br>depends_on: #H1 |
| ☐ A3 | **The setups live in a new module, `anonymizer/setups.py`** (`SETUPS`, `Setup`, `load_setup`), not in `toy.py`, because production will pick a setup too. `SpacyModel` gained an `nlp` property, which `TagReferee(nlp=…)` reuses, so the pipeline loads once. This pays back the step 20 debt for the default path.<br>depends_on: #H1 |
| ☐ A4 | **The toy defaults to the `trf` setup**, and `toy.DEFAULT_MODEL` (the default of `run`/`report`) is `en_core_web_trf`. `--setup` and `--model` are mutually exclusive. `TagReferee`'s own default pipeline stays `en_core_web_sm`, since every caller of the `trf` setup passes it.<br>depends_on: #H1 |
| ☐ A5 | **The digit and detector-name filter runs in `run_pass2`**, after the contract check, so every finder (spaCy now, `LlamaSpanModel` in step 23) gets it without a code change. The jargon filter stays inside `SpacyModel`. A detector name is all-caps segments of at most 4 characters joined by `-`, `_` or `/` (`LV-HB`, `HB_P`). A single all-caps word (`HB`) and long segments (`MARIE-CLAIRE`) are kept.<br>depends_on: #H1 |
| ☐ A6 | **A span over a name and a number is dropped whole** (`Quince ch13`): the name may leak unless Pass 1 or the referee replaces it. This was accepted over trimming the span, and logged as a known limitation.<br>depends_on: #H1 |

<details><summary>Minor details (5)</summary>

- M1 AI: step 20's PR #21 was merged and no `feature/anonymizer-step21` branch was on GitHub, so the step is based on `main` in anonymizer, example-device and utils.
- M2 AI: two step 17 toy tests used `HBP02` as the model's false positive. The new filter drops it (it holds a digit), so they now use `Called`.
- M3 AI: box 5 (tests) has no commit of its own: each box's tests went red first and are in the commits for boxes 1–4. Box 6 is in dev-log.
- M4 AI: early on, one test run used the developer's local pixi env (`pixi run --frozen` in `example-device`), which synced it to the step's lock file. Every later run was in the image. Running pixi on `main` re-syncs that env.
- M5 AI: the graph report names nothing from private material.

</details>

## Feature debt added
- spaCy is held at 3.8.11 by an `srsly` pin (and `click` is listed).
- The image is three times bigger (CPU torch and `trf`).

Paid back: "Pass 2 replaces run numbers and channel names it tags as people"; "the toy experiment's tag referee loads the spaCy pipeline a second time" (for the `trf` setup; `--model` still loads it twice).

## Known limitations added
- A finder span that joins a name to a number is dropped whole.
- Updated: "Pass 2 is English only" (default `trf`); "Pass 2 may remove run numbers" is now "may remove channel or detector names that hold no digit".

## Open questions
- **Image size:** is 2.9 GB acceptable on the device, or does the anonymizer need its own image?
- The filter has not been measured on the toy set yet (step 27).

<details><summary>Links and evidence</summary>

- PRs → [operations-orchestra/anonymizer#22](https://github.com/operations-orchestra/anonymizer/pull/22), [operations-orchestra/example-device#8](https://github.com/operations-orchestra/example-device/pull/8), [operations-orchestra/utils#5](https://github.com/operations-orchestra/utils/pull/5)
- [Plan](../anonymizer/dev-plan.md) · [hint-referee design](../design-docs/2026-12-03-anonymizer-llm-hint-referee.md)
- [Known limitations](../known-limitations.md) · [feature debt](../feature-debt.md)
- Commits: anonymizer `73c0475` (box 1), `844f68b` (box 2), `00b0394` (box 3), `a81e7b8`, `c283141` (box 4); example-device `4696f2b` (box 2); utils `8f87ab6` (box 2)
- graph → [2026-12-03-graph-report.md](2026-12-03-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-03-anonymizer-step21-trf-setup |
| member | salvatore |
| product | anonymizer (step 21) |
| product_type | code |
| span | 2026-12-03 |
| approval | individual |
</details>
