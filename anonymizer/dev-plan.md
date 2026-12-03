# Anonymizer Pass 1: development plan

*Started 2026-12-01. Built from [the anonymizer design](../design-docs/2026-11-20-anonymizer-design.md) and the decisions in rounds 1 and 2 below. Tick each box when it is done.*

Related: [known limitations](../known-limitations.md) · [feature debt](../feature-debt.md)

Gate: `cd example-device && pixi run test && pixi run test-anon` (run in the `operations-orchestra:latest` image: see the `orchestra-dev-session` skill)

## Decisions (round 1, 2026-12-01)

| # | Topic | Decision |
|---|---|---|
| Q1 | Time of the on-shift lookup | Text is matched against everyone on shift at `t_event` **or** `t_recorded`. `author_role` uses `t_recorded` only. |
| Q2 | Exact single-name hits that are ordinary words ("Mark the run bad") | Case-sensitive matching alone is **not enough**. Rule: Q15. |
| Q3 | Word lists | A tracked `jargon.txt` plus a frozen common-English list committed to the repo. No new dependency. |
| Q4 | Where fuzzy matching applies | Per token, on given and family tokens of 5 or more characters, after normalisation. Logins, emails, aliases and short names are matched exactly only. |
| Q5 | Emails | A regex replaces every address with `[email]`. Logins of people on shift become their role. |
| Q6 | Overlaps and IOVs | Shift intervals are closed. A person's roles are the **union over every IOV (shift file) that applies**, including the t_event and t_recorded windows from Q1. Roles are listed in order of first appearance, deduplicated, joined with `/`. |
| Q7 | Competing spans | The longest match wins, then the leftmost. Leftover candidates go to Pass 2 as hints. |
| Q8 | Pass 1 → Pass 2 handoff | Frozen `Span(start, end, text, kind, reason, person_ids)`. Pass 1 returns `(text, replaced_spans, hint_spans)`. |
| Q9 | Scope of this milestone | Loaders, variants and matcher, the `anonymize()` facade, the `model.py` stub, **and `audit()`**. `audit()` draws a sample of records for humans to check (Q17–Q20). |
| Q10 | Old skeleton | Delete `RoleDirectory`. Keep `Anonymized`: `replaced` counts role tokens, `removed` counts `[person]` and `[email]`, and `found_by_model` stays 0 until Pass 2 exists. |
| Q11 | Where `RawRecord` and the tests live | Keep importing `adapters.base` through the example-device `PYTHONPATH`. Tests go in `anonymizer/tests/` and run from a pixi task. Logged as [feature debt](../feature-debt.md). |
| Q12 | Validation and `fields` | An overlay id missing from the directory stops start-up. Strings nested in `fields` lists and dicts are scanned recursively (values only, not keys). |
| Q13 | Directory backend and refresh | Not now. YAML directory only, for toy experiments. The CMS backend and the daily refresh are [feature debt](../feature-debt.md). |
| Q14 | Branch and workflow | Commit `.gitignore` on `prototype/synthetic-record`, merge it into `main`, then branch `feature/pass1`. Work test-first, one step per commit. *Revised 2026-12-01: one branch and one PR per step, `feature/anonymizer-step<N>`, following the `orchestra-dev-session` skill.* |

## Decisions (round 2, 2026-12-01)

| # | Topic | Decision |
|---|---|---|
| Q15 | Common-word single names | **Tentatively the position rule.** An exact single-token hit that is a common or jargon word is replaced when it is capitalised mid-sentence. It becomes a hint for Pass 2 when it starts a sentence or line, or is in all caps. May be adjusted later: see [known limitations](../known-limitations.md). |
| Q16 | Pass 2 fails | Pass 1 output alone never reaches the Record. If Pass 2 fails or times out, the record is **held back**. |
| Q17 | Audit sampling | A seeded random sample of N records (default 200), stratified by `source`, plus every record with unresolved hints up to a cap. The same seed always gives the same sample. |
| Q18 | Audit review | A local JSONL entry per sampled record, holding the raw and anonymized text. Reviewers list the names they find in the raw text, and any wrongly replaced substrings. `audit()` reports **recall** (go/no-go) and **over-redaction** (reported only). |
| Q19 | Where the audit sample lives | In a git-ignored `audit/` folder on the machine that holds the raw records. It is never committed or sent anywhere, and only aggregate numbers go into reports. This is a stopgap: production needs a new strategy, see [known limitations](../known-limitations.md). |
| Q20 | Audit in toy experiments | The synthetic generator writes the names it inserted as marks, in the same JSONL format, so `audit()` runs unchanged. Human review starts with real records. |
| Q21 | Author token with several roles | The roles are joined with `/`, the same rule as in the text (Q6). |

## Decisions (round 3, 2026-12-02)

| # | Topic | Decision |
|---|---|---|
| Q22 | What text Pass 2 reads | **Pass 1's rewritten text** (`Pass1Result.text`), never the original, so names Pass 1 replaced never reach the model. Pass 1 replaces first, then Pass 2 runs. `Pass1Result.replaced` indexes the original text; `Pass1Result.hints` and Pass 2's spans index the rewritten text. Pass 2's spans are applied to the rewritten text. |

## Decisions (round 4, 2026-12-02): on-call experts

On-call experts are people the shifters call in. They hold an on-call role for a long window (typically a week), not a shift.

| # | Topic | Decision |
|---|---|---|
| Q23 | Layout | On-call files use the **shift-file format** (`start`, `end`, `timezone`, `crew`) with long windows, in their own folder **`$ORCHESTRA_ONCALL`**. A per-role rota format was considered and not chosen: it needs a new parser and its only gain (checking gaps within one rota) is not needed now. |
| Q24 | Matching | On-call people are matched **exactly like people on shift**: role replacement, roles unioned with any shift roles (Q6), and `author_role`. Lookup instants as in Q1: the text is matched against `t_event` **or** `t_recorded`, and `author_role` uses `t_recorded` only. |
| Q25 | Role names | On-call roles show their status **by convention only**, e.g. `HCAL on-call` → `[HCAL on-call]`. The loader does not enforce it. |
| Q26 | Over-redaction | An on-call expert is matched for the whole window, not only when called. Over-redaction of common-word names over that window is **accepted**, logged in [known limitations](../known-limitations.md) and measured by the audit. Narrowing the window would need call detection (a Pass 2 matter). |
| Q27 | Required | `$ORCHESTRA_ONCALL` is **required**: unset, not a folder, or holding no `*.yaml` file stops start-up, as for the shift list. A collaboration without on-call rotas keeps a deliberate placeholder. |
| Q28 | API | `ShiftList.load(people, path=None, oncall=None)` reads both folders (each defaulting to its environment variable) and returns **one merged `ShiftList`**. A `Shift` carries no shift/on-call tag. `on_shift()`, `on_shift_any()` and `Pass1Anonymizer` are unchanged. |
| Q29 | Overlapping folders | If the folders are the same, or one is inside the other, the loader emits **`warnings.warn`** naming both and goes on (some collaborations keep on-call in the shift files). Each file is read **once**, by resolved path. |
| Q30 | Privacy | The real on-call list gets the **same hard rule as the shift list**: never committed, never sent anywhere. Project `CLAUDE.md`, the design's "Hard rules", and `oncall/` in `.gitignore`. Only the synthetic `oncall.example/` is tracked. |
| Q31 | Toy experiment | `toy.py` copies and loads `oncall.example/`. The generator does **not** yet insert on-call names into records: logged as [feature debt](../feature-debt.md). |

## Decisions (round 5, 2026-12-02): Pass 2 with spaCy

| # | Topic | Decision |
|---|---|---|
| Q32 | Model | Pass 2 starts with **option D** of the design vote: spaCy named-entity recognition, the easiest first step. It sits behind `SpanModel`, so a llama-based LLM (option A) stays open, especially for the summarizer. |
| Q33 | `text-anonymizer` | **Dropped.** It loads its model at import time, rewrites text with its own `[ENTITY_PERSON_1]` placeholders and keeps a reversible map of raw names. `SpacyModel` calls spaCy directly. |
| Q34 | Handoff | Unchanged (Q22): in the same process, one string at a time, Pass 2 reads `Pass1Result.text`. Text with only Pass 1 applied is never written anywhere (Q16). |
| Q35 | What is removed | **Person names and phone numbers only.** Organisations, places, dates, URLs and spaCy's other entity types are left alone. |
| Q36 | Hints | *Superseded by Q48.* A hint is replaced only where a spaCy PERSON span overlaps it. `unresolved_hints` is still counted. |
| Q37 | Roles | A spaCy span that overlaps a hint takes the hint's `person_ids`, so it gets the role token; any other spaCy span becomes `[person]`. |
| Q38 | Pass 1 tokens | Model spans are **clipped** so they never cover a Pass 1 token: a span inside a token is dropped, one that overlaps a token is cut back to the text outside it. |
| Q39 | Jargon | A PERSON span whose text is in `jargon.txt` is dropped. Glossary terms that are also names (ALICE, Victor, …) are still replaced. |
| Q40 | spaCy model | The model name is a setting, default `en_core_web_sm`. The toy experiment also runs `en_core_web_trf`. English only (a known limitation). |
| Q41 | Start-up | The model is loaded once, when the anonymizer is built; if it does not load, start-up fails. A failure on one record still raises `Pass2Unavailable` (Q16). |
| Q42 | Targets | No recall or over-redaction targets yet: they will be tuned, logged in [feature debt](../feature-debt.md). |
| Q43 | Plan | Steps 14–18 below. Sending a record's strings to spaCy in one call stays deferred. |
| Q44 | Phone token | A phone number becomes `[phone]`; `phone` is added to `Span.kind`. |
| Q45 | Phone formats | International numbers with `+` and national numbers with separators, always. Short internal extensions only right after a cue word (`tel`, `phone`, `call`, `ext`, `x`, `mobile`). Run and fill numbers must survive. The **countries are a setting**, default Switzerland (CERN numbers are Swiss, sometimes French). |
| Q46 | Phone placement | The phone regex lives in **Pass 1**, next to the e-mail regex (reason `pattern`, counted as removed), so Pass 2 stays spaCy only. |

## Decisions (round 6, 2026-12-03): Pass 2 failures in the slides

The failing rows of the P2 column in `anonymizer/docs/slides.md` were re-run, as Pass 2 sees them (Pass 1's output text), through `en_core_web_sm` and `en_core_web_trf`. They are being walked through one by one.

| # | Topic | Decision |
|---|---|---|
| Q47 | A lone family name (`… and Smith checked HBP02.`, field `{"by": "Smith"}`) | Two cases. **A person on the expert list:** Pass 1 matches their family name alone against a global expert list, whatever the time, not only against the people on shift or on call now. **Anyone else** (on neither the shift list nor the expert list): `en_core_web_trf` is enough. In the re-run it tags `Smith` in the sentence and as a bare field value, where `sm` tags neither. |
| Q48 | A hint that is a word (`The tracker tripped. Mark the run bad.`), and unresolved hints in general | **Ask the parser.** A hint that no PERSON span confirms is still replaced, *unless* the pipeline tags it as a main verb (`pos_ == "VERB"`). An auxiliary (`AUX`, e.g. modal *Will*) is **not** a reason to keep it. The re-run with both `sm` and `trf`: `Mark` the verb is `VERB` and is kept; `Mark checked.` and `Mark: ok` are `PROPN` and are replaced; `Will` at a sentence start is `AUX` in all seven positions, and `WILL` and `Turner` are `NOUN` in `trf`, so all are replaced. The cost is accepted over-redaction of a true modal (`Will the crate come back?` is also `AUX`). The part-of-speech tags come from the same pipeline, so they add no model. Supersedes Q36 (a hint was replaced only under a PERSON span). |
| Q49 | An obfuscated e-mail (`Ola's plot, sent by ola at example dot org.`) | The Pass 1 e-mail regex (Q5) also accepts `at`, `[at]`, `(at)` for `@` and `dot`, `[dot]`, `(dot)` for `.`, between word characters, in any case (`ola AT example DOT org`, `ola(at)example.org`). It needs the whole `<word> at <word> dot <tld>` shape, so `at` and `dot` in ordinary text are left alone. The whole address becomes `[email]`. On its own, `trf` gives `[person]'s plot, sent by [person] at example dot org.`: the name goes, the domain stays, and a leftover domain is accepted. |
| Q50 | Bad misspellings and logins (`Hadxyd`, `Mxhxmmxd`, `Marc`, `Ji`, `lhyu`) | **Accepted as a known limitation**, with what `trf` catches (`Marc`, `Ji`, `lhyu`, as `[person]` without a role). Typos of 2 or more edits in a name (`Hadxyd` for Haddad, `Mxhxmmxd` for Mohammad) are unlikely in real records and leak with `trf`. Q4's fuzzy limits stay. Goes into [known limitations](../known-limitations.md). |
| Q51 | A nickname that is CMS jargon (`HB turned off the HO. Asked HB again.`, Hugo Brandt alias `HB`) | *Superseded by L6 of the [hint-referee design](../design-docs/2026-12-03-anonymizer-llm-hint-referee.md) (2026-12-03): the LLM referee decides `HB`, it is no longer left as jargon.* **Jargon wins.** A listed nickname or alias that is in `jargon.txt` (compared as written, as in Q39) is never matched and never becomes a hint, so it is left in the text and Q48 does not apply to it. The summarizer reads it from context. Given and family names that are also glossary terms (ALICE, Victor) are not affected (Q39). The overlay loader emits **`warnings.warn`** for each such nickname or alias, naming the person id and the term, because that nickname is not protected. The leak goes into [known limitations](../known-limitations.md). Measured and not chosen: following `trf`'s PERSON tag caught Hugo 9/9 but redacted the detector in 4 of 12 detector sentences (`sm`: 0/9). |
| Q52 | Next | The walkthrough **stops here**: `trf`'s tags can't separate a name from a word in the remaining cases (lowercase `victor`, `Will` as a modal). A local LLM as a **hint referee** is investigated in [its own design doc](../design-docs/2026-12-03-anonymizer-llm-hint-referee.md) (decisions L1–L5). `trf` stays a supported option; Pass 2's parts become plug and play. Lowercase single names are open until the probe (L4). The first step is step 19. After the probe (2026-12-03): **L4 decided**, Qwen3-8B is the referee with `trf` as the fallback; **L6**, the LLM referee decides `HB`, superseding Q51. Their implementation steps are still to be written. |

## Steps

### 0. Repository setup — PRs operations-orchestra/anonymizer#1, operations-orchestra/example-device#1
- [x] Commit the pending `.gitignore` change on `prototype/synthetic-record`
- [x] Merge `prototype/synthetic-record` into `main`; the rest of this step goes on `feature/anonymizer-step0`, and each later step on its own `feature/anonymizer-step<N>`
- [x] Add `anonymizer/tests/` with a `conftest.py` that loads only synthetic fixtures
- [x] Add a pixi task in `example-device/pixi.toml`: `test-anon = "pytest ../anonymizer/tests"`
- [x] Update the `Gate:` line above to also run `pixi run test-anon`
- [x] Add `.gitignore` entries for the real files: `shiftlist/`, `people.yaml`, `people.overlay.yaml`, `audit/` (see step 10)

### 1. Types (`anonymizer/__init__.py`, `anonymizer/types.py`) — PR operations-orchestra/anonymizer#2
- [x] Delete `RoleDirectory`
- [x] Add a frozen `Span(start, end, text, kind, reason, person_ids)`, where `kind` ∈ {name, initials, email, login} and `reason` ∈ {exact, fuzzy, ambiguous-word, short, shared-name, …}
- [x] Add a frozen `Pass1Result(text, replaced, hints)`
- [x] Update the `Anonymized` docstrings to the counter meanings from Q10
- [x] Update `EXAMPLE` so it matches the replacement tokens

### 2. People (`people.py`) — PR operations-orchestra/anonymizer#3
- [x] `Person(id, familyname, givenname, emails, logins, nicknames, spellings, aliases)`
- [x] A `PeopleDirectory` protocol with `get(id)`, `ids()` and `refresh()` (the refresh is only an interface for now: Q13)
- [x] `YamlPeopleDirectory` loaded from `people.example.yaml`
- [x] Overlay loader that merges nicknames, spellings and aliases. **An unknown id stops start-up**, and the error names the file and line.
- [x] Track `people.example.yaml` and `people.overlay.example.yaml`, synthetic only
- [x] Tests: loading, merging, unknown overlay id, missing fields

### 3. Shift list (`shiftlist.py`) — PR operations-orchestra/anonymizer#4
- [x] Load every `*.yaml` under `$ORCHESTRA_SHIFTLIST` at start-up
- [x] Validate each file: `start`, `end`, `timezone` (a valid IANA zone), `start < end`, a crew that is not empty, postings whose `roles` and `people` are not empty, and every id known to the directory. **Any error stops start-up and names the file and line** (from the YAML node marks).
- [x] Convert local times to epoch UTC with `zoneinfo`. Intervals are closed `[start, end]`.
- [x] `on_shift(t) -> dict[id, tuple[role, ...]]`: the union over every overlapping file, with roles in first-appearance order
- [x] `on_shift_any(*ts)`: the union over several instants (Q1, Q6)
- [x] Track `shiftlist.example/` with at least two overlapping shifts (a hand-over) and one gap
- [x] Tests: hand-over union, gap (nobody on shift), the boundary instants, the same person with different roles in two IOVs, each invalid case

### 4. Normalisation (`normalise.py`) — PR operations-orchestra/anonymizer#5
- [x] NFKC, case-fold, accents stripped (José = Jose)
- [x] **An offset map from normalised text back to the original**, because NFKC and case-folding can change string length (ß, ligatures)
- [x] Extra variant forms: ü→ue, ö→oe, ä→ae, ß→ss
- [x] Hyphens and spaces treated as the same
- [x] Optional name particles: van, van der, von, de, de la, al-, bin, ibn, …
- [x] `family_parts`: the single family names inside a compound one (Espinoza García → Espinoza, García; Ortega y Gasset → Ortega, Gasset), for Spanish and Portuguese double family names *(added in the session, 2026-12-02)*
- [x] Tests: round trip of the offsets on accented, ligature and CJK text

### 5. Word lists (`data/`) — PR operations-orchestra/anonymizer#6
- [x] `jargon.txt`: HB, HE, HF, HO, DQM, DCS, DOC, HCAL, ECAL, RPC, CSC, DT, … (ask the team to add to it)
- [x] `common_en.txt`: a frozen English list, with its source and license written in the file header
- [x] A loader that returns a single `frozenset` of normalised forms

### 6. Variants (`variants.py`) — PR operations-orchestra/anonymizer#7
- [x] For each person on shift, generate `Variant(form, kind, person_id, fuzzy_ok, short, common_word)`:
  - [x] both name orders, given names joined or hyphenated, "Family, Given"
  - [x] initial plus family name, and given name plus initial
  - [x] given name alone, and family name alone, and each of its `family_parts` (step 4)
  - [x] nickname plus family name, nicknames, spellings, aliases (exact)
  - [x] logins and emails (exact)
- [x] Initials only when they are listed as a nickname, never generated
- [x] `short` = 3 characters or fewer, so whole word only, capitalisation as in the directory, never fuzzy
- [x] `fuzzy_ok` = a given or family token of 5 or more characters (Q4)
- [x] `common_word` = the form is in the jargon or English list (used by O1)
- [x] Tests: the variant sets for Li Hua Yu, Mohammad (with Mo), and a particle name (van der Berg)

### 7. Matcher (`matcher.py`) — PR operations-orchestra/anonymizer#8
- [x] Exact multi-token matching on normalised text, via a single compiled regex or an Aho–Corasick automaton
- [x] Whole-word, case-sensitive matching for short names
- [x] Per-token fuzzy matching with `rapidfuzz.distance.DamerauLevenshtein`: distance ≤ 1 for 5–7 characters, ≤ 2 for 8 or more
- [x] A fuzzy hit that is a common or jargon word → a hint (`reason=ambiguous-word`), not replaced
- [x] An exact single-token hit that is a common word (Q15): replaced when capitalised mid-sentence; a hint at the start of a sentence or line, or in all caps
- [x] Email regex for any address → `[email]`
- [x] Possessives: `'s`, `’s`, and a bare `'` after s
- [x] Overlap resolution: the longest match, then the leftmost (Q7). The losers become hints.
- [x] Two on-shift people match one form: the roles they share, or `[person]` if they share none
- [x] Tests: every case in the design's test list, plus, with Mark on shift: "The tracker tripped. Mark the run bad." (a hint), "Called Mark about it." (replaced), "MARK" in a heading (a hint), and Mark at the start of a line (a hint)

### 8. Replacement and fields (`replace.py`) — PR operations-orchestra/anonymizer#9
- [x] Pass 1: apply its spans right to left on the original text, using the offset map, giving `Pass1Result.text`; map each hint's offsets into that text (Q22)
- [x] Pass 2: apply its spans right to left on the rewritten text (Q22)
- [x] Tokens: `[role]`, `[r1/r2]`, `[role]'s`, `[person]`, `[email]`
- [x] Recursive scan of every string value in `fields` (values only)
- [x] `author`: set to `None`, with `author_role` from `on_shift(t_recorded)`. Several roles are joined with `/` (Q21). An author not on shift gets `None`.
- [x] Tests: offsets after several replacements, nested fields, an author not on shift

### 9. Pass 2 interface (`model.py`) — PR operations-orchestra/anonymizer#10
- [x] A `SpanModel` protocol: `find(text, hints) -> list[Span]`, where `text` is `Pass1Result.text` and every span indexes it (Q22)
- [x] `StubModel` that returns `[]`
- [x] **An endpoint check**: refuse any endpoint that is not loopback, RFC 1918, or on an allowlisted internal network. Test it with hosted URLs (api.anthropic.com, api.openai.com).
- [x] When Pass 2 fails or times out, the record is held back (Q16): `anonymize()` raises `Pass2Unavailable` and the caller does not forward the record. Test it with a failing stub.
- [x] A test marked `@pytest.mark.model`, skipped by default

### 10. Facade and audit (`anonymizer.py`) — PR operations-orchestra/anonymizer#11
- [x] `Pass1Anonymizer.anonymize(record) -> Anonymized`: shift lookup → variants → matcher → Pass 1 replacement → Pass 2 (stub) on the rewritten text → Pass 2 replacement → counts (Q22)
- [x] Build the variants once per set of people on shift (a cache keyed by a frozenset of ids)
- [x] `audit.sample(records, n=200, seed, hint_cap)`: a sample stratified by `source`, plus records with hints up to `hint_cap` (Q17)
- [x] `audit.export(sample, dir)`: one JSONL line per record, `{native_id, source, raw, anonymized, marked: [], wrongly_replaced: []}`, written to a git-ignored `audit/` folder (Q18, Q19)
- [x] `audit.score(dir)`: **recall** = the fraction of marked occurrences in the raw text covered by a replaced span; **over-redaction** = the fraction of replacements listed as wrong. Only these aggregates are printed.
- [x] Wire this into `Anonymizer.audit()`
- [x] Tests: the seed gives the same sample, the stratification, scoring on hand-made marks
- [x] Tests: synthetic records end to end, and checks that the counts are right

### 11. Toy experiment — PRs operations-orchestra/anonymizer#12, operations-orchestra/example-device#3
- [x] Generate synthetic records (`orchestra synth`) using names from `people.example.yaml`
- [x] Change the generator so it writes the names it inserts as audit marks in the JSONL format (Q20)
- [x] Run `audit()` on the toy set and record the recall and over-redaction
- [x] Run Pass 1 and write a short report: replaced, hints, misses, false positives ([toy experiment](2026-12-02-toy-experiment.md))
- [x] Add what we learn to [known limitations](../known-limitations.md)

### 12. Wrap-up
- [x] `graphify update .` (the graph holds code only)
- [x] A session record in `dev-log/salvatore/`, linked to the graph report for that date
- [x] Check that every step's PR (`feature/anonymizer-step0` … `step11`) is merged into `main`

### 13. On-call experts (`shiftlist.py`) — PRs operations-orchestra/anonymizer#13, operations-orchestra/example-device#4, operations-orchestra/utils#2
- [x] Design doc: replace "On-call people are listed in every shift they cover. There are no standing roles." with the `$ORCHESTRA_ONCALL` folder (Q23–Q25), and add the on-call list to "Hard rules" (Q30)
- [x] Project `CLAUDE.md`: the on-call list never leaves its machine, like the shift list (Q30); `oncall/` in `.gitignore`
- [x] `ShiftList.load(people, path=None, oncall=None)`: `oncall` defaults to `$ORCHESTRA_ONCALL`; the same rules as the shift folder (unset, not a folder, no `*.yaml`, a `*.yml` file, any invalid file → `ShiftFileError` naming the file and line) (Q27, Q28)
- [x] Merge both folders into one `ShiftList`; each file read once by resolved path; same or nested folders → `warnings.warn` naming both (Q29)
- [x] Error messages shared by both folders say "shift or on-call file" where they now say "shift file"
- [x] Track `tests/fixtures/oncall.example/` with week-long windows and `on-call` role names (Q25), and add **one synthetic person** to `people.example.yaml` who is on call but never on shift. First check which tests and toy outputs depend on the directory's size, and update them in this step.
- [x] Update the callers of `ShiftList.load` (`toy.py`, `conftest.py`, tests); `toy.py` copies `oncall.example/` next to `shiftlist.example/` (Q31)
- [x] Tests: the on-call-only person is replaced by their on-call role at `t_event` or `t_recorded` and gets `author_role` at `t_recorded`; a person on shift and on call at once gets the union of roles; a hand-over at the week boundary (closed intervals); a gap with nobody on call; each start-up failure of the on-call folder; the warning and the single read for the same folder and for nested folders
- [x] [Known limitations](../known-limitations.md): over-redaction over the on-call window (Q26); [feature debt](../feature-debt.md): the toy generator inserts no on-call names (Q31)
- [x] `graphify update .`, a session record and the graph report for that date

### 14. Phone numbers (Pass 1, next to the e-mail regex) — PR operations-orchestra/anonymizer#15
- [x] `phone` added to `Span.kind`; `[phone]` written like `[email]`, counted in `removed` (Q44, Q46)
- [x] A phone regex with reason `pattern`: international numbers with `+`, national numbers with separators, short extensions only after a cue word (Q45)
- [x] The countries are a setting, default Switzerland; France one setting away (Q45)
- [x] Tests: Swiss and French numbers in several spellings, an extension after each cue word, a bare extension left alone, run and fill numbers and timestamps left alone, a phone number inside `fields`

### 15. `SpacyModel` (`model.py`) — PRs operations-orchestra/anonymizer#16, operations-orchestra/example-device#6, operations-orchestra/utils#4
- [x] Remove `text-anonymizer` from `example-device/pixi.toml` and `pixi.lock`, and from the import check in `utils/Dockerfile`; spaCy and `en_core_web_sm` stay (Q33)
- [x] `SpacyModel(model="en_core_web_sm")`, a `SpanModel`: loads the model once when built and fails start-up if it does not load (Q40, Q41)
- [x] PERSON entities become `Span(kind="name", reason="model")`; spans whose text is in `jargon.txt` are dropped (Q35, Q39)
- [x] The anonymizer takes the model as a setting; `StubModel` stays for tests
- [x] The `@pytest.mark.model` test and the `span_model` fixture run against `SpacyModel` (pays back the feature-debt entry)
- [x] Tests: names mid-sentence and at a sentence start, a jargon term tagged as a person, a model that fails to load, an exception on one record → `Pass2Unavailable`

### 16. Combining with Pass 1 (`replace.py`, `anonymizer.py`) — PR operations-orchestra/anonymizer#17
- [x] Clip model spans to the text outside Pass 1 tokens; drop spans inside a token (Q38); update [known limitations](../known-limitations.md)
- [x] Resolve a hint only where a PERSON span overlaps it, and give that span the hint's `person_ids` (Q36, Q37)
- [x] Tests: `Mark [Shift leader]` → `[person] [Shift leader]`, a span entirely inside a token, a hint resolved to a role, a hint left unresolved and counted, counters after clipping

### 17. Toy experiment with Pass 2 — PRs operations-orchestra/anonymizer#18, operations-orchestra/example-device#7
- [x] The generator also inserts phone numbers and writes them as audit marks
- [x] Run `audit()` and the Pass 1 + Pass 2 report with `en_core_web_sm` and with `en_core_web_trf` (`trf` for the experiment only, not the default image) (Q40)
- [x] Report: recall, over-redaction, what spaCy catches that Pass 1 missed (off-shift names, sentence-start hints), and its false positives ([toy experiment with Pass 2](2026-12-02-toy-experiment-pass2.md))
- [x] [Feature debt](../feature-debt.md): recall and over-redaction targets still to tune (Q42); [known limitations](../known-limitations.md): English only (Q40)
- [x] Design doc: the open section records option D as the first Pass 2, option A still open (Q32)

### 18. Wrap-up
- [x] `graphify update .`, a session record and the graph report for that date
- [x] Check that every step's PR is merged into `main`

### 19. Probe: a local LLM as the hint referee ([design](../design-docs/2026-12-03-anonymizer-llm-hint-referee.md), L1–L5) — PR operations-orchestra/anonymizer#19
- [x] `llama.cpp` (`llama-server`) on the developer's machine, serving GGUF instruct models on `127.0.0.1`: a Qwen-family ~8B, a Gemma-family ~4B and a ~3B model. The exact builds and quantisation go into the probe record (L2)
- [x] A tracked, labelled, synthetic probe set (`tests/fixtures/hint_probe.example.yaml`): the walkthrough's sentences (25 lowercase, 21 `HB`, 19 `Will`/`Mark`/`Turner`, `Mark 1 prototype`, the two `Victor`s), each with its candidate person and the label `person`, `word` or `ambiguous`
- [x] A referee interface next to `SpanModel` and two backends: spaCy tags (Q48, and PERSON or PROPN for lowercase) and an LLM client. One narrow question per hint, temperature 0, constrained `person`/`word` answer, endpoint through `check_endpoint()`. Tests use a stub server
- [x] `python -m anonymizer.probe`: runs each referee over the probe set and reports accuracy per group (people caught, words kept) and time per call
- [x] How the container reaches the host's server (e.g. `host.docker.internal` on the `check_endpoint` allowlist); the gate itself keeps `--network none`
- [x] Record [`dev-log/anonymizer/2026-12-03-llm-probe.md`](2026-12-03-llm-probe.md) with the results, and settle L4 and the design doc's open questions that the results answer
- [x] `graphify update .`, a session record and the graph report for that date

## Open questions

None for steps 14–18. The LLM option (A), GPU and speed budget stay with the team vote in the design doc.

Round 6 (Q47–Q52), still to settle; their steps follow the step 19 probe:
- **The global expert list.** What is it: every person in any on-call file whatever the window, a separate list, or the people directory? Does it have the same hard rule as the shift and on-call lists (Q30)? What token does an expert who is not on duty get: `[person]`, or a role?
- **A lone family name that is a common word** (Turner, Will): does Q15's position rule apply to expert-list matches too?
- **`en_core_web_trf` as the default model.** Q47 relies on it, but Q40 keeps `en_core_web_sm` as the default and leaves `trf` (with `torch`) out of the image.
