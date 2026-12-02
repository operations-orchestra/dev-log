# Salvatore: anonymizer step 11, toy experiment

Salvatore ran step 11 of the anonymizer Pass 1 plan in Claude Code in the developer's own terminal, right after step 10. The result:

- **example-device**: new `example_device/raw_text.py`. `orchestra synth --people people.example.yaml [--overlay …]` writes, beside the Record, one raw record per free-text entry with an invented author and names (`source/raw_text/records.jsonl`), a synthetic shift list for them (`source/shiftlist.example/`), and `marks.jsonl`, the inserted names in the audit's JSONL format (Q20). Only `*.example.yaml` people files are read.
- **anonymizer**: new `anonymizer/toy.py`. `python -m anonymizer.toy OUT --people …` runs `Anonymizer.audit()` on the toy set, fills the sample from the marks, scores it with `audit.score()` unchanged, and prints a Pass 1 report (replaced, hints, misses, false positives).
- **Toy experiment**: recall 0.644 (tiny) and 0.742 (small), over-redaction 0.000. On-shift recall 0.875 and 0.975; every on-shift miss is the Q15 position rule. Report: [toy experiment](../anonymizer/2026-12-02-toy-experiment.md).
- **Tests**: `example-device/tests/test_raw_text.py` (12), `anonymizer/tests/test_toy.py` (9). 5 commits.
- **Gate green** in the image, run by the session: example-device suite passed, then 522 passed and 1 skipped.
- **PRs** → [anonymizer#12](https://github.com/operations-orchestra/anonymizer/pull/12), [example-device#3](https://github.com/operations-orchestra/example-device/pull/3)

## Goal

[Anonymizer Pass 1 plan](../anonymizer/dev-plan.md), step 11: Toy experiment.

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Merged step 10 (#11) and started step 11 ("Start step 11 in plan anonymizer").<br>led_to: #A1–#A8 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **The raw records are made after the Record, from it**, not inside the generator's fault scripts: one raw record per entry whose payload has `text` (elog, expert, summary), keeping its text, `t_start` as `t_event`, `known_at` as `t_recorded`, and the entry id as `native_id`. The Record itself is unchanged, so its content hash and every existing test stay as they were. It reads the Record through `RecordStore`, since SQL lives only in the aggregator.<br>depends_on: #H1 |
| ☐ A2 | **The generator writes its own synthetic shift list** (`source/shiftlist.example/`, `timezone: UTC`): three 8-hour shifts a day with two postings ([Shift leader, DAQ shifter], [DCS shifter, DQM shifter]) and day-long postings ([HCAL DOC], [Run coordinator, HCAL expert]), rotating through the people by id, up to the day of the latest `known_at`. The author of each raw record is whoever holds its `author_role` at `t_recorded`, written as full name (70 %) or login.<br>depends_on: #A1 |
| ☐ A3 | **The name mix**: 0, 1 or 2 mentions per record (weights 4:4:2); 25 % name someone not on shift; forms full 30, given 15, family 15, login 5, e-mail 10, nickname 10, typo 15 (two neighbouring letters swapped in the longest token of 5 or more); templates mid-sentence, possessive, or sentence-initial; e-mails always as "cc …". Seeded by the Record's seed (`"<seed>:names"`).<br>depends_on: #A1 |
| ☐ A4 | **Only `*.example.yaml` people files are read**, by name, in both the generator (`check_example`, before anything is generated) and the toy runner; `people.yaml` and any other name are refused.<br>depends_on: #H1 |
| ☐ A5 | **`marks.jsonl` sits beside `planted.json`** (what was hidden in the data, not part of it), one line per raw record: `{native_id, source, marked, wrongly_replaced: []}`. Marks are the inserted strings as written, deduplicated per record; only the free text is marked.<br>depends_on: #A3 |
| ☐ A6 | **The toy runner lives in the anonymizer** (`anonymizer/toy.py`), not the `orchestra` CLI, so example-device does not import the anonymizer (the boundary rules). It fills `marked` from the marks and, because the marks are complete, lists as `wrongly_replaced` every replaced stretch that overlaps no marked name. A sampled record with no marks line stops it. `--force` replaces an earlier sample of the same set.<br>depends_on: #A5 |
| ☐ A7 | **The Pass 1 report covers every record, not just the audit sample**, and names each miss and false positive (the data is synthetic). It writes nothing.<br>depends_on: #A6 |
| ☐ A8 | **The experiment ran on tiny and small, seed 1, audit seed 0, n 200**, with the five people of `anonymizer/tests/fixtures/people.example.yaml` and its overlay, in the image with the network off. The on/off-shift split in the report came from a scratch script, not committed.<br>depends_on: #A6, #A7 |

<details><summary>Minor details (6)</summary>

- M1 AI: `main` was at `fe8d19a` (anonymizer, step 10 merged) and `4ae4752` (example-device); both step branches were cut from them. No step 11 branch existed on GitHub.
- M2 AI: tests ran in `operations-orchestra:latest` with the skill's `docker run` command.
- M3 AI: boxes 1–4 each started red for the right reason (module or name missing; box 4: `toy.report` missing). Box 5 is the dev-log only.
- M4 AI: the first gate run failed `test_sql_lives_only_in_the_aggregator`: `raw_text.py` read `record.db` with `sqlite3`. It now uses `RecordStore`; the rerun of the experiment gave identical output.
- M5 AI: the example-device test for box 1 checks the shift list by parsing it directly, so example-device tests do not depend on the anonymizer.
- M6 AI: graph rebuilt with `graphify update .` (code only). The report names nothing from private material.

</details>

## Feature debt added
- A sentence-initial given name is not joined to its replaced family name (toy finding).
- The toy generator is narrow (#A3).
- Partly paid: the audit has a command line for toy sets (`python -m anonymizer.toy`), not yet for real records (#A6).

## Known limitations added
- A common-word given name at the start of a sentence can leak next to its replaced family name.
- The toy experiment's recall measures the generator's mix, not Pass 1 (#A3).
- The toy experiment cannot measure over-redaction.
- In the toy experiment every inserted name is in the free text, as a directory form or a typo (#A3, #A5).
- The toy runner labels wrong replacements by their text (#A6).

## Open questions
- **Retune Q15?** Every on-shift miss was a sentence-initial common-word name. The cheap fix (join a hint to an adjacent replaced span of the same person) is logged as feature debt; whether to relax the rule itself waits for Pass 2.
- **Next task:** anonymizer step 12, wrap-up.

<details><summary>Links and evidence</summary>

- PRs → [anonymizer#12](https://github.com/operations-orchestra/anonymizer/pull/12), [example-device#3](https://github.com/operations-orchestra/example-device/pull/3)
- Box 1, A1–A4 → example-device `2157aab`, `5e16f37`
- Box 2, A5 → example-device `9c601f1`
- Box 3, A6 → anonymizer `f3cd870`
- Box 4, A7 → anonymizer `c80d6e3`
- Box 5, A8 → [toy experiment](../anonymizer/2026-12-02-toy-experiment.md), [known limitations](../known-limitations.md), [feature debt](../feature-debt.md)
- graph → [2026-12-02-graph-report.md](2026-12-02-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-02-anonymizer-step11-toy-experiment |
| member | salvatore |
| product | anonymizer (step 11) |
| product_type | code |
| span | 2026-12-02 |
| approval | individual |
</details>
