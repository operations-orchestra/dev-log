# Salvatore: anonymizer step 17, toy experiment with Pass 2

Salvatore ran step 17 of the anonymizer plan in Claude Code in the developer's own terminal. The step reruns the toy experiment with spaCy as Pass 2 and adds phone numbers to the toy records. The result:

- **The generator inserts phone numbers** (example-device). About 15 % of raw records give a random Swiss or French number, in seven spellings, or a 5-digit extension after a cue word. Each is written as an audit mark. Phones draw from their own random stream, so a seed inserts the same names as before.
- **`anonymizer.toy` takes the Pass 2 model** (`--model`, default `en_core_web_sm`, `stub` for Pass 1 alone). The report now runs Pass 1 alone next to both passes, and lists what the model caught that Pass 1 missed and the false positives only the model made. `Pass1Report` became `ToyReport`.
- **Results with `en_core_web_sm`** ([report](../anonymizer/2026-12-02-toy-experiment-pass2.md)): audit recall rises from 0.83 to 0.98 (tiny) and 0.97 (small), mostly on off-shift names (0 → 43 of 53 in small). Over-redaction rises from 0 to 0.04 and 0.09. 15 of the 26 false positives in small are run numbers ("Run 900015" → `[person]`). All 56 phone numbers are found by the Pass 1 regex. Pass 2 costs about 2.8 ms per record.
- **Results with `en_core_web_trf`**, run after the PRs merged (its packages installed in a scratch folder, network off): recall 1.000 (tiny) and 0.988 (small), over-redaction 0 and 0.012. Off-shift names 50 of 53; only 2 false positives ("Masked ch12"), no run number touched. It costs about 26 ms per record on CPU. The first attempt was refused by the session's permission check; the developer then asked for the run.
- **Gate green** in the `operations-orchestra:latest` image, run by the session: 123 passed, then 701 passed and 1 skipped.
- **PRs**: example-device and anonymizer, `feature/anonymizer-step17`.

## Goal

[Anonymizer plan](../anonymizer/dev-plan.md), step 17: the toy experiment with Pass 2, decisions Q32, Q40, Q42, Q44, Q45 (round 5).

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Started the step ("start step 17 in plan anonymizer").<br>led_to: #A1, #A2, #A3, #A4, #A5 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **The generator inserts no French national numbers** (`04 50 …`). The anonymizer's default countries are Switzerland only (Q45), so they would be counted as misses by design. French numbers appear in international form (`+33 4 50 …`) only.<br>depends_on: #H1 |
| ☐ A2 | **Phones draw from their own random stream** (`<seed>:phones`), so the names a seed inserts are the same as before phones existed. A test checks it. `write_raw` now returns `names` (names only) and `phones` separately; `names` used to count every mark.<br>depends_on: #H1 |
| ☐ A3 | **The report runs Pass 1 alone and both passes, and compares them**, rather than tagging each replaced stretch with the pass that made it. "Caught by the model" is Pass 1's misses minus both passes' misses; "model false positive" is the other way round. `Traced` stays as it was.<br>depends_on: #H1 |
| ☐ A4 | **`toy.run` and `toy.report` default to `en_core_web_sm`**, like the CLI. The step-11 and step-13 toy tests now pass `model="stub"` to keep their Pass 1 numbers.<br>depends_on: #H1 |
| ☐ A5 | **Run numbers and channel names tagged as people are logged, not fixed.** The plan's step 17 only measures. A filter (drop a PERSON span with a digit, or matching a detector-name pattern) is feature debt.<br>depends_on: #H1 |

<details><summary>Minor details (5)</summary>

- M1 AI: no `feature/anonymizer-step17` branch existed on GitHub. Both branches start from `main`, since step 16 (anonymizer#17) is merged.
- M2 AI: the stub numbers differ from step 11's, because step 13 added a sixth person to the directory, which changes the rota.
- M3 AI: the on/off-shift split and the timing came from two scratch scripts, run in the image with network off on the synthetic sets. They are not committed.
- M4 AI: the "Doe" misses were checked against the records: 3 at a sentence start, 2 mid-sentence for someone off shift.
- M5 AI: the graph report names nothing from private material.

</details>

## Feature debt added
- No recall or over-redaction targets yet (Q42).
- Pass 2 replaces run numbers and channel names it tags as people.
- Updated: "Pass 2 is a stub" (the toy runs it since step 17); "`SpacyModel` runs the whole spaCy pipeline" (2.8 ms per record with `sm`, 26 ms with `trf`).

## Known limitations added
- Pass 2 is English only (Q40).
- Pass 2 may remove run numbers and channel names.
- Logins, nicknames and lone common-word family names of people off shift are caught by neither pass.

## Open questions
None. The `en_core_web_trf` run, pending at first, was done after the PRs merged; boxes 2 and 3 are ticked.

<details><summary>Links and evidence</summary>

- PRs → [anonymizer#18](https://github.com/operations-orchestra/anonymizer/pull/18), [example-device#7](https://github.com/operations-orchestra/example-device/pull/7)
- Commits → example-device `e772330` (box 1); anonymizer `b039ad0` (box 2)
- [Toy experiment with Pass 2](../anonymizer/2026-12-02-toy-experiment-pass2.md)
- [Known limitations](../known-limitations.md) · [Feature debt](../feature-debt.md)
- graph → [2026-12-02-graph-report.md](2026-12-02-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-02-anonymizer-step17-toy-pass2 |
| member | salvatore |
| product | anonymizer (step 17) |
| product_type | code |
| span | 2026-12-02 |
| approval | individual |
</details>
