# Salvatore: anonymizer step 16, combining Pass 2 with Pass 1

Salvatore ran step 16 of the anonymizer plan in Claude Code in the developer's own terminal. The step decides what happens where Pass 2's model spans meet Pass 1's output: its tokens and its hints (Q36–Q38). The result:

- **Model spans are clipped at Pass 1 tokens** (Q38). A span inside a token such as `[HCAL DOC]` is dropped. A span that runs over a token keeps only its words outside it, so "Mark [Shift leader]" becomes "[person] [Shift leader]". `replace.token_stretches` finds the tokens in the rewritten text, `replace.clip` cuts the spans, and `pass2` takes the tokens as a new argument, which the facade passes.
- **A hint is resolved only where a model span overlaps it** (Q36, Q37). The span grows to cover the whole hint and takes its `person_ids`, so it gets the role token: "The tracker tripped. Mark the run bad." becomes "… [Shift leader] the run bad." when the model marks Mark. A hint that no span overlaps stays in the text and is still counted in `unresolved_hints`.
- **The counters count each name once.** A Pass 2 span can no longer overlap a Pass 1 token, so the step-10 limitation about double counting is gone.
- **Tests**: 11 in `tests/test_replace.py` and 6 in `tests/test_anonymizer.py`, plus two step-10 tests updated to the new behaviour. Synthetic text only.
- **Gate green** in the `operations-orchestra:latest` image, run by the session: 120 passed, then 695 passed and 1 skipped (the `model` test, which passes with `--run-model`).
- **PR**: anonymizer, `feature/anonymizer-step16`.

## Goal

[Anonymizer plan](../anonymizer/dev-plan.md), step 16: combining Pass 2 with Pass 1 (`replace.py`, `anonymizer.py`), decisions Q36–Q38 (round 5).

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Started the step ("start step 16 in plan anonymizer").<br>led_to: #A1, #A2, #A3, #A4 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **The token positions reach `pass2` as an argument** (`tokens`, from `token_stretches(pass1_edits(...))`), not as a new field of `Pass1Result`. The frozen type and its tests stay as they are; `tokens` defaults to none, so earlier callers keep working.<br>depends_on: #H1 |
| ☐ A2 | **Clipped pieces are trimmed like the matcher's hints**: the matcher's `_outside` is now the public `matcher.outside` and is reused. Pieces are trimmed to letters and digits at both ends, and a piece with neither is dropped. A span clear of every token is kept as found, so "Mr. H." keeps its dot. Logged as a known limitation.<br>depends_on: #H1 |
| ☐ A3 | **A span over a hint grows to cover the whole hint**, not only the part they share, and takes its own ids plus the hints' ids. A span over hints of two people gets the roles they share, or `[person]`, as in Pass 1 (Q6). The rule errs towards removing more.<br>depends_on: #H1 |
| ☐ A4 | **Clipping runs before hint resolution.** Hints never overlap a token (the matcher trims them), so a span that grows over a hint cannot grow back over a token.<br>depends_on: #A2, #A3 |

<details><summary>Minor details (6)</summary>

- M1 AI: no `feature/anonymizer-step16` branch existed on GitHub. The branch starts from `main`, since step 15 (anonymizer#16) is merged. Only the anonymizer repository changes.
- M2 AI: two step-10 tests changed with the behaviour. `test_a_hint_pass2_covers_is_resolved` now expects `[Shift leader]` rather than `[person]` (Q37). `test_a_pass2_span_over_a_token_maps_to_the_whole_name` became `…_is_clipped_before_it_is_mapped_back`.
- M3 AI: the box-3 facade tests went red against `main`, checked out in a temporary worktree (7 of 11 selected failed), and green on the branch. `test_a_hint_no_span_overlaps_is_left_and_counted` passes on both, because that behaviour is unchanged; it stays as a guard.
- M4 AI: a smoke check with the real `en_core_web_sm` on "Then Ola Nordmann [Shift leader] confirmed with Kari Hansen." gave "Then [person] [Shift leader] confirmed with [person]." (synthetic names).
- M5 AI: in known limitations, the step-8 entry "A Pass 2 span over a Pass 1 token replaces it" was rewritten to describe clipping, and the step-10 entry on double counting was removed. In feature debt, the "Pass 2 is a stub" entry and the step-11 entry ("Mark Elils") got a note on what step 16 changes.
- M6 AI: the graph report names nothing from private material.

</details>

## Feature debt added
- None. Updated: "Pass 2 is a stub" (combined in step 16); "A sentence-initial given name is not joined to its replaced family name" (Pass 2 now resolves it when the model marks the name, but the matcher fix is still owed).

## Known limitations added
- Pass 2 spans are clipped at Pass 1 tokens: punctuation at a cut edge stays in the text, and overlapping Pass 2 spans still merge (Q38). It replaces the step-8 entry.
- Removed: the counters' double counting when Pass 2 marked over a Pass 1 token (step 10).

## Open questions
None.

<details><summary>Links and evidence</summary>

- PR → [anonymizer#17](https://github.com/operations-orchestra/anonymizer/pull/17)
- Commits → anonymizer `3bec64b` (box 1), `41996c3` (box 2), `9c0efa1` (box 3)
- [Known limitations](../known-limitations.md) · [Feature debt](../feature-debt.md)
- graph → [2026-12-02-graph-report.md](2026-12-02-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-02-anonymizer-step16-combine-passes |
| member | salvatore |
| product | anonymizer (step 16) |
| product_type | code |
| span | 2026-12-02 |
| approval | individual |
</details>
