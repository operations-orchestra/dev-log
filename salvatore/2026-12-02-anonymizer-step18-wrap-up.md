# Salvatore: anonymizer step 18, wrap-up of Pass 2 (spaCy)

Salvatore ran step 18, the last step of the anonymizer plan, in Claude Code in the developer's own terminal. The step changes no code. The result:

- **Every step's PR is merged into `main`**: anonymizer #1–#18 (steps 0–17, plus #14, the slides), example-device #1, #3, #4, #6, #7 and utils #2, #4. Each `feature/anonymizer-step14` … `step17` branch tip is an ancestor of `origin/main` in every repository that has one.
- **Gate green on the merged `main`** in the `operations-orchestra:latest` image, run by the session: the example-device suite passed, then the anonymizer suite gave 701 passed and 1 skipped (the `model` test).
- **Graph rebuilt** with `graphify update .` (code only): no topology change, so the report is the same as step 17's.
- **The plan is complete.** All 19 steps (0–18) of the [plan](../anonymizer/dev-plan.md) are ticked.
- **PR**: none. The step changes only dev-log.

## Goal

[Anonymizer plan](../anonymizer/dev-plan.md), step 18: Wrap-up (round 5, Q43).

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Started the step ("start step 18 in plan anonymizer").<br>led_to: #A1, #A2, #A3 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **No step branch and no PR**, as in step 12. Step 18 changes no component repository; the only commit is in dev-log.<br>depends_on: #H1 |
| ☐ A2 | **"Merged into `main`" was checked two ways**: `gh pr list` shows every `feature/anonymizer-step*` PR merged in anonymizer, example-device and utils, and `git merge-base --is-ancestor` confirms each step 14–17 branch tip is in `origin/main`. The gate was rerun on the merged `main`.<br>depends_on: #H1 |
| ☐ A3 | **dev-log PR #1** ("Arrange the records by repository", opened 2026-11-20 by another member) is still open. This record keeps the current `dev-log/<member>/` layout; the PR is left to its author.<br>depends_on: #H1 |

<details><summary>Minor details (3)</summary>

- M1 AI: no `feature/anonymizer-step18` branch existed on GitHub.
- M2 AI: anonymizer `main` at `5889e0f`, example-device `main` at `2f71efd`, utils `main` at `04f8819`.
- M3 AI: the graph report names nothing from private material.

</details>

## What steps 13–17 delivered

On-call experts from `$ORCHESTRA_ONCALL`, merged into the shift list (step 13); phone numbers removed by a Pass 1 regex, countries a setting (step 14); `SpacyModel` as Pass 2, `text-anonymizer` dropped (step 15); model spans clipped to text outside Pass 1 tokens and hints resolved to roles (step 16); the toy experiment with Pass 2 (step 17). Session records: [step 13](2026-12-02-anonymizer-step13-oncall.md) … [step 17](2026-12-02-anonymizer-step17-toy-pass2.md).

Toy experiment with Pass 2: audit recall 0.98 / 0.97 with `en_core_web_sm` (over-redaction 0.04 / 0.09, mostly run numbers), 1.000 / 0.988 with `en_core_web_trf` (over-redaction 0 / 0.012) ([report](../anonymizer/2026-12-02-toy-experiment-pass2.md)).

## Feature debt added
None.

## Known limitations added
None.

## Open questions
- **Pass 2 model**: `sm` (fast, run numbers tagged as people) or `trf` (about 9× slower on CPU, cleaner); the LLM option (A), GPU and speed budget stay with the team vote in the design doc.
- **Targets**: recall and over-redaction targets still to set (Q42, feature debt).
- **Next**: a new plan from a separate design session (e.g. the run-number filter, batching a record's strings in one spaCy call, on-call names in the toy generator).

<details><summary>Links and evidence</summary>

- PR → none (dev-log only)
- Step PRs → anonymizer [#15](https://github.com/operations-orchestra/anonymizer/pull/15)–[#18](https://github.com/operations-orchestra/anonymizer/pull/18), example-device [#6](https://github.com/operations-orchestra/example-device/pull/6), [#7](https://github.com/operations-orchestra/example-device/pull/7), utils [#4](https://github.com/operations-orchestra/utils/pull/4); earlier steps in the [step 12](2026-12-02-anonymizer-step12-wrap-up.md) and [step 13](2026-12-02-anonymizer-step13-oncall.md) records
- [Known limitations](../known-limitations.md) · [feature debt](../feature-debt.md)
- graph → [2026-12-02-graph-report.md](2026-12-02-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-02-anonymizer-step18-wrap-up |
| member | salvatore |
| product | anonymizer (step 18) |
| product_type | code |
| span | 2026-12-02 |
| approval | individual |
</details>
