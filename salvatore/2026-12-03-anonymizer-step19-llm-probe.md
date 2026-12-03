# Salvatore: anonymizer step 19, a local LLM as the hint referee (probe)

Salvatore ran step 19 in Claude Code in the developer's own terminal and asked for all three candidate models to be benchmarked. The result:

- **llama.cpp and three models** on the laptop (Apple M5 Pro, 48 GB): `llama-server` build 12418 from conda-forge, Qwen3-8B Q4_K_M, Gemma 3 4B it QAT Q4_0 and Llama 3.2 3B Instruct Q4_K_M, at pinned Hugging Face revisions, each run on GPU (Metal) and on CPU only.
- **A labelled synthetic probe set** of 68 hints (`tests/fixtures/hint_probe.example.yaml`), a **hint referee interface** with tag, LLM and fixed backends (`anonymizer/referee.py`), and **`python -m anonymizer.probe`**.
- **Qwen3-8B is the only model clearly better than the tags:** 35/35 people and 21/31 words, against 28/35 and 15/31 for `en_core_web_trf`. It catches all 13 lowercase people (`trf` 6/13) and gets `HB` right in all 21 sentences. Like the tags, it reads sentence-start `Will`/`Mark` as the person. 0.1 s per hint on GPU, 0.5 s on CPU ([probe record](../anonymizer/2026-12-03-llm-probe.md)).
- **Gate green** in the `operations-orchestra:latest` image: example-device 123 passed; anonymizer 749 passed, 1 skipped.
- **PR** (merged by Salvatore on 2026-12-03, merge commit `37a9973`) → [operations-orchestra/anonymizer#19](https://github.com/operations-orchestra/anonymizer/pull/19). The results are also two slides in `anonymizer/docs/slides.md` and a README section, added at Salvatore's request.

## Goal

[Anonymizer plan](../anonymizer/dev-plan.md), step 19: Probe: a local LLM as the hint referee ([design](../design-docs/2026-12-03-anonymizer-llm-hint-referee.md), L1–L5).

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Chose the three models from the session's suggestion: Qwen3-8B Q4_K_M with thinking off, Gemma 3 4B it QAT Q4_0, Llama 3.2 3B Instruct Q4_K_M; temperature 0, fixed seed, an answer constrained to `person`/`word`.<br>led_to: #A1, #A4 |
| ☐ H2<br>🎯 Direction | Asked for all three to be tried and benchmarked, and started step 19.<br>led_to: #A1, #A2, #A3, #A5, #A6 |
| ☐ H3<br>✅ Approval | Approved the push and PR, and asked for the result tables in the slides and an updated README (commit `986a7c6`). |
| ☐ H4<br>🎯 Direction | Confirmed L4 (Qwen3-8B as the hint referee, `trf` as the fallback) and decided that the LLM referee identifies `HB` instead of leaving it as jargon (L6, supersedes Q51). |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **llama.cpp from conda-forge through `pixi global install llama.cpp`** (MacPorts' 0.9.0 is old, Homebrew is not installed). Models in `~/models/gguf/`, outside every repository, downloaded at pinned revisions; GGUFs from `Qwen/`, `ggml-org/` and `bartowski/` (none gated).<br>depends_on: #H1 |
| ☐ A2 | **The probe set was written in this session.** The walkthrough's sentences were not kept, so the set reproduces its groups, its counts and the five lowercase leaks the design doc names; all candidates are invented. Two entries are `ambiguous` and unscored: `Will restart the run after the access.` and the second `Victor`.<br>depends_on: #H2 |
| ☐ A3 | **Referee interface:** `HintReferee.judge(text, hint, candidate) -> "person" \| "word"`, raising on failure. `TagReferee` checks a PERSON entity over the hint first (so `Mark` tagged both PERSON and VERB is replaced, as Q48 says), then PROPN for lowercase and `VERB` for the rest. The referee is not wired into the anonymizer yet (feature debt).<br>depends_on: #H2 |
| ☐ A4 | **The LLM question** marks the hint as `[[word]]` in the sentence, names the candidate, and is sent with `grammar: root ::= "person" \| "word"`, `temperature 0`, `seed`, `max_tokens 4` and `chat_template_kwargs.enable_thinking = false`. The prompt was written once and not tuned on the set.<br>depends_on: #H1 |
| ☐ A5 | **The container reaches the host as `host.docker.internal`, only when given with `--allow`.** It is not added to the default local names. This needed no code change, so the box 5 test went green at once.<br>depends_on: #H2 |
| ☐ A6 | **L4 is proposed, not decided:** the LLM referee (Qwen3-8B) for lowercase hints, `trf`'s PERSON-or-PROPN rule as the fallback setup. Written into the design doc and the probe record as a proposal to confirm.<br>depends_on: #H2 |

<details><summary>Minor details (5)</summary>

- M1 AI: no `feature/anonymizer-step19` branch existed on GitHub; the step is based on `main` (step 18 had no PR).
- M2 AI: `sm` tags `Mark` in `The tracker tripped. Mark the run bad.` as both PERSON and VERB, so the real-pipeline test uses `Mark the run bad.` alone.
- M3 AI: one Gemma GPU call hit the 60 s timeout; the rerun answered it at once. A second Qwen GPU run gave the same 68 verdicts.
- M4 AI: `trf` was installed into a scratch `SITE` folder as in step 17, and run with `--network none`.
- M5 AI: the graph report names nothing from private material. The dev-log commit also carries the round 6 walkthrough changes left uncommitted by the previous session (the hint-referee design doc, Q47–Q52 in the plan, the pointer in the anonymizer design).

</details>

## Feature debt added
- The hint referee is built but not used by the anonymizer.
- `LlamaReferee` makes one attempt per hint, with a 60 s timeout.
- The probe set is small and written by the session.

## Known limitations added
- The LLM referee reads a sentence-start modal or verb as the person (and `Mark 1 prototype`, `the victor`, `the dean`).
- LLM verdicts are repeatable on one backend only (GPU and CPU differ in 1–2 of 68).

## Open questions
- ~~**L4:** confirm the LLM referee for lowercase hints (A6).~~ **Decided** by Salvatore: Qwen3-8B is the referee, `trf` the fallback (H4).
- **Q48 for capitalised hints:** the LLM does no better on `Will`/`Mark` (6/6 read as the person) but gets `HB` right 21/21, where Q51 chose jargon wins. Keep Q48 and Q51, or let the LLM referee decide `HB`? **`HB` decided** by Salvatore: the LLM referee decides it, no longer left as jargon (L6, supersedes Q51; H4). Q48 for `Will`/`Mark` stays open.
- **Production hardware:** only the laptop was measured; GPU or CPU in the experiment's network is still open, as is sharing a server with the summarizer.
- **The prompt:** one untuned wording; a held-out half of a larger set is needed before tuning it.

<details><summary>Links and evidence</summary>

- PR → [operations-orchestra/anonymizer#19](https://github.com/operations-orchestra/anonymizer/pull/19)
- [Probe record](../anonymizer/2026-12-03-llm-probe.md) · [design](../design-docs/2026-12-03-anonymizer-llm-hint-referee.md) · [plan](../anonymizer/dev-plan.md)
- [Known limitations](../known-limitations.md) · [feature debt](../feature-debt.md)
- graph → [2026-12-03-graph-report.md](2026-12-03-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-03-anonymizer-step19-llm-probe |
| member | salvatore |
| product | anonymizer (step 19) |
| product_type | code |
| span | 2026-12-03 |
| approval | individual |
</details>
