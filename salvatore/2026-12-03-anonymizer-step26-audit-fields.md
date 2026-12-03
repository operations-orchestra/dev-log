# Salvatore: anonymizer step 26, the audit covers `fields`

Salvatore asked to start step 26. The result:

- **One audit line per string.** `audit.export` now writes the record's text and then every string value in `fields`, each on its own line with a `path` (a JSON Pointer: `/text`, `/fields/shift/checks/0/by`), its raw and anonymized string and its own replaced stretches. `Traced` carries the field strings (`TracedString`), and `Pass1Anonymizer.trace` fills them through a path-aware `rewrite_paths`.
- **`audit.score` scores every line** and reports records (distinct `source`, `native_id`) and strings. A line without a `path` is the text, so older samples still score.
- **The toy generator names people in fields.** A fifth of the records (`FIELD_RATE`, its own random stream, so the text a seed writes is unchanged) get a flat or nested field naming someone, next to a value with no name. `marks.jsonl` has one line per string, keyed by path; `anonymizer.toy` fills and measures the sample by path.
- **Gate green** in the `operations-orchestra:latest` image: example-device 126 passed; anonymizer 959 passed, 1 skipped.
- **PRs** → [operations-orchestra/anonymizer#28](https://github.com/operations-orchestra/anonymizer/pull/28), [operations-orchestra/example-device#9](https://github.com/operations-orchestra/example-device/pull/9)

## Goal

[Anonymizer plan](../anonymizer/dev-plan.md), step 26: audit `fields` (`audit.py`, `example_device.raw_text`).

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Asked to start step 26, as planned in round 7 (Q61: the audit of `fields` is paid in this round).<br>led_to: #A1, #A2, #A3, #A4, #A5 |
| ☐ H2<br>🎯 Direction | Approved the push and the two PRs. |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **A string's path is a JSON Pointer from the record** (RFC 6901: `/text`, `/fields/<key>/<index>/…`, `~` and `/` in keys escaped as `~0` and `~1`). It is unambiguous for any key and standard; a dotted path would not be.<br>depends_on: #H1 |
| ☐ A2 | **Every string is exported, the text first, then the field strings in the order the anonymizer walks them**, name-free and empty values included. A reviewer sees the whole record, and a field with no name still counts its wrong replacements. Sampling stays per record (Q17).<br>depends_on: #H1 |
| ☐ A3 | **`AuditScore.records` counts distinct records; a new `strings` counts lines.** The printed score reads `audit of N records (M strings): …`. Recall and over-redaction pool every line, so a field and the text weigh the same per occurrence.<br>depends_on: #H1 |
| ☐ A4 | **A line without `path` is the text**, in the sample and in the marks file, so samples and toy sets written before step 26 still score. A sampled field string with no marks line stops the toy run, as a record without marks did.<br>depends_on: #H1 |
| ☐ A5 | **The generator's field shapes are fixed and the names are whole values**: `{"checked_by": name, "status": …}`, `{"shift": {"checks": [{"by": name, "status": …}]}}` or `{"status": …, "contacts": ["HCAL DOC", name]}`, on 20 % of the records, with the text's on/off-shift mix and name forms. Fields draw from their own random stream (`:fields`), like phones, so the text and its marks are the same with or without them.<br>depends_on: #H1 |

<details><summary>Minor details (4)</summary>

- M1 AI: no `feature/anonymizer-step26` branch was on GitHub; step 25 (PR #27) is merged, so the step is based on `main` in both repositories.
- M2 AI: box 3's tests (a name in a nested field is scored; a field with no name) were written red-first with boxes 1 and 2 and are in their commits; box 3 has no commit of its own. Box 4 is in the dev-log commit.
- M3 AI: the existing tests that pinned the old format (one line per record, one marks line per record, `raw_records` marks as lists, the end-to-end audit counts) were updated to the per-string format; the end-to-end audit now also scores the `shifter` field (9 marked, 7 covered, 8 replacements).
- M4 AI: the graph report names nothing from private material.

</details>

## Feature debt added
None.

Paid back: "The audit covers the free text only, not `fields`" (step 10). Partly paid: "The toy generator is narrow" (names in `fields`).

## Known limitations added
- **The audit is sampled by record, reviewed by string**: many lines for a record with many fields; every line pooled alike; a name marked on the wrong line stops scoring.
- Struck "The audit scores the free text only"; rewrote the toy-experiment entry: names in `fields` are whole values in three fixed shapes.

## Open questions
None.

<details><summary>Links and evidence</summary>

- PRs → [operations-orchestra/anonymizer#28](https://github.com/operations-orchestra/anonymizer/pull/28), [operations-orchestra/example-device#9](https://github.com/operations-orchestra/example-device/pull/9)
- [Plan](../anonymizer/dev-plan.md) · [known limitations](../known-limitations.md) · [feature debt](../feature-debt.md)
- Commits: anonymizer `5ad32e2` (box 1), `d820931` (box 2); example-device `4a5bd24` (box 2)
- graph → [2026-12-03-graph-report.md](2026-12-03-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-03-anonymizer-step26-audit-fields |
| member | salvatore |
| product | anonymizer (step 26) |
| product_type | code |
| span | 2026-12-03 |
| approval | individual |
</details>
