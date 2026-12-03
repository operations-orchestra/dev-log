# Salvatore: anonymizer step 20, the hint referee wired into Pass 2

Salvatore started step 20 in Claude Code in the developer's own terminal. The result:

- **The hint referee is a required setting of `Pass1Anonymizer`**, next to the span finder. Every Pass 1 hint that no finder span confirms is sent to the referee with its candidate's name (given and family name from the people directory). `person` → the role token, `word` → left in the text. Q36's "left in the text" is gone (Q56).
- **A failing referee, a broken answer or a hang holds the record back** (Q16): `referee.run_referee`, and a hard deadline on every Pass 2 call, finder and referee (`pass2_deadline`, default 30 s).
- **`LlamaReferee`** has a 10 s timeout, one retry and a start-up health check (`/health`, then one synthetic question). If the check fails, start-up fails with `ModelLoadError`.
- **L6:** `HB` reaches the referee as a hint. As Q59 predicted, it already was one (all caps), so this box needed only a test.
- **Gate green** in the `operations-orchestra:latest` image: example-device 123 passed; anonymizer 802 passed, 1 skipped.
- **PR** → [operations-orchestra/anonymizer#21](https://github.com/operations-orchestra/anonymizer/pull/21)

## Goal

[Anonymizer plan](../anonymizer/dev-plan.md), step 20: Wire the hint referee into Pass 2 (`anonymizer.py`, `replace.py`, `referee.py`) (Q56, Q58).

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Started step 20 of the anonymizer plan.<br>led_to: #A1, #A2, #A3, #A4, #A5, #A6, #A7 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **`referee` is a required positional setting**, after `model`: `Pass1Anonymizer(people, shifts, model, referee)`. As with `model`, no caller can run without it by accident. Every existing test now passes `FixedReferee("word")`, which keeps their old behaviour (hints not confirmed by a finder span are left).<br>depends_on: #H1 |
| ☐ A2 | **`replace.pass2` takes a `judge` callable** (`hint → verdict`), keyword-only and required, so `replace.py` knows nothing about texts sent out or candidates. The anonymizer builds it from `run_referee(referee, Pass1 text, hint, candidate, deadline)`. A hint counts as confirmed only when a finder span overlaps it **after clipping** (Q38). A span that lay inside a Pass 1 token confirms nothing.<br>depends_on: #H1 |
| ☐ A3 | **The candidate is "Given Family"** from the people directory. Several ids (a shared name) are joined with " or ". With no ids it is "a person on shift"; the matcher never produces that case. This is raw personal data, so it goes only where the text goes (`check_endpoint`). Logged as a known limitation.<br>depends_on: #H1 |
| ☐ A4 | **The counters:** a hint the referee replaces counts in `replaced` (or `removed`) and in `found_by_model`. A hint it keeps counts in `unresolved_hints`, so the audit still samples those records (Q17).<br>depends_on: #H1 |
| ☐ A5 | **The deadline** is `Pass1Anonymizer(pass2_deadline=30.0)`, per call. Each call runs in a daemon thread (`model.call_with_deadline`); `None` calls the client directly. 30 s is above `LlamaReferee`'s worst case with its defaults (2 × 10 s), so its own timeout fires first. A hung thread is abandoned, not killed (logged as feature debt).<br>depends_on: #H1 |
| ☐ A6 | **`LlamaReferee` retries transport failures only** (no connection, a timeout, an HTTP error, a malformed reply). An answer outside person/word is not retried, since the question is deterministic. The health check sends a fixed synthetic question (`Asked Jane Doe about the plots.`), never record text. `python -m anonymizer.probe` passes `check=False`, because it counts failed calls itself.<br>depends_on: #H1 |
| ☐ A7 | **The toy experiment's default referee follows the model:** `TagReferee(<pipeline>)` for a spaCy pipeline name (the `trf`-style setup of Q56), and `FixedReferee("word")` for `stub` or a model given as an object. "Pass 1 alone" always uses `word`. Step 21's named setups replace this.<br>depends_on: #H1 |

<details><summary>Minor details (5)</summary>

- M1 AI: `feature/anonymizer-step20` did not exist on GitHub (only an old `feature/anonymizer-step2`); step 19's PR #19 was merged, so the step is based on `main`.
- M2 AI: boxes 6 (L6, `HB`) and 7 (the rest of the tests) went green at once. They test behaviour that already existed (Q59) or was built in boxes 2–5. Boxes 1–5 each went red first, for the right reason.
- M3 AI: the step's new tests are in `tests/test_referee_wiring.py`. `pass2`'s own tests are in `test_replace.py`, `LlamaReferee`'s in `test_referee.py` (the stub server gained `/health`, failing first calls and a delay), and the toy setting's in `test_toy.py`.
- M4 AI: known limitations: the jargon-initials entry now says the referee decides (L6). Two entries added: a hint the referee keeps, and the candidate's name sent to the referee.
- M5 AI: the graph report names nothing from private material.

</details>

## Feature debt added
- A Pass 2 call that misses its deadline is abandoned, not stopped (its thread runs on).
- The toy experiment's tag referee loads the spaCy pipeline a second time (paid by step 21's setups).

Paid back: "the hint referee is built but not used", "`LlamaReferee` makes one attempt per hint, with a 60 s timeout", "Pass 2 timeouts are the model client's job".

## Known limitations added
- A hint the referee calls a word stays in the text, and is counted as unresolved; a referee failure or a missed deadline holds the whole record back.
- The referee is told the candidate's full name (local or private-network referees only).

## Open questions
- **Default timeouts:** 10 s per `LlamaReferee` request and a 30 s Pass 2 deadline are guesses from the laptop probe (0.5 s per hint on CPU). Set them from the step 27 benchmark and the production hardware.

<details><summary>Links and evidence</summary>

- PR → [operations-orchestra/anonymizer#21](https://github.com/operations-orchestra/anonymizer/pull/21)
- [Plan](../anonymizer/dev-plan.md) · [hint-referee design](../design-docs/2026-12-03-anonymizer-llm-hint-referee.md) · [probe record](../anonymizer/2026-12-03-llm-probe.md)
- [Known limitations](../known-limitations.md) · [feature debt](../feature-debt.md)
- Commits: `ccf8686` (box 1), `8c03688` (box 2), `e00ed19` (box 3), `fd49647` (box 4), `c860957` (box 5), `4e6e216` (box 6), `b5da7f5` (box 7)
- graph → [2026-12-03-graph-report.md](2026-12-03-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-03-anonymizer-step20-referee-wiring |
| member | salvatore |
| product | anonymizer (step 20) |
| product_type | code |
| span | 2026-12-03 |
| approval | individual |
</details>
