# Salvatore: anonymizer step 27, every setup measured from scratch

Salvatore asked to start step 27. The result:

- **A benchmark harness**, `python -m anonymizer.bench`. It runs each input end to end, Pass 1 then Pass 2, through Pass 1 alone and the four setups (`trf`, `qwen`, `combined`, `combined-tags`). For each input it records the output, the replaced stretches, the time, the Pass 1 hints and the referee calls. An input is a text (with its people on shift, roles and word list) or a whole record against a shift list.
- **Five input sets:** the test suite's 306 distinct texts (captured by a pytest plugin, `bench collect`, with the context and pinned output each test gives), the slides' 64 example rows with their **right outputs written down** (`bench_slides.py`), the hint probe set (182, candidate on shift so Pass 1 makes the hint), the span probe set (60) and the `small` toy set (392 records).
- **Scores per set and setup:** people caught, words kept, extra replacements, rows right, held back, time, hints and referee calls per text, and for the toy set audit recall and over-redaction.
- **Results** ([benchmark record](../anonymizer/2026-12-03-benchmark.md)): no setup wins everywhere. Toy recall: `trf` 0.993, both combined setups 1.000, `qwen` 0.982. Toy over-redaction: 0 for `trf`, 0.018 for every setup with the Qwen finder (`cc` before `[email]`, `HCAL DOC`, `call`). Slides: `trf` 62/64, `combined-tags` 58, `qwen` and `combined` 55. Hint probe: `qwen` 148/179, `trf` 127. Span probe: `combined` 57/60, `trf` 54. Time per toy record: 19 ms for `trf`, about 200 ms for the Qwen setups. Held back: 2 and 9 of 3,012 LLM-setup inputs in the two runs, none for `trf`.
- **Slides updated from it:** five mark columns per example row, a new score slide, the known-failures slides rewritten for step 24, and a benchmark slide. `docs/rescore_examples.py` is gone, and with it the `LlamaFinder` alias.
- **Targets agreed** (Q42), on 4 December: recall ≥ 0.99 shown on an audit of about 400 marked names, over-redaction ≤ 0.03, held back ≤ 0.5 %, time ≤ 1 s per record. Still to check against an audit of real records (Q61).
- **Slides checked** against the final run, row by row, and a slide added with both probe sets per group (`f086f71`).
- **Gate green** in the `operations-orchestra:latest` image: example-device 126 passed; anonymizer 1016 passed, 1 skipped.
- **PR** → [operations-orchestra/anonymizer#29](https://github.com/operations-orchestra/anonymizer/pull/29)

## Goal

[Anonymizer plan](../anonymizer/dev-plan.md), step 27: measure every setup from scratch (Q67).

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Asked to start step 27, as planned in round 8 (Q67: every test input, the slides, both probe sets and the toy set, through Pass 1 only and the four setups).<br>led_to: #A1, #A2, #A3, #A4, #A5, #A6, #A7, #A8 |
| ☐ H2<br>🎯 Direction | Agreed with the proposed targets (A8); asked to push and open the PR, to check that every example on the slides is up to date, and to put the results table on the slides.<br>depends_on: #A8 · led_to: #A9 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **The test-suite texts are captured, not copied by hand.** A pytest plugin (`bench_capture`) wraps `variants`, `match`, `pass1` and `Pass1Anonymizer._rewrite`, and records each text with its people, roles and word list, for tests that pass. A text whose variants were built by hand (no people to rebuild them from) is left out; there were none. `test_bench.py` is left out, since it runs the other sets.<br>depends_on: #H1 |
| ☐ A2 | **"The output it expects where it pins one" = the output the test's own run gave**, kept only when every test running that text in that context agrees. These pins are mostly Pass 1's own output, so for Pass 2 setups a missed pin is usually a catch. The report uses them as a Pass 1 regression check (76/76) and counts how often each setup changes Pass 1's output. They do not measure accuracy.<br>depends_on: #H1 |
| ☐ A3 | **The slides' right outputs are written down**, one per text, with `{{a|b}}` where the slides leave a choice: role or `[person]` for an over-the-limit typo, `Yuval` kept or replaced, the second `Victor` either way (Q60 c), `Asked Mr. [person]` or `Asked [person]`. The 5 author and broken-Pass-2 rows are not run. The *Known failures* rows use the tracked word lists (step 24), and the row that added `victor` to the list was dropped, since step 24 lists it.<br>depends_on: #H1 |
| ☐ A4 | **In the hint probe set, the candidate is on shift as Shift leader with the tracked word lists**, and a hint that is not a name form (`HB`) becomes the candidate's nickname. Pass 1 then makes every entry's hint, except three kinds it decides alone: `pat` (short, left), `Turner` (not a word, replaced), `Mark` before a number (Q60 b).<br>depends_on: #H1 |
| ☐ A5 | **A name is put back for each role token of the probe sentences** (`[Shift leader]` → an invented person on shift with that role), so Pass 1 writes the token and Pass 2's clipping protects it (Q38). The first run passed the tokens as raw text, and the Qwen finder's spans inside them counted as 14 extra replacements per Qwen setup. The put-back names are neither scored nor extra.<br>depends_on: #H1 |
| ☐ A6 | **A row is right** when every output matches, every target is right, nothing else is replaced, and for the toy set every mark is covered and nothing wrongly replaced. A held-back input is never right, and its targets and marks are not counted for recall (it never reaches the Record).<br>depends_on: #H1 |
| ☐ A7 | **Times are from the first run, scores from the final run.** The final run, made with the final code, took 43 min on a busy laptop (load 11–13), against 16 min for the first. The tests, slides and toy scores are the same in both runs except for held-back inputs, so it was not re-run a third time. Held-back counts are given for both runs.<br>depends_on: #H1 |
| ☐ A8 | **Proposed targets:** recall ≥ 0.99 *and a sample big enough to show it* (about 400 marked occurrences: a 200-record sample can show a 95 % lower bound of only 0.978, even with no miss), over-redaction ≤ 0.03, held back ≤ 0.5 %, time ≤ 1 s per record. Proposals only: the team sets them from an audit of real records (Q61).<br>depends_on: #H1 |

| ☐ A9 | **Slides checked row by row** against the final run's outputs: every printed output and note matched. Changed: slide 3's held-back row is noted; the step 19 slides note that *Mark* before a number no longer reaches a referee (step 24); a slide adds both probe sets end to end per group. The results table was already the benchmark slide; its rows now read as in the summary.<br>depends_on: #H2 |

<details><summary>Minor details (7)</summary>

- M1 AI: no `feature/anonymizer-step27` branch was on GitHub; step 26 (PR #28) is merged, so the step is based on `main`. Only the anonymizer repository changes; the toy set is generated by the unchanged `orchestra synth`.
- M2 AI: `load_setup` takes an already loaded `SpacyModel` (`spacy_model=`), so the three `trf`-based setups share one pipeline in the bench; `Traced` and the facade's counters gain `hints` (every Pass 1 hint); `toy.load_context` is factored out of the toy runner for the bench.
- M3 AI: box 2's first tests were written after its code. To show red, they were run against the box 1 commit, with the new modules moved away: collection failed on the missing `bench_slides`. Every later fix was test-first.
- M4 AI: 7 of the final run's 9 held-back inputs failed within 1.3 s, not by a timeout. Not reproduced in 160 retries; the bench kept only the exception type then. It now keeps the `Pass2Unavailable` message and each cause's type (never the text).
- M5 AI: the benchmark runs in the image with the network on, to reach `llama-server` on the host as `host.docker.internal` (allowlisted by `--allow`); the gate keeps `--network none`. All inputs are synthetic.
- M6 AI: the slides were not re-rendered to PDF in this session.
- M7 AI: the graph report names nothing from private material.

</details>

## Feature debt added
- **The benchmark's test-suite texts have no labels**: only the 94 pins, mostly Pass 1's output.
- **The benchmark keeps only why an input was held back, not the server's side**: log `llama-server` errors next to a run on the experiment's server.

Paid back: "`finder.LlamaFinder` is kept as an alias" (step 23). Measured, still open: "Pass 2 is called once per string" (about 200 ms per toy record with the Qwen setups), "No recall or over-redaction targets yet" (step 27 numbers and a proposal), "Pass 2 replaces run numbers" (none on the toy set).

## Known limitations added
- **The Qwen3-8B finder reads some words next to tokens as names** (`cc [email]`, `HCAL DOC`, `Straße`, `Case A`): 0.018 over-redaction on the toy set for every setup that uses it.
- **An LLM setup holds back a record now and then**: about one input in 200 stalls for 10 s; 2 to 9 of 3,012 inputs held back per run on a laptop server.

## Open questions
- **Which setup goes forward**: for the team, from an audit of real records checked against the agreed targets (Q61). The report suggests auditing `trf` and `combined-tags` side by side before any prompt tuning.

<details><summary>Links and evidence</summary>

- PR → [operations-orchestra/anonymizer#29](https://github.com/operations-orchestra/anonymizer/pull/29)
- [Benchmark record](../anonymizer/2026-12-03-benchmark.md) · [Plan](../anonymizer/dev-plan.md) · [known limitations](../known-limitations.md) · [feature debt](../feature-debt.md)
- Commits: anonymizer `1563fee` (box 1), `02bf711`, `2240504`, `b631aab` (box 2), `c7ca566`, `6bbc545`, `723b075` (box 3), `1475a59`, `f086f71` (box 4)
- graph → [2026-12-03-graph-report.md](2026-12-03-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-03-anonymizer-step27-benchmark |
| member | salvatore |
| product | anonymizer (step 27) |
| product_type | code |
| span | 2026-12-03 |
| approval | individual |
</details>
