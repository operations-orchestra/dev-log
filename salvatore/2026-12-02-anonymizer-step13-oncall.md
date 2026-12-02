# Salvatore: anonymizer step 13, on-call experts

Salvatore ran step 13 of the anonymizer plan in Claude Code in the developer's own terminal. The step adds on-call experts to the shift list: people the shifters call in, who hold an on-call role for a week rather than a shift. The result:

- **`ShiftList.load(people, path=None, oncall=None)`** reads the shift-list folder and the new, required **`$ORCHESTRA_ONCALL`** folder (same file format, long windows) into one merged `ShiftList`. On-call people are matched exactly like people on shift; `on_shift()`, `on_shift_any()` and `Pass1Anonymizer` are unchanged (Q23–Q28).
- **Same or nested folders** give a `warnings.warn` naming both; each file is read once, by resolved path (Q29).
- **Privacy**: the on-call list gets the shift list's hard rule in the project `CLAUDE.md` and the design doc; `oncall/` is git-ignored in anonymizer and example-device; the test guard clears `$ORCHESTRA_ONCALL` and refuses `oncall/` fixture names (Q30).
- **Synthetic data**: a tracked `tests/fixtures/oncall.example/` (three `HCAL on-call` weeks: a hand-over at a week boundary, a gap, a week across the change to summer time) and a sixth synthetic person, Ingrid Solberg (678901), on call but never on shift. `anonymizer.toy` copies `oncall.example/` into toy sets (Q31).
- **Docker**: the image sets `ORCHESTRA_ONCALL=/run/orchestra/oncall` and the compose file mounts it read-only, since start-up now needs it.
- **Gate green** in the `operations-orchestra:latest` image, run by the session: 120 passed, then 590 passed and 1 skipped (the `model` test).
- **PRs**: anonymizer, example-device and utils, `feature/anonymizer-step13` each.

## Goal

[Anonymizer plan](../anonymizer/dev-plan.md), step 13: On-call experts (`shiftlist.py`), decisions Q23–Q31 (round 4).

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Settled the round-4 decisions Q23–Q31 on on-call experts in a design session and added step 13 to the plan.<br>led_to: #H2 |
| ☐ H2<br>🎯 Direction | Started the step ("start step 13 in the anonymizer plan").<br>led_to: #A1, #A2, #A3, #A4, #A5, #A6 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **Box 6 before box 3.** Q27 makes the on-call folder required, so every caller of `ShiftList.load` breaks the moment it lands. The fixture went in first so box 3 could point the callers at it in the same commit and keep every commit green. Box 3 therefore also carries the minimal caller updates (`toy.py` loads `source/oncall.example/`, `test_anonymizer` loads `oncall.example/`); box 7 is the copy into toy sets.<br>depends_on: #H2 |
| ☐ A2 | **The shift-list tests use a quiet on-call week.** An autouse fixture points `$ORCHESTRA_ONCALL` at a `tmp_path` folder with one week in the year 2000, far from every tested shift, so the step-3 tests keep their expectations; listings of `.shifts` filter to the folder under test.<br>depends_on: #A1 |
| ☐ A3 | **The tracked on-call week covers the tracked shifts.** Ingrid Solberg is `HCAL on-call` 2040-02-27 to 2040-03-05, over every shift in `shiftlist.example/`, so she is in every crew: `test_variants_are_built_once_per_crew` now expects 678901 in both crews. Everything else in the fixture-based tests is unchanged, since no existing text names her.<br>depends_on: #H2 |
| ☐ A4 | **The Docker image and compose file now set and mount `$ORCHESTRA_ONCALL`** (utils), so a container does not stop at start-up. Not a plan box; it follows from Q27. Checked by building the image from the step's Dockerfile under a separate tag.<br>depends_on: #H2 |
| ☐ A5 | **`anonymizer.toy` copies from `tests/fixtures/oncall.example/`**, found next to the package, and keeps an on-call list already in the set. `report()` therefore writes that one copy. The toy set's people file must hold the on-call ids: logged as a known limitation.<br>depends_on: #H2 |
| ☐ A6 | **Messages**: folder-level ones name their folder ("no on-call folder given and $ORCHESTRA_ONCALL is not set", "not a folder (the on-call folder)", "no *.yaml on-call files in this folder"); the ones shared by both folders say "shift or on-call file(s)" (box 5). The overlap warning is a plain `UserWarning`, as Q29 says.<br>depends_on: #H2 |

<details><summary>Minor details (6)</summary>

- M1 AI: no `feature/anonymizer-step13` branch existed on GitHub in any repository; all three branches start from `main`.
- M2 AI: the box-8 tests passed at once (the behaviour came with box 3). To show they bite, `load()` was made to drop the on-call files: 48 tests went red; the code was restored.
- M3 AI: the last on-call week crosses the change to summer time (2040-03-25), so it is an hour short in UTC; the fixture test compares local windows.
- M4 AI: adding a sixth person to `people.example.yaml` changed only the id list in `test_people`; no variant, matcher or toy test depended on the directory's size.
- M5 AI: the graph report names nothing from private material.
- M6 AI: the developer's own commit `4134141` (`docs/slides.md`), made on the step branch during the session, was moved to a local branch `docs/slides` at the developer's choice, and the step commits were rebased onto `main`; the gate was rerun green.

</details>

## Feature debt added
- The toy generator inserts no on-call names (Q31).

## Known limitations added
- An on-call expert is matched for the whole on-call window, not only when called (Q26).
- The anonymizer needs an on-call folder even where there is no on-call rota (Q27, Q29).
- The toy experiment uses the tracked `oncall.example/`, whatever people file it is given (Q31).

## Open questions
None.

<details><summary>Links and evidence</summary>

- PR → [anonymizer#13](https://github.com/operations-orchestra/anonymizer/pull/13) · [example-device#4](https://github.com/operations-orchestra/example-device/pull/4) · [utils#2](https://github.com/operations-orchestra/utils/pull/2)
- Commits → anonymizer `1ff1d30` (box 2), `8a6817b` (6), `2edbc9e` (3), `3ab86af` (4), `39a8e96` (5), `fc34824` (7), `8a9d413` (8); example-device `d60164e` (box 2); utils `213499f` (box 2), `a9cbf5a` (box 3)
- [Design doc](../design-docs/2026-11-20-anonymizer-design.md) ("Hard rules", "Shift list") · [known limitations](../known-limitations.md) · [feature debt](../feature-debt.md)
- graph → [2026-12-02-graph-report.md](2026-12-02-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-02-anonymizer-step13-oncall |
| member | salvatore |
| product | anonymizer (step 13) |
| product_type | code |
| span | 2026-12-02 |
| approval | individual |
</details>
