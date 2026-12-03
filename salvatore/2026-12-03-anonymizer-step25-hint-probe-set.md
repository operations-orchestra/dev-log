# Salvatore: anonymizer step 25, a bigger hint-referee probe set

Salvatore asked to start step 25. The result:

- **The hint probe set grows from 68 to 182 entries** (90 people, 89 words, 3 ambiguous). Every step 19 group at least doubled.
- **A held-out half:** each entry has `split: tune` or `held-out`, alternating within its group and label. `python -m anonymizer.probe` scores each half next to the groups; misses and JSON name the half.
- **Three groups for the hint kinds new since step 24:** `name-word` (lower-case names from `name_words.txt`), `lower-will-mark` (lower-case `will`/`mark` mid-sentence) and `next-to-name` (a hint beside someone else's role token). Tests check that Pass 1 really makes each of these hints.
- **Re-run on the laptop GPU:** Qwen3-8B caught 88/90 people and kept 66/89 words. The `en_core_web_trf` tag referee caught 77/90 and kept 52/89. On the new kinds Qwen3-8B made no word error, and lower-case `will`/`mark` is now the most frequent referee call. A second Qwen run gave the same 182 verdicts. Probe record updated. Pays back "the probe set is small".
- **Gate green** in the `operations-orchestra:latest` image: example-device 123 passed; anonymizer 947 passed, 1 skipped.
- **PR** → [operations-orchestra/anonymizer#27](https://github.com/operations-orchestra/anonymizer/pull/27)

## Goal

[Anonymizer plan](../anonymizer/dev-plan.md), step 25: grow the referee probe set (`tests/fixtures/hint_probe.example.yaml`).

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Asked to start step 25, as planned in round 7.<br>led_to: #A1, #A2, #A3, #A4, #A5, #A6 |
| ☐ H2<br>🎯 Direction | Approved the push; prompt tuning (the `cc` misses) waits until development is finished and step 27 gives the complete picture. |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **The halves alternate within each group and label**, in file order, starting with `tune`; step 19's entries are split the same way as the new ones. The prompt was never tuned, so no entry has been "seen" by tuning yet. The halves are 93 and 89 entries, because the ambiguous entries fall unevenly. `split` is required, as in the span probe set, and uses its `SPLITS`.<br>depends_on: #H1 |
| ☐ A2 | **"Next to a replaced name" means next to someone else's role token.** Step 24 joins a hint to a replaced name of the *same* person, so that case never reaches the referee. What does reach it is a hint beside another person's token (`[Shift leader] will restart the run.`, `Will [Shift leader] checked the plots.`). A test puts a name back for each token, runs Pass 1, and checks that the hint stays a hint and is not joined.<br>depends_on: #H1 |
| ☐ A3 | **The `person` label now means "a person's name to remove"**: the candidate, or someone named like them (`Will [Shift leader]` may be another Will). Before, the label meant "is the candidate". The referee's verdict decides whether the word is removed, not which role it gets.<br>depends_on: #H1 |
| ☐ A4 | **Short name-words are left out of `name-word`.** `max` and `rob` gave no hint: Pass 1 matches names of 3 letters or fewer only in their written case. They were replaced by `ginger` and `warren`. Step 19's `told pat about the noisy tower` stays in `lowercase`, although Pass 1 never sends it to the referee. The known-limitations entry on short names now says so.<br>depends_on: #H1 |
| ☐ A5 | **The tag referee's `HB` row is no longer moot.** The step 19 record said `HB` never becomes a hint because it is jargon (Q51). Since step 20 (L6) it does, so the tag referee's 0/23 on detector `HB` counts against `trf` and `combined-tags`. This is written in the record.<br>depends_on: #H1 |
| ☐ A6 | **Qwen3-8B was re-run on the GPU only**, against the server already running (same model file, SHA-256 checked, and `llama.cpp` 12418). CPU was not re-run. The README gives the new numbers; the slides keep the 68-hint figures until step 27 re-measures everything.<br>depends_on: #H1 |

<details><summary>Minor details (4)</summary>

- M1 AI: no `feature/anonymizer-step25` branch was on GitHub; step 24 (PR #26) is merged, so the step is based on `main`.
- M2 AI: the probe set is generated from a script in the session scratchpad, so the halves are assigned mechanically. Only the YAML is tracked: it is the source of truth, edited by hand from now on.
- M3 AI: box 3 has no code. Its anonymizer commit is the README; the probe record, the paid feature debt and the limitation are in the dev-log commit.
- M4 AI: the graph report names nothing from private material.

</details>

## Feature debt added
None.

Paid back: "The probe set is small and written by the session" (step 19).

## Known limitations added
- Extended "Short names match only with the directory's capitalisation": a short name-word in lower case (`pat`, `max`, `rob`) never reaches the hint referee either; only the Pass 2 finder can catch it.

## Open questions
None. *Settled at review:* Qwen3-8B's two missed people after `cc` (`cc gene on the elog entry`, `cc [Shift leader] dean`) wait: Salvatore wants development finished first and any prompt tuning done after step 27, once every setup has been measured.

<details><summary>Links and evidence</summary>

- PR → [operations-orchestra/anonymizer#27](https://github.com/operations-orchestra/anonymizer/pull/27)
- [Probe record, step 25 section](../anonymizer/2026-12-03-llm-probe.md#step-25-the-grown-probe-set) · [Plan](../anonymizer/dev-plan.md) · [known limitations](../known-limitations.md) · [feature debt](../feature-debt.md)
- Commits: anonymizer `9516a0f` (box 1), `5306f7d` (box 2), `84dfcf3` (box 3)
- graph → [2026-12-03-graph-report.md](2026-12-03-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-03-anonymizer-step25-hint-probe-set |
| member | salvatore |
| product | anonymizer (step 25) |
| product_type | code |
| span | 2026-12-03 |
| approval | individual |
</details>
