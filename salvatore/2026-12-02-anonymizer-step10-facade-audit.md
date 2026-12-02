# Salvatore: anonymizer step 10, facade and audit

Salvatore ran step 10 of the anonymizer Pass 1 plan in Claude Code in the developer's own terminal, right after step 9. The result:

- **anonymizer**: new `anonymizer/anonymizer.py` with `Pass1Anonymizer(people, shifts, model=StubModel(), words=None, cache_size=64)`: `anonymize(record)`, `trace(record)` and `audit(records, dir, n, seed, hint_cap)`. New `anonymizer/audit.py`: `Traced`, `sample`, `export`, `score` and `AuditScore`. `replace.py` gains `pass1_edits` and `to_original` (Pass 2 offsets mapped back to the raw text). The `Anonymizer.audit` protocol now writes the sample for review instead of returning a recall.
- **Tests**: `tests/test_anonymizer.py` (18), `tests/test_audit.py` (22), and one in `tests/test_replace.py`. 8 commits, one per box.
- **Gate green** in the image, run by the session: 108 passed, then 513 passed and 1 skipped.
- **PR** → (opened on approval)

## Goal

[Anonymizer Pass 1 plan](../anonymizer/dev-plan.md), step 10: Facade and audit (`anonymizer.py`).

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Merged step 9 (#10) and started step 10 ("Start step 10 in plan anonymizer").<br>led_to: #A1–#A9 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **The facade looks people up once per record, `on_shift_any(t_event, t_recorded)`, and uses those roles for every token** in the text and fields (Q1, Q6). The author's role comes from `on_shift(t_recorded)` only, matched against the variants of just those people (Q1, Q21). Empty strings are not sent to Pass 2; every other string value is, one `find` call each.<br>depends_on: #H1 |
| ☐ A2 | **Counters count spans, not tokens in the output.** Each replaced span is a role token unless it is an e-mail or its token is `[person]` (then `removed`); every span Pass 2 applied also counts in `found_by_model`. A Pass 2 span over a Pass 1 token is therefore counted twice (known limitation; never with the stub).<br>depends_on: #A1 |
| ☐ A3 | **The variants cache is an LRU of 64 crews** (`cache_size`), keyed by the frozenset of ids on shift. Records arrive roughly in time order, so a few crews suffice; the bound keeps a long replay from growing memory. The matcher's compiled automaton is *not* cached yet (existing feature debt from step 7).<br>depends_on: #H1 |
| ☐ A4 | **`trace(record)` returns `audit.Traced`**: the raw record, the `Anonymized`, the replaced stretches of the raw text (both passes, overlaps merged) and the number of Pass 1 hints no Pass 2 span overlaps. `anonymize()` is `trace().anonymized`. A hint is "unresolved" when no Pass 2 span overlaps it, in the text or any field.<br>depends_on: #A1 |
| ☐ A5 | **`sample` is independent of input order**: records are sorted by (source, native_id), `n` is split across sources in proportion by largest remainder (ties by source name), each stratum drawn with one `random.Random(seed)`, then up to `hint_cap` more records with unresolved hints. `n` ≥ the population takes everything. Defaults: `n=200`, `seed=0`, `hint_cap=50`.<br>depends_on: #A4 |
| ☐ A6 | **The JSONL entry adds `replaced: [[start, end], …]`** to the plan's fields, since recall needs the replaced stretches in raw-text offsets. `raw` and `anonymized` are the free text only, not `fields` (feature debt). Pass 2 spans are mapped back with `replace.to_original`: an end or start inside a token stretches over everything it replaced.<br>depends_on: #A4 |
| ☐ A7 | **`export` writes only into a folder named `audit`** (so the `audit/` `.gitignore` rule applies), creates it 0700, writes `sample.jsonl` 0600 with `O_EXCL`, and never overwrites a sample, which may hold reviews.<br>depends_on: #H1 |
| ☐ A8 | **Scoring rules.** Marks match whole word and case-sensitively, every occurrence counts, and duplicates in one entry count once. An occurrence is covered when replaced stretches cover all of it but white space. A replacement is wrong when its raw text equals a `wrongly_replaced` entry. A marked name absent from the raw text, or a wrong entry matching no stretch, stops scoring with the line number only. Recall and over-redaction are `None` when undefined. `str(AuditScore)` prints aggregates only.<br>depends_on: #A6 |
| ☐ A9 | **`Anonymizer.audit(records, dir, *, n, seed, hint_cap) -> Path`** replaces the skeleton's `audit(sample, marked) -> float`: it anonymizes, samples and exports; scoring is `audit.score(dir)` once reviewers have marked the file. Records Pass 2 holds back are left out of the sample.<br>depends_on: #A5, #A7, #A8 |

<details><summary>Minor details (6)</summary>

- M1 AI: `main` was at `c892c6a` (step 9 merged), and the step branch was cut from it. No step 10 branch existed on GitHub.
- M2 AI: tests ran in `operations-orchestra:latest` with the skill's `docker run` command.
- M3 AI: boxes 1–6 each started red for the right reason (module or name missing, cache or trace absent, or overlapping stretches not merged). Boxes 7 and 8 are test-only: the seed, stratification and scoring tests were written red-first with boxes 3–5, so the round-trip and end-to-end tests passed when added. The end-to-end test first failed on a miscount in the test itself (9 marked occurrences instead of 8; fields are not in the audit file), which was then corrected.
- M4 AI: the staged-diff e-mail check flagged `@pytest.fixture` (the diff's leading `+` was read as part of an address). The pattern was tightened; no address other than `@example.org` was staged.
- M5 AI: `anonymizer/anonymizer.py` imports `Anonymized` from the package, which does not import the facade, so there is no import cycle; `Pass1Anonymizer` is imported from `anonymizer.anonymizer`.
- M6 AI: graph rebuilt with `graphify update .` (code only). The report names nothing from private material.

</details>

## Feature debt added
- Pass 2 is called once per string (#A1).
- The audit covers the free text only, not `fields` (#A6).
- The audit has no command line (#A9).

## Known limitations added
- The counters can count one name twice when Pass 2 marks over a Pass 1 token (#A2).
- The audit scores the free text only (#A6).
- Audit marks are matched as written (#A8).
- Records Pass 2 holds back are left out of the audit sample (#A9).
- The audit sample goes only into a folder named `audit`, never over an existing sample (#A7).

## Open questions
- **Next task:** anonymizer step 11, the toy experiment: the generator writes its inserted names as `marked`, then `Anonymizer.audit()` and `audit.score()`.

<details><summary>Links and evidence</summary>

- PR → [anonymizer#11](https://github.com/operations-orchestra/anonymizer/pull/11)
- Box 1, A1, A2 → anonymizer `c9cc8f0`
- Box 2, A3 → anonymizer `6b325e3`
- Box 3, A4, A5 → anonymizer `44b69a3`
- Box 4, A7 → anonymizer `9ae1034`
- Box 5, A6, A8 → anonymizer `514befc`
- Box 6, A9 → anonymizer `3e346e2`
- Box 7 → anonymizer `196de6a`
- Box 8 → anonymizer `67deb3e`
- graph → [2026-12-02-graph-report.md](2026-12-02-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-02-anonymizer-step10-facade-audit |
| member | salvatore |
| product | anonymizer (step 10) |
| product_type | code |
| span | 2026-12-02 |
| approval | individual |
</details>
