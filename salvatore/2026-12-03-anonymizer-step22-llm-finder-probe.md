# Salvatore: anonymizer step 22, probe of Qwen3-8B as the span finder

Salvatore started step 22 in Claude Code in the developer's own terminal. The result:

- **The LLM finder's contract is written down and coded** (`anonymizer/finder.py`, design section "The LLM span finder (L7)"). The model answers with a grammar-constrained JSON list of names as written, at temperature 0. The code finds each name, whole word, in the text it sent. A name the text does not hold is dropped and counted.
- **A labelled synthetic span probe set** (`tests/fixtures/span_probe.example.yaml`): 60 texts, 30 in the tune half and 30 held out, with 45 people and 45 words.
- **`python -m anonymizer.probe --finder`** scores each finder per group and per half, after the pipeline's filters.
- **The probe** ([record](../anonymizer/2026-12-03-llm-finder-probe.md)):
  - **Qwen3-8B:** 39/45 people and 44/45 words, at 165 ms per record on GPU and 364 ms on CPU.
  - **`en_core_web_trf`:** 40/45 people and 43/45 words, at 13 ms.
  - They miss different people; together they miss only `jdoe2`, which the digit filter drops.
- **Slides updated** (`anonymizer/docs/slides.md`): two slides on the finder probe; stale test counts, Pass 2 description, status and L4 fixed; the example columns labelled as the step 17/19 snapshot they are.
- **Gate green** in the `operations-orchestra:latest` image: example-device 123 passed; anonymizer 878 passed, 1 skipped.
- **PR** → [operations-orchestra/anonymizer#23](https://github.com/operations-orchestra/anonymizer/pull/23)

## Goal

[Anonymizer plan](../anonymizer/dev-plan.md), step 22: Probe: Qwen3-8B as the span finder (Q54, Q55).

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Started step 22 of the anonymizer plan.<br>led_to: #A1, #A2, #A3, #A4, #A5, #A6, #A7 |
| ☐ H2<br>🎯 Direction | Asked to update `docs/slides.md` with the findings and check it for stale information, then open the PR with the graph up to date.<br>led_to: #A8 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **A name the text does not hold is dropped and counted, not a reason to hold the record back.** There is nothing to replace, so nothing of it can leak. Matching is as written, case included, so the probe measures the strict contract.<br>depends_on: #H1 |
| ☐ A2 | **A case-insensitive second look is proposed for step 23, not built here.** Qwen returned lower-case `marta` and `ingrid` capitalised, so both leaked. Both are in the held-out half, so changing the contract after seeing them would spoil that half.<br>depends_on: #H1 |
| ☐ A3 | **The probe's LLM client is `finder.LlamaFinder`**, separate from `model.py`: one request, no retry and no health check. Step 23 builds `LlamaSpanModel` on its prompt, grammar and `locate_names`.<br>depends_on: #H1 |
| ☐ A4 | **The probe applies the pipeline's filters to every finder** (jargon list, Q39; digit and detector-name filter, step 21) before scoring, and counts what they drop. It does **not** apply Q38's clipping at role tokens, so Qwen's spans on `[Shift leader]` show up as "other" (6 of 7). The record says so.<br>depends_on: #H1 |
| ☐ A5 | **Q55, proposed: Q47 stays dropped.** Qwen caught 9/9 lone family names in sentences; its misses (bare one-word field values, logins) are not what an expert list of family names would fix.<br>depends_on: #H1 |
| ☐ A6 | **The time budget fits:** about 0.17 s (GPU) and 0.36 s (CPU) per string, one call per string. The design's speed budget (open question 3) is still unset, so this is measured, not checked against a target.<br>depends_on: #H1 |
| ☐ A7 | **Proposed for step 27: a combined finder setup** (spans from Qwen and `trf`), since the two miss different people.<br>depends_on: #H1 |
| ☐ A8 | **The 64 example rows were not re-scored.** Their P2 and LLM columns describe the step 17 pipeline (`sm`, no referee) and the step 19 referee; since step 20 no hint is left, so several "hint, left by Pass 2" cells no longer describe the pipeline. The slides now say so and point to the step 27 benchmark; only the two Smith rows got a note from the probe.<br>depends_on: #H2 |

<details><summary>Minor details (5)</summary>

- M1 AI: PR #22 (step 21) was merged and no `feature/anonymizer-step22` branch was on GitHub, so the step is based on `main`; only the anonymizer repository changed.
- M2 AI: before the run, the prompt was smoke-tested on four sentences on the developer's running `llama-server` (8080); in one, `Mark 1 prototype tested by Mo`, Qwen listed every word. The prompt was not changed.
- M3 AI: the CPU figures came from a second `llama-server` on port 8081 with `-ngl 0`, started and stopped by the session. The developer's GPU server on 8080 was left running.
- M4 AI: boxes 4 and 5 are in dev-log (probe record, plan, design doc, debt and limitations, this record and the graph report). Box 4's runs used the box 3 code and changed nothing in it.
- M5 AI: the graph report names nothing from private material.

</details>

## Feature debt added
- The LLM finder drops a name whose case it changed (pay back in step 23, to confirm).
- The span probe set is small and written by the session.
- Updated: "Pass 2 has no LLM span finder yet" now points at the probe.

## Known limitations added
- Pass 2 never finds a login that holds a digit (`jdoe2`): the step 21 digit filter drops it from every finder.

## Open questions

Settled by Salvatore on 2026-12-03, after the PR was merged (dev-plan round 8):
- **Q55 / Q62:** Q47 is dropped.
- **Q63:** the case-insensitive second look goes into step 23.
- **Q64:** a combined Qwen + `trf` finder becomes a setup in step 23, measured in step 27.
- **Q65:** logins with a digit are left alone; logins should never show up in an entry.
- **Slides:** the examples were re-scored with today's setups (`trf` 61/64, Qwen3-8B 57/64, both finders 58/64), and the README updated: [operations-orchestra/anonymizer#24](https://github.com/operations-orchestra/anonymizer/pull/24).

<details><summary>Links and evidence</summary>

- PR → [operations-orchestra/anonymizer#23](https://github.com/operations-orchestra/anonymizer/pull/23)
- [Probe record](../anonymizer/2026-12-03-llm-finder-probe.md) · [Plan](../anonymizer/dev-plan.md) · [hint-referee design, L7 section](../design-docs/2026-12-03-anonymizer-llm-hint-referee.md#the-llm-span-finder-l7)
- [Known limitations](../known-limitations.md) · [feature debt](../feature-debt.md)
- Commits: anonymizer `6ed8c42` (box 1), `1996a0b` (box 2), `3b40173` (box 3), `ddd0dc5` (slides)
- graph → [2026-12-03-graph-report.md](2026-12-03-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-03-anonymizer-step22-llm-finder-probe |
| member | salvatore |
| product | anonymizer (step 22) |
| product_type | code |
| span | 2026-12-03 |
| approval | individual |
</details>
