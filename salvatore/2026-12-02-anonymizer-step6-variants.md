# Salvatore: anonymizer step 6, variants

Salvatore ran step 6 of the anonymizer Pass 1 plan in Claude Code in the developer's own terminal. The result:

- **anonymizer**: new `anonymizer/variants.py`: a frozen `Variant(form, kind, person_id, fuzzy_ok, short, common_word)`, `person_variants(person, words=None)` (every form of one person's name, login and e-mail) and `variants(people, words=None)` (everyone on shift, in a stable order). `words=None` uses the tracked jargon and English lists from step 5.
- **Tests**: `tests/test_variants.py`, 42 tests. 10 commits: one per box and sub-box.
- **Gate green** in the image, run by the session: 108 + 295 passed.
- **PR** (pushed and opened by the session): [anonymizer#7](https://github.com/operations-orchestra/anonymizer/pull/7). The dev-log changes went to `main`.

## Goal

[Anonymizer Pass 1 plan](../anonymizer/dev-plan.md), step 6: Variants.

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Started the session with "Start step 6 in plan anonymizer". Step 5 (#6) was still open, so the session first cut the step branch from `feature/anonymizer-step5`; Salvatore then merged #6 and asked to base on `main`, and the branch was cut again from `main` (`6c8862d`) before any work.<br>led_to: #A1–#A9 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **Short forms keep the directory's spelling.** `Variant.form` is the folded form, except for a short form (3 characters or fewer), which is the directory's spelling (Yu, Mo, JD, lyu), so the matcher can compare it whole-word and case-sensitively in the original text as the design asks. The plan's fields are unchanged; no extra field was added.<br>depends_on: #H1 |
| ☐ A2 | **Each given name alone is a variant** (Li and Hua for Li Hua; Jean and Pierre for Jean-Pierre), besides the whole given name spaced and joined (li hua, lihua). The design's example short names (Yu, Li, Mo) imply single given names are matched.<br>depends_on: #H1 |
| ☐ A3 | **What counts as initials:** a nickname of 1 to 4 capital letters, with or without dots and spaces (JD, J.D., J. D., JPM), gets kind `initials`; any other nickname is kind `name`. No bare initials are ever generated.<br>depends_on: #H1 |
| ☐ A4 | **Short needs a cased script.** A form of 3 characters or fewer with no lower-case letter in its folded form (the alias 余丽华) is not short: there is no capitalisation to keep, and whole-word matching would miss it in CJK text written without spaces.<br>depends_on: #A1 |
| ☐ A5 | **Which forms are `fuzzy_ok`:** single-word forms built from the directory's given or family name, 5 or more characters: each given name, the joined given name (lihua), the family name with and without particles, each `family_part`, and their ü→ue transliterations. Nicknames, spellings, aliases, logins, e-mails and every multi-word form are exact only; the matcher fuzzes per token (Q4).<br>depends_on: #H1 |
| ☐ A6 | **Initial forms:** the first given name's initial, and when there are several given names the initials of all of them, each written as L / L. or LH / L.H. / L. H. / L H, before every family form (so also P. van der Berg). Given name plus initial uses the first letter of each family form, with and without a dot (Pieter B., and Pieter V. from van der Berg).<br>depends_on: #H1 |
| ☐ A7 | **Spellings and aliases match alone**, not combined with the family name (the plan lists them as exact forms). Logins and e-mails are folded (case-insensitive) and exact.<br>depends_on: #H1 |
| ☐ A8 | **`common_word`** compares the folded form with the word set, also for short forms (Mo is checked as "mo"). `words=None` means `wordlists.common_words()`; tests pass their own sets.<br>depends_on: #H1 |
| ☐ A9 | **`person_id` is the directory's `int` id.** `Span.person_ids` (step 1) is typed `tuple[str, ...]`; left as is and logged as feature debt for step 7.<br>depends_on: #H1 |

<details><summary>Minor details (5)</summary>

- M1 AI: the anonymizer checkout was on `feature/anonymizer-step5`; no step 6 branch existed on GitHub. Git identity from the developer's git config.
- M2 AI: tests ran in `operations-orchestra:latest` with the skill's `docker run` command.
- M3 AI: boxes 1a–5 each started red for the right reason (module missing, then each missing form or flag). Box 6 (the full variant sets) pins code already written, so it went green on its first run.
- M4 AI: the staged-diff check flagged Python decorators and an `Example.org` address in its first versions; the check was tightened (domain must have a dot, the reserved domains matched case-insensitively). No real data was staged.
- M5 AI: graph rebuilt with `graphify update .` (code only). The report names nothing from private material.

</details>

## Feature debt added
- `Span.person_ids` is `tuple[str, ...]`, but person ids are `int` (#A9).

## Known limitations added
- Short names match only with the directory's capitalisation (#A1, #A4).
- Only some initial forms are generated: H. Yu (a later given name's initial) is not (#A6).
- Overlay spellings match only on their own (#A7).

## Open questions
- **Next task:** anonymizer step 7, Matcher.

<details><summary>Links and evidence</summary>

- PR → [anonymizer#7](https://github.com/operations-orchestra/anonymizer/pull/7)
- Box 1a → anonymizer `f9b72b1`
- Box 1b, A6 → anonymizer `8379a1d`
- Box 1c, A2 → anonymizer `f5a7248`
- Box 1d, A7 → anonymizer `f436b48`
- Box 1e → anonymizer `2308e09`
- Box 2, A3 → anonymizer `1d71179`
- Box 3, A1, A4 → anonymizer `0bbf3e0`
- Box 4, A5 → anonymizer `709ab45`
- Box 5, A8 → anonymizer `79580f1`
- Box 6 → anonymizer `d62f375`
- graph → [2026-12-02-graph-report.md](2026-12-02-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-02-anonymizer-step6-variants |
| member | salvatore |
| product | anonymizer (step 6) |
| product_type | code |
| span | 2026-12-02 |
| approval | individual |
</details>
