# Salvatore: anonymizer step 4, normalisation

Salvatore ran step 4 of the anonymizer Pass 1 plan in Claude Code in the developer's own terminal. The result:

- **anonymizer**: new `anonymizer/normalise.py`. `normalise(text) -> Normalised(text, starts, ends, original_length)` folds text (NFKC, case-fold, accents stripped, hyphens and white space to one space) and keeps, for every folded character, the original span it came from. `Normalised.to_original(start, end)` maps a match in the folded text back to the original. `variant_forms(name)` adds the ü→ue, ö→oe, ä→ae, ß→ss forms; `particle_forms(family)` adds the family name without its leading particles (`PARTICLES`). `family_parts(family)` gives the single family names inside a compound one (Espinoza García → espinoza, garcia).
- **Tests**: `tests/test_normalise.py`, 82 tests. 7 commits: one per box, plus `family_parts`.
- **Gate green** in the image, run by the session: 108 + 243 passed.
- **PR** (pushed and opened by the session): [anonymizer#5](https://github.com/operations-orchestra/anonymizer/pull/5). The dev-log changes went to `main`.

## Goal

[Anonymizer Pass 1 plan](../anonymizer/dev-plan.md), step 4: Normalisation.

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Started the session with "Start step 4 in plan anonymizer". Step 3's PR (#4) was still open, so the step branch was first stacked on `feature/anonymizer-step3`.<br>led_to: #A1–#A5 |
| ☐ H2<br>⚖️ Decision | Merged step 3 (#4) during the session. The step 4 branch was rebased onto `main`, so its PR targets `main` and depends on nothing.<br>led_to: #A6 |
| ☐ H3<br>⚖️ Decision | Asked how Latinx names such as "Amarillo Espinoza" are handled. Simple names fold fine, but a double family name (Espinoza García) only produced the whole name, while a log usually writes one of them. Decided to add `family_parts` in this step, and to use it in step 6's "family name alone".<br>led_to: #A7 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **What counts as an accent:** only the combining diacritics (U+0300–036F, 1AB0–1AFF, 1DC0–1DFF, 20D0–20FF, FE20–FE2F). Other combining marks are kept, because stripping them breaks Indic words (हिंदी). Letters with no Unicode decomposition fold by a small table: ø→o, ł→l, đ→d, ħ→h, ı→i, æ→ae, œ→oe. Arabic and Hebrew vowel marks are therefore kept: logged as a known limitation.<br>depends_on: #H1 |
| ☐ A2 | **The offset map:** two tuples, `starts` and `ends`, one entry per folded character. Text is folded in clusters (a base character with the combining characters after it, including ones like the half-width voiced mark ﾞ whose decomposition is a mark), so NFKC composes them as it would in the whole string, and ﾀﾅｶﾞﾜ folds like タナガワ. A folded span that starts or ends inside an expanded character (the "i" of ﬁ) widens to the whole original character. Conjoining Hangul jamo are not composed across clusters: logged as a known limitation.<br>depends_on: #H1 |
| ☐ A3 | **Transliterated variants are all-or-nothing:** `variant_forms` returns the folded name and the folded name with every ü, ö, ä, ß transliterated, not mixed forms (Müeller). Its output is already folded, ready to compare with `normalise(text).text`.<br>depends_on: #H1 |
| ☐ A4 | **Separators:** hyphen-minus, ‐, ‑, ‒, –, the small and full-width hyphen-minus, and any white space (newline and no-break space included) fold to a space, and a run of them to one space whose span is the whole run. The em dash is not a separator. A soft hyphen is dropped. Folding the separators inside `normalise` (not as a variant) keeps one folded text per record for the matcher.<br>depends_on: #H1 |
| ☐ A5 | **Particles:** `PARTICLES` holds single words (al, el, bin, bint, ibn, ben, van, von, der, den, de, del, della, di, da, das, dos, du, des, la, las, los, le, ter, ten, zu, zum, zur); a multi-word particle is a run of them. `particle_forms` keeps every form whole and adds it without its leading run, unless nothing would be left (De stays de). It is meant for family names only, so a given name such as Al keeps its first word. Particles in the middle of a name are not dropped. A form such as la rosa → rosa can create a common word; step 6's `common_word` flag is where that is handled.<br>depends_on: #H1 |
| ☐ A6 | **Rebased instead of stacked:** after #4 was merged (a merge commit, so the step 3 commits are in `main` as they are), the branch was rebased onto `origin/main`. The 6 commits kept their content; their hashes changed.<br>depends_on: #H2 |
| ☐ A7 | **`family_parts`:** splits every `variant_forms` form on spaces (hyphens already fold to spaces) and drops particles and the joiners `y`, `e`, `i` wherever they stand, so Silva dos Santos → silva, santos and Ortega y Gasset → ortega, gasset. The joiners are a separate set from `PARTICLES`, since they never start a family name. A simple name gives itself; a name with nothing left (De) is kept whole. Step 6's "family name alone" now also lists each part (plan edited). Each part matched alone can hit another person's name or a common word: logged as a known limitation.<br>depends_on: #H3 |

<details><summary>Minor details (5)</summary>

- M1 AI: the anonymizer checkout was on `feature/anonymizer-step3` at `45e7828`. No step 4 branch existed on GitHub. Git identity from the developer's own commits.
- M2 AI: tests ran in `operations-orchestra:latest` with the skill's `docker run` command, plus `PYTHONDONTWRITEBYTECODE=1`.
- M3 AI: every box started red for the right reason: the missing module (box 1), missing `to_original`/`starts` (box 2), missing `variant_forms` (box 3), hyphens and runs not folded (box 4), missing `particle_forms` (box 5), and half-width katakana folded character by character (box 6). That last failure changed the implementation from per-character to per-cluster folding.
- M4 AI: the staged-diff check's e-mail pattern first flagged `@pytest.mark.parametrize`. It was tightened. No real hits. Every name in the tests is made up or one of the synthetic people from `people.example.yaml`.
- M5 AI: graph rebuilt with `graphify update .` (code only). The report names nothing from private material.

</details>

## Feature debt added
None.

## Known limitations added
- Each part of a compound family name is matched on its own, so a part that is also a common word or someone else's name can be replaced or held as a hint (#A7).
- Accent stripping covers the combining diacritics only: Arabic and Hebrew vowel marks are kept, so a name written with and without them does not match exactly (#A1).
- Conjoining Hangul jamo are not composed across characters (#A2).
- Hyphens, dashes and white space all fold to one space (#A4).

## Open questions
- **Next task:** anonymizer step 5, Word lists.

<details><summary>Links and evidence</summary>

- PR → [anonymizer#5](https://github.com/operations-orchestra/anonymizer/pull/5)
- Box 1, A1 → anonymizer `6684ed5`
- Box 2, A2 → anonymizer `fa44dd4`
- Box 3, A3 → anonymizer `4864f1c`
- Box 4, A4 → anonymizer `16a79c1`
- Box 5, A5 → anonymizer `4aa207c`
- Box 6, A2 → anonymizer `fc1698b`
- Box 7 (`family_parts`, added), A7 → anonymizer `588d736`
- graph → [2026-12-02-graph-report.md](2026-12-02-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-02-anonymizer-step4-normalise |
| member | salvatore |
| product | anonymizer (step 4) |
| product_type | code |
| span | 2026-12-02 |
| approval | individual |
</details>
