# Salvatore: anonymizer step 23, `LlamaSpanModel` and the LLM setups

Salvatore asked to measure every Pass 2 setup from scratch and chose to do step 23 first. The result:

- **`LlamaSpanModel`** (`anonymizer/finder.py`): Qwen3-8B as the Pass 2 span finder. It uses the same client as `LlamaReferee` (`anonymizer/llama.py`): the endpoint check, a 10 s timeout, one retry, and a start-up health check. The jargon list applies inside the finder; the digit and detector-name filter applies in `run_pass2`.
- **The case-insensitive second look (Q63):** a returned name not found as written is looked up again ignoring case, still as a whole word. Qwen's `Marta` now finds `marta`.
- **Four setups** (`anonymizer.setups`):
  - `trf`: `en_core_web_trf` finder, tag referee;
  - `qwen`: Qwen finder, Qwen referee;
  - `combined`: the spans of both finders (`model.CombinedModel`), Qwen referee;
  - `combined-tags`: the spans of both finders, tag referee.

  `load_setup` takes `llm_url` and `allow`; `python -m anonymizer.toy` takes `--llm-url` and `--allow`.
- **The plan:** decision round 8 gained Q66 (both combined variants) and Q67 (measure everything from scratch). Step 27 is now that measurement: every test input, the slides, both probe sets and the toy set, through Pass 1 only and the four setups.
- **Gate green** in the `operations-orchestra:latest` image: example-device 123 passed; anonymizer 910 passed, 1 skipped (911 with `--run-model`). Also checked live: all four setups load against `llama-server` on the host.
- **PR** → [operations-orchestra/anonymizer#25](https://github.com/operations-orchestra/anonymizer/pull/25)

## Goal

[Anonymizer plan](../anonymizer/dev-plan.md), step 23: `LlamaSpanModel` (`model.py`).

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Asked to re-measure everything from scratch with Pass 1 only, Pass 2 with `trf`, with Qwen, and with `trf` and Qwen. Chose: every unit test's inputs, both referee variants for the combined finder, and step 23 first.<br>led_to: #A1, #A2, #A3, #A4, #A5, #A6 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **`LlamaSpanModel` lives in `finder.py`, not `model.py`** as the plan's heading says. `finder.py` imports `model.check_endpoint` (through `llama.py`), so putting the class in `model.py` would make an import cycle. `model.py` holds `CombinedModel`.<br>depends_on: #H1 |
| ☐ A2 | **The shared part is `llama.LlamaClient`:** the endpoint, the timeout, the retries, the seed, the request body and `/health`. `LlamaReferee` was refactored onto it with no change in behaviour; every referee test passes unchanged. Each part keeps its own question, answer check and synthetic health question.<br>depends_on: #H1 |
| ☐ A3 | **`LlamaFinder` stays as an alias** so `docs/rescore_examples.py` (PR #24) keeps working; logged as feature debt. The probe keeps its own settings: a 60 s timeout, no retry, no health check.<br>depends_on: #H1 |
| ☐ A4 | **Setup names:** `qwen`, `combined` and `combined-tags`. The default LLM url is `http://127.0.0.1:8080`, with label `qwen3-8b`. The `trf` part of a combined setup and the tag referee share one loaded pipeline.<br>depends_on: #H1 |
| ☐ A5 | **`CombinedModel` concatenates the spans; overlaps merge downstream** (`replace.pass2`), so `marta` found by both finders is one replacement. If either part raises, the record is held back.<br>depends_on: #H1 |
| ☐ A6 | **Step 27 is rewritten** to the measurement Salvatore asked for (Q67). For "every unit test", the plan reads it as every input text the tests hold, with the context each test gives and the output it pins where it pins one: the tests themselves assert Pass 1 behaviour with stub models.<br>depends_on: #H1 |

<details><summary>Minor details (5)</summary>

- M1 AI: no `feature/anonymizer-step23` branch was on GitHub and PR #23 (step 22) was merged, so the step is based on `main`. PR #24 (slides re-score) is still open; it touches only docs.
- M2 AI: box 3's tests went green at once: `run_pass2` already turns a finder error into `Pass2Unavailable`, and box 1 made a broken answer raise one. Box 7 (tests against a stub server) has no commit of its own; each box's tests are in its commit. Boxes 5 and 6 share one commit, since both are in `setups.py`.
- M3 AI: `StubLlama` (tests) now takes a callable answer, so one stub can health-check a finder and a referee together.
- M4 AI: the step 21 toy test that used `qwen` as an unknown setup now uses `qwen3`.
- M5 AI: the graph report names nothing from private material.

</details>

## Feature debt added
- The combined finder calls its finders one after the other.
- `finder.LlamaFinder` is kept as an alias.

Paid back: "Pass 2 has no LLM span finder yet"; "The LLM finder drops a name whose case it changed".

## Known limitations added
- The combined setups keep the false positives of both finders.

## Open questions
- **Step 27:** the measurement now has to be built. Is the reading of "every unit test" in A6 right?

<details><summary>Links and evidence</summary>

- PR → [operations-orchestra/anonymizer#25](https://github.com/operations-orchestra/anonymizer/pull/25)
- [Plan](../anonymizer/dev-plan.md) · [hint-referee design, L7](../design-docs/2026-12-03-anonymizer-llm-hint-referee.md#the-llm-span-finder-l7) · [finder probe](../anonymizer/2026-12-03-llm-finder-probe.md)
- [Known limitations](../known-limitations.md) · [feature debt](../feature-debt.md)
- Commits: anonymizer `0aa2690` (box 1), `1335e6c` (box 2), `81b4620` (box 3), `3f651a6` (box 4), `faf39c6` (boxes 5, 6)
- graph → [2026-12-03-graph-report.md](2026-12-03-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-03-anonymizer-step23-llama-span-model |
| member | salvatore |
| product | anonymizer (step 23) |
| product_type | code |
| span | 2026-12-03 |
| approval | individual |
</details>
