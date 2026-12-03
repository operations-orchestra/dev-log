# Salvatore: anonymizer step 24, Pass 1 fixes for name-words

Salvatore asked to start step 24. The result, all in Pass 1 (`matcher.py`, `wordlists.py`, `data/`):

- **`name_words.txt`** (Q60 a): 56 given and family names that are English words but missing from `common_en.txt` (Victor, Dean, June, Hunter, Max, Taylor, …), loaded with the common words by `wordlists.common_words()`. A hit on one now follows the position rule, like Mark and Will.
- **A lower-case common-word name mid-sentence is a hint** (`ambiguous-word`), no longer ignored, so the referee decides `asked victor` against `the victor of the bet`.
- **A capitalised common-word name directly followed by a number is a word** (Q60 b): `Mark 1 prototype`, `Mark II`, `Mark-2` are neither replaced nor a hint.
- **A word hint joins the replaced name of the same person next to it** (white space only between): `Mark Elils confirmed.` becomes `[Shift leader] confirmed.` in Pass 1. Pays back the feature-debt entry from step 11.
- **Tests:** the slides' rows through Pass 1 with the tracked lists and Pass 2 with a stub referee; red on `main`, green on the branch. Seven older tests that pinned the old behaviour now expect the new one.
- **Gate green** in the `operations-orchestra:latest` image: example-device 123 passed; anonymizer 936 passed, 1 skipped.
- **PR** → [operations-orchestra/anonymizer#26](https://github.com/operations-orchestra/anonymizer/pull/26)

## Goal

[Anonymizer plan](../anonymizer/dev-plan.md), step 24: Pass 1 fixes (`matcher.py`, `wordlists.py`, `data/`) (Q60).

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Asked to start step 24, as planned in round 7 (Q60 a–c, with Q60 b confirmed on 2026-12-03).<br>led_to: #A1, #A2, #A3, #A4, #A5 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **What went into `name_words.txt`:** given names that are words (Victor, Dean, June, Ruby, Ivy, Max, Tom, Roger, …) and a few occupational family names (Taylor, Miller, Mason, Baker, Fisher, …), each checked to be missing from `common_en.txt`. Names in the plan's list that `common_en.txt` already holds (Grace, Hope, Rose, Frank, Bill, Grant, Gene, Pat) are left out, and a test keeps the two lists disjoint.<br>depends_on: #H1 |
| ☐ A2 | **"Followed by a number"** = spaces or one hyphen, then a digit or a Roman numeral of two letters or more (`II`, `IV`, `XII`). A lone `I` is read as the pronoun, so `Asked Mark I think` is still replaced. A line break or punctuation in between does not count. All caps (`MARK 3`) counts as capitalised; lower case (`mark 2`) does not, and stays a hint.<br>depends_on: #H1 |
| ☐ A3 | **The join covers both word-hint kinds** (`common-word` and `ambiguous-word`), before or after the replaced name, with any white space between (line breaks included, as `_merge` already allows). The joined span is `fuzzy` if either part was. Overlap hints (Q7 losers) are not joined.<br>depends_on: #H1 |
| ☐ A4 | **Seven older tests now expect the new behaviour** rather than the old: lower-case `mark`, `turner`, `victor` and `will` are hints; `Mark 1 prototype` is no longer replaced; `Mark Elils confirmed.` is one Pass 1 token, so the Pass 2 model reads `[Shift leader] confirmed.`.<br>depends_on: #H1 |
| ☐ A5 | **The slides are not touched**: step 27 re-measures every setup and updates them from that report.<br>depends_on: #H1 |

<details><summary>Minor details (4)</summary>

- M1 AI: no `feature/anonymizer-step24` branch was on GitHub; an empty local one at `main` was reused. Step 23 (PR #25) is merged, so the step is based on `main`.
- M2 AI: box 5 (tests for the slides' rows) has no code of its own. Its tests went green at once on the branch; run against `main` in the same image, all six fail.
- M3 AI: box 6 (known limitations) is in the dev-log commit, not the anonymizer branch.
- M4 AI: the graph report names nothing from private material.

</details>

## Feature debt added
None.

Paid back: "A sentence-initial given name is not joined to its replaced family name".

## Known limitations added
- A capitalised common-word name directly followed by a number is left as a word (Q60 b).
- The second `Victor` at a sentence start is ambiguous by design (Q60 c).
- Every lower-case common word that is the name of someone on shift goes to the referee (rewrites "A common-word name in lower case mid-sentence is ignored by Pass 1").

Rewritten: the SCOWL-size entry (names now in `name_words.txt`) and the position-rule entry. Removed: "A common-word given name at the start of a sentence can leak next to its replaced family name" (fixed by the join).

## Open questions
None. *Settled at review:* the referee load (every lower-case "will" or "mark" of someone on shift is now a referee call) is measured in step 27, which now records hints and referee calls per text.

<details><summary>Links and evidence</summary>

- PR → [operations-orchestra/anonymizer#26](https://github.com/operations-orchestra/anonymizer/pull/26)
- [Plan](../anonymizer/dev-plan.md) · [known limitations](../known-limitations.md) · [feature debt](../feature-debt.md)
- Commits: anonymizer `25b7ac5` (box 1), `bf439cd` (box 2), `ddf95c2` (box 3), `8f49e40` (box 4), `423c93d` (box 5)
- graph → [2026-12-03-graph-report.md](2026-12-03-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-03-anonymizer-step24-pass1-fixes |
| member | salvatore |
| product | anonymizer (step 24) |
| product_type | code |
| span | 2026-12-03 |
| approval | individual |
</details>
