# Salvatore: anonymizer step 14, phone numbers

Salvatore ran step 14 of the anonymizer plan in Claude Code in the developer's own terminal. The step makes Pass 1 replace phone numbers, next to the e-mail regex, so Pass 2 can stay spaCy only (Q44–Q46). The result:

- **`[phone]`**: `phone` joins `Span.kind`; Pass 1 and Pass 2 write it like `[email]`, and the facade counts it in `removed` (Q44, Q46).
- **`anonymizer/phones.py`**: one regex, reason `pattern`, for international numbers with `+` (any country, 9–15 digits), national numbers with separators for the configured countries, and short extensions (4–6 digits) or bare 10-digit national numbers only right after a cue word (Q45). The matcher runs it next to `_EMAIL`; like an address, a phone number hides any name inside it.
- **Countries are a setting**: `phone_pattern(countries)` and `Pass1Anonymizer(phone_countries=…)`, default `("CH",)`; France is `("CH", "FR")`; an unknown country stops start-up (Q45).
- **Tests**: `tests/test_phones.py`, 71 tests, all with made-up numbers.
- **Gate green** in the `operations-orchestra:latest` image, run by the session: 120 passed, then 661 passed and 1 skipped (the `model` test).
- **PR**: anonymizer, `feature/anonymizer-step14`.

## Goal

[Anonymizer plan](../anonymizer/dev-plan.md), step 14: Phone numbers (Pass 1, next to the e-mail regex), decisions Q44–Q46 (round 5).

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Settled the round-5 decisions Q32–Q46 on Pass 2 with spaCy and phone numbers in a design session and added steps 14–18 to the plan.<br>led_to: #H2 |
| ☐ H2<br>🎯 Direction | Started the step ("start step 14 in plan anonymizer").<br>led_to: #A1, #A2, #A3, #A4, #A5 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **A module of its own, `anonymizer/phones.py`**, called from `matcher.match` right after the e-mail regex. Q46 places the regex in Pass 1, next to the e-mail one; a module keeps the country table and its docstring out of the matcher. `match()` takes an optional compiled `phones` pattern, `None` meaning the default countries.<br>depends_on: #H2 |
| ☐ A2 | **What the setting covers.** Numbers with `+` are caught whatever the country ("always", Q45). The country setting picks the national formats and the `00` prefix (`0041 …`, `0033 …`). With no country set, only `+` numbers and cue-word extensions are caught.<br>depends_on: #H2 |
| ☐ A3 | **Where false positives are kept out.** An international number needs 9–15 digits, country code included, so "+12 345 678" or a `+01:00` offset is not one. A national number needs separators, so a bare digit run never is. An extension is 4–6 digits after a cue word and is dropped when another digit group follows ("tel 386451-386460", "tel 0041 …" goes to the international form instead). The national formats: Swiss `0xx xxx xx xx`, `0xx xxx xxxx` and `(0xx) …`; French `0x xx xx xx xx` with one separator throughout.<br>depends_on: #A2 |
| ☐ A4 | **The cue `x` must touch the number** (`x71234`, `x.71234`), so "2 x 1234 bunches" is left alone. Cue words are whole words in any case, with an optional `.` or `:`: "Extension" and "telephone" are not cues. After a cue, a bare 10-digit national number (`0225551234`) is also caught.<br>depends_on: #H2 |
| ☐ A5 | **Overlaps**: a phone number hides any name inside it (an all-digit login), as an address does; one that overlaps an address is left to the address. Pass 2 spans merged over a phone keep the kind `phone` (an address still wins).<br>depends_on: #A1 |

<details><summary>Minor details (4)</summary>

- M1 AI: no `feature/anonymizer-step14` branch existed on GitHub; the branch starts from `main` (step 13 is merged).
- M2 AI: the box-4 tests passed at once (the behaviour came with boxes 2 and 3). To show they bite, the regex was weakened three ways (`x` with a space, no check on a following digit group, no digit minimum for `+` numbers): four tests went red; the code was restored.
- M3 AI: the box-3 test "tel 0041 22 555 12 34" first went red because the cue rule took "0041" as an extension; the fix is the "followed by another digit group" check (A3).
- M4 AI: the graph report names nothing from private material.

</details>

## Feature debt added
None.

## Known limitations added
- Phone numbers are caught in three forms only (Q45).
- An international number may swallow a short number after it; an extension or national number followed by another digit group is not replaced (Q45).

## Open questions
None.

<details><summary>Links and evidence</summary>

- PR → [anonymizer#15](https://github.com/operations-orchestra/anonymizer/pull/15)
- Commits → anonymizer `f05cc28` (box 1), `c56a3de` (box 2), `c37d93d` (box 3), `d2ff601` (box 4)
- [Known limitations](../known-limitations.md)
- graph → [2026-12-02-graph-report.md](2026-12-02-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-02-anonymizer-step14-phones |
| member | salvatore |
| product | anonymizer (step 14) |
| product_type | code |
| span | 2026-12-02 |
| approval | individual |
</details>
