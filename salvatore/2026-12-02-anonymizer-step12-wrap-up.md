# Salvatore: anonymizer step 12, wrap-up of Pass 1

Salvatore ran step 12, the last step of the anonymizer Pass 1 plan, in Claude Code in the developer's own terminal, right after merging step 11. The step changes no code. The result:

- **Every step's PR is merged into `main`**: anonymizer #1–#12 (steps 0–11) and example-device #1 (step 0) and #3 (step 11). Each `feature/anonymizer-step<N>` branch tip is an ancestor of `origin/main`.
- **Gate green on the merged `main`** in the image, run by the session: 120 passed, then 522 passed and 1 skipped (the `model` test).
- **Graph rebuilt** with `graphify update .` (code only); the report is unchanged from step 11's.
- **Pass 1 is complete.** All 13 steps of the [plan](../anonymizer/dev-plan.md) are ticked.
- **PR**: none. The step changes only dev-log.

## Goal

[Anonymizer Pass 1 plan](../anonymizer/dev-plan.md), step 12: Wrap-up.

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Merged step 11 (anonymizer#12, example-device#3) and started step 12 ("start step 12 in plan anonymizer").<br>led_to: #A1, #A2 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **No step branch and no PR.** Step 12 changes no component repository, so the skill's branch and PR phases have nothing to do; the only commit is in dev-log.<br>depends_on: #H1 |
| ☐ A2 | **"Merged into `main`" was checked two ways**: `gh pr list` shows every `feature/anonymizer-step*` PR merged with base `main`, and `git merge-base --is-ancestor` confirms each branch tip is in `origin/main`. The gate was rerun on the merged `main` to confirm the combined state.<br>depends_on: #H1 |

<details><summary>Minor details (3)</summary>

- M1 AI: no `feature/anonymizer-step12` branch existed on GitHub.
- M2 AI: anonymizer `main` at `76821f2`, example-device `main` at `2951677`.
- M3 AI: the graph report names nothing from private material.

</details>

## What Pass 1 delivered (steps 0–11)

Types, the YAML people directory and overlay, the shift list, normalisation with an offset map, word lists, name variants, the matcher (exact, short, fuzzy, the Q15 position rule, e-mails, overlaps), replacement in the text and `fields`, the Pass 2 interface (stub, endpoint check, hold-back on failure), the `Pass1Anonymizer` facade, the audit (sample, export, score) and the toy experiment. Session records: [step 0](2026-12-02-anonymizer-step0-repo-setup.md) … [step 11](2026-12-02-anonymizer-step11-toy-experiment.md).

Toy experiment: recall 0.644 (tiny) and 0.742 (small) with Pass 2 a stub; for people on shift, 0.875 and 0.975, every miss a sentence-initial common-word name ([report](../anonymizer/2026-12-02-toy-experiment.md)).

## Feature debt added
None.

## Known limitations added
None.

## Open questions
- **Pass 2**: the model, GPU, speed budget and recall target go to the team vote in the design doc. The go/no-go recall must be measured with Pass 2 in place.
- **Q15**: retune the position rule, or first pay the debt that joins a hint to an adjacent replaced span of the same person.
- **Next**: a plan for Pass 2, from a separate design session.

<details><summary>Links and evidence</summary>

- PR → none (dev-log only)
- Step PRs → anonymizer [#1](https://github.com/operations-orchestra/anonymizer/pull/1)–[#12](https://github.com/operations-orchestra/anonymizer/pull/12), example-device [#1](https://github.com/operations-orchestra/example-device/pull/1), [#3](https://github.com/operations-orchestra/example-device/pull/3)
- [Known limitations](../known-limitations.md) · [feature debt](../feature-debt.md)
- graph → [2026-12-02-graph-report.md](2026-12-02-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-02-anonymizer-step12-wrap-up |
| member | salvatore |
| product | anonymizer (step 12) |
| product_type | code |
| span | 2026-12-02 |
| approval | individual |
</details>
