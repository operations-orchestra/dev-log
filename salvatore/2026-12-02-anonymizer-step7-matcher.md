# Salvatore: anonymizer step 7, matcher

Salvatore ran step 7 of the anonymizer Pass 1 plan in Claude Code in the developer's own terminal. The result:

- **anonymizer**: new `anonymizer/matcher.py`: `match(text, variants, words=None) -> Matches(replaced, hints)`, where both tuples of `Span` index the **original** text (step 8 maps the hints into the rewritten text, Q22); `possessive(text, span)`, the `'s` / `’s` / bare `'` suffix after a span; and `role_token(person_ids, roles)`, the shared roles or `[person]`. `types.py`: a new span reason `pattern`, and `Span.person_ids` now holds `int` ids (pays back step 6's debt).
- **Tests**: `tests/test_matcher.py`, 82 tests, plus 3 in `tests/test_types.py`. 13 commits: one per box, and three follow-ups found while reviewing.
- **Gate green** in the image, run by the session: 108 + 380 passed.
- **PR** (pushed and opened by the session): [anonymizer#8](https://github.com/operations-orchestra/anonymizer/pull/8). The dev-log changes went to `main`.

## Goal

[Anonymizer Pass 1 plan](../anonymizer/dev-plan.md), step 7: Matcher.

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Started the session with "Start step 7 in plan anonymizer". Step 6 (#7) was merged, so the step branch was cut from `main` (`603d626`).<br>led_to: #A1–#A11 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **A trie walked from each word start**, not a single regex: a regex alternation finds one match per position, while Q7 needs every candidate, overlapping ones included, to pick the longest and turn the losers into hints. The trie holds every folded non-short variant; offsets go back to the original text through the step 4 offset map. This plays the role of the plan's "Aho–Corasick automaton" without failure links.<br>depends_on: #H1 |
| ☐ A2 | **No word boundary in Chinese and Japanese script** (CJK ideographs, hiragana, katakana), so 今天余丽华值班 matches the alias. Logged as a known limitation (over-redaction inside longer words).<br>depends_on: #A1 |
| ☐ A3 | **The fuzzy limit follows the directory name's length** (≤ 1 for 5–7 characters, ≤ 2 for 8 or more), not the token's. Text tokens are runs of letters and digits in the folded text. A span that is an exact match for anyone is never also reported as fuzzy, even after Q15 demotes or drops it.<br>depends_on: #H1 |
| ☐ A4 | **A fuzzy hit is `ambiguous-word` when the text token or the name it is close to is a common word** ("Bakers" near Baker, "Peter" near Pieter).<br>depends_on: #A3 |
| ☐ A5 | **The Q15 position rule, made concrete.** All caps (2+ letters) → hint. Sentence or line start → hint: the start of the text, or after `.`, `!`, `?`, `:` or a line break, skipping spaces, opening quotes and brackets, and bullet marks (`-`, `*`, `•`, `#`, `>`). Capitalised otherwise → replaced. **Lower case mid-sentence → nothing** (neither replaced nor a hint), so ordinary uses of "mark" or "will" do not flood Pass 2. The rule also applies to short names (Al) and jargon initials (HB, always a hint as it is all caps).<br>depends_on: #H1 |
| ☐ A6 | **E-mail spans:** every address the regex finds is replaced; it keeps its owner when it is exactly one of the e-mail variants on shift (reason `exact`), otherwise it has none (new reason **`pattern`**, added to `types.REASONS`). Anything inside an address (login, name) is never matched apart from it.<br>depends_on: #H1 |
| ☐ A7 | **Possessives stay outside the span**, and `possessive(text, span)` returns the suffix (`'s`, `’s`, or a bare `'` after a final s, not when the name is quoted as 'Ellis'), so step 8 can write `[role]'s` in every case, as the design's token table asks.<br>depends_on: #H1 |
| ☐ A8 | **Overlap losers:** a loser wholly inside a winner is dropped (it adds nothing); one that only partly overlaps becomes an `overlap` hint, kept with its original offsets. Such a hint straddles a replaced span, so **step 8 must widen it** over the token when mapping it into the rewritten text. See *Open questions*.<br>depends_on: #H1 |
| ☐ A9 | **Shared names:** a replaced span with several people becomes `shared-name` with all their ids (sorted). `role_token` gives the roles they all hold, in the first id's order, joined with `/`, or `[person]` when they share none or one is not on shift. It lives in the matcher (its box is here); step 8 calls it.<br>depends_on: #H1 |
| ☐ A10 | **Adjacent hits of one person merge** (not a plan box): names separated only by white space that share a person become one span of the ids they share ("Muhammad Haddad", "Mohamed Haddad" → `fuzzy`). Logins and e-mails never merge. The step 6 known limitation said step 7 would do this.<br>depends_on: #A9 |
| ☐ A11 | **`Span.person_ids` is `tuple[int, ...]`**, enforced at construction (a `str`, `float` or `bool` id raises `TypeError`). Pays back step 6's feature debt; `test_types.py` moved from `"p001"` ids to ints.<br>depends_on: #H1 |

<details><summary>Minor details (5)</summary>

- M1 AI: the anonymizer checkout was on `feature/anonymizer-step6`; `main` was fast-forwarded to `603d626` and the step branch cut from it. No step 7 branch existed on GitHub. Git identity from the developer's git config.
- M2 AI: tests ran in `operations-orchestra:latest` with the skill's `docker run` command.
- M3 AI: boxes 1–9 each started red for the right reason (module missing, then each missing behaviour). Box 6 was red only for unknown addresses: known addresses already matched as exact e-mail variants. Box 10 (the design's test list and Mark) pins code already written, so it went green on first run apart from one wrong id order in the test itself.
- M4 AI: the staged-diff check flagged the diff's own `+` prefix before `@pytest.fixture`, and synthetic addresses on subdomains of the reserved domains; the check was fixed for both. No real data was staged.
- M5 AI: graph rebuilt with `graphify update .` (code only). The report names nothing from private material.

</details>

## Feature debt added
- The matcher rebuilds its trie and regexes on every call; build once per set of people on shift (step 10).
- Fuzzy matching compares every token with every fuzzy variant; revisit if step 11 shows it slow.
- Paid back: `Span.person_ids` type (#A11).

## Known limitations added
- A common-word name in lower case mid-sentence is ignored by Pass 1 (#A5).
- The position rule treats a colon as a sentence end (#A5).
- Initials that are jargon are always hints (#A5).
- Chinese and Japanese names match inside longer words (#A2).
- Every e-mail address is replaced, whoever it belongs to (#A6).
- Updated: overlay spellings now merge with the family name (#A10).

## Open questions
- **Overlap hints straddle replaced spans** (#A8). Step 8 has to map them into the rewritten text by widening them over the token (`Kovacs Lind` → `[role] Lind`), or trim them to the part outside. Proposed: widen.
- **Next task:** anonymizer step 8, Replacement and fields.

<details><summary>Links and evidence</summary>

- PR → [anonymizer#8](https://github.com/operations-orchestra/anonymizer/pull/8)
- Box 1, A1, A2 → anonymizer `60a0437`
- Box 2 → anonymizer `93fbbbc`
- Box 3, A3 → anonymizer `099e923`
- Box 4, A4 → anonymizer `69ba5c7`
- Box 5, A5 → anonymizer `b9383b9`
- Box 6, A6 → anonymizer `10dd461`
- Box 7, A7 → anonymizer `5b89bba`
- Box 8, A8 → anonymizer `9e84475`
- Box 9, A9 → anonymizer `810d3b7`
- Box 10 → anonymizer `2eb3d57`
- A3 (exact spans never fuzzy after Q15) → anonymizer `78a879a`
- A10 → anonymizer `1c17bb5`
- A11 → anonymizer `ef9fde8`
- graph → [2026-12-02-graph-report.md](2026-12-02-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-02-anonymizer-step7-matcher |
| member | salvatore |
| product | anonymizer (step 7) |
| product_type | code |
| span | 2026-12-02 |
| approval | individual |
</details>
