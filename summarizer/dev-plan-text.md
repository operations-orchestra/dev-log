# Summarizer, text: development plan

*Started 2026-12-04. Built from [the summarizer design](../design-docs/2026-11-30-summarizer-design.md) (with its 2026-12-04 amendments) and the decisions below. Tick each box when it is done.*

Related: [plots plan](dev-plan-plots.md) · [slides plan](dev-plan-slides.md) · [known limitations](../known-limitations.md) · [feature debt](../feature-debt.md)

Gate: `cd example-device && pixi run test && pixi run test-anon && pixi run test-summarizer` (run in the `operations-orchestra:latest` image: see the `orchestra-dev-session` skill). Step 0 adds the `test-summarizer` task; step 1 adds the `record` tests to it.

Order of the three summarizer plans: **text** (including text stripped from slides) → **plots** → **slides**. Start a step with "start step N in plan summarizer/text".

## Decisions (round 1, 2026-12-04)

| # | Topic | Decision |
|---|---|---|
| Q1 | Design | The [2026-11-30 design](../design-docs/2026-11-30-summarizer-design.md) stands. Changes are dated amendments to it. |
| Q2 | Input size | Usually 20–30 entries of a few sentences each, a few hundred words in all; any number is allowed. The design's sizing holds. |
| Q3 | One call | v1 makes **one model call** per summary. Nothing may preclude map-reduce later (Q9). |
| Q4 | Model | **Qwen3-8B**, the anonymizer's model, for text. Qwen3-VL-8B comes later, with images, after a literature review. |
| Q5 | Plots | Plots come from logbook attachments, from DQM data and from slides. All in the future: text first. |
| Q6 | Plan order | Text (including text stripped from slides) → plots → slides. Three plans in `dev-log/summarizer/`. |
| Q7 | Test data | Hand-written incidents. The `example-device` incidents were written by an LLM, so they are not used to judge summaries. |

## Decisions (round 2, 2026-12-04)

| # | Topic | Decision |
|---|---|---|
| Q8 | Purpose | v1 ships one prompt, `incident/v1`. `purpose` only picks the prompt file; nothing in the code depends on it. |
| Q9 | Map-reduce later | Three rules: (1) cites always name original Record entries; a later merge step passes them through. (2) The **batch planner** is the single place that decides what happens to input that does not fit: today "too long → shifter", later "too long → map-reduce". (3) Partial summaries are an internal type, never stored, so "never summarize stored own output" holds. |
| Q10 | Slide text | A slide-text **adapter in `utils`**, outside the summarizer: one record per slide, cited as deck + slide number, anonymized like any other text. PDF first. The prompt says slide text may refer to plots the model cannot see. |
| Q11 | Plans and skill | The `orchestra-dev-session` skill reads `dev-log/<component>/dev-plan-<name>.md` for "plan <component>/<name>", on branches `feature/<component>-<name>-step<N>`. |
| Q12 | Plots and slides plans | Bare placeholders: blocked until the humans learn how to do this; step 1 is a literature review. |
| Q13 | Fixtures | About **10 incidents**, written by the team from a template (step 8), tracked in the summarizer repo. |
| Q14 | Model client | `LlamaClient` and `check_endpoint` move from the anonymizer to `utils` (step 0). The summarizer's answer is grammar-constrained JSON. |
| Q15 | Gate and bench | The gate uses a stub model only. A separate bench runs real models and writes a report graded by hand. The pass bar is set after the first run. **Claude Opus 5.5, Sonnet 5.5 and Haiku 5.5** are benchmarked as alternatives to Qwen. |

## Decisions (round 3, 2026-12-04)

| # | Topic | Decision |
|---|---|---|
| Q16 | Claude stays out of production | Every Claude interface is in a **separate package** (Q24). The production `Summarizer` is built only with a `LlamaClient`; `check_endpoint` is unchanged. The Claude bench sends only fixtures flagged `synthetic: true` and refuses anything else. A test proves the production path refuses a hosted URL. No credentials → the Claude setups are skipped and the report says so. A dated design amendment records the bench-only exception. |
| Q17 | Bench setups | Qwen3-8B thinking off (the production candidate); Qwen3-8B thinking on; Opus 5.5, Sonnet 5.5 and Haiku 5.5 at effort `low` (Claude takes no temperature, and thinking cannot be turned off on Opus 5.5). **3 repeats per incident** for every setup that is not deterministic, spread reported. Same prompt file and same JSON schema for all (structured outputs on Claude, a grammar on Qwen). |
| Q18 | What the bench decides | Claude is the **reference ceiling**: it can never be deployed. No larger local model until the first run shows a gap worth closing. |
| Q19 | Grading | **Blind**: summaries shuffled and labelled A/B/C…, the key to setups in a separate file. Per sentence: supported or not; per incident: reference key facts covered. One grader per incident, two on a few to check agreement. |
| Q20 | Slide adapter | `pypdf` (BSD; PyMuPDF is AGPL). One `RawRecord` per slide, **the same format as logbook records**, presenter as `author`. Slides with no text are skipped and counted. |
| Q21 | Step order | See the steps below, with Q26's revision. |

## Decisions (round 4, 2026-12-04)

| # | Topic | Decision |
|---|---|---|
| Q22 | New package | Holds the shared data shapes and the store: `RawRecord` and `SourceAdapter` (from `example-device/adapters/base.py`), `Entry` and its constants (from `utils`), `Anonymized` (from `anonymizer`), the `Describer` registry (new), `RecordStore` and `schema.sql` (from `aggregator`). The aggregator keeps `linker.py` and `view.py`. Every import is updated in one set of PRs, **no re-export shims**. Pays back the anonymizer's "`RawRecord` is imported across repositories". |
| Q23 | Its name | **`record`**, a new repository. |
| Q24 | Claude package | A new repository, **`hosted-bench`**: depends on `summarizer` and the `anthropic` SDK; nothing depends on it. The summarizer's gate tests that no summarizer module imports `anthropic` and that its dependencies do not list it. |
| Q25 | Fixture form | **Raw synthetic records** with synthetic people, run through the anonymizer, as will happen in reality. Summaries may later help correct the anonymizer's mistakes (Q31). |
| Q26 | Step order | `record` is inserted after step 0; the bench splits into 9a (local) and 9b (`hosted-bench`). |

## Decisions (round 5, 2026-12-04)

| # | Topic | Decision |
|---|---|---|
| Q27 | Anonymizer in the bench | One anonymizer setup per run, **`qwen` by default**; its name and version go into the report. |
| Q28 | Frozen input | The bench anonymizes each incident **once** and freezes the entries to a file. Every setup, Claude included, reads that file, so all see byte-identical input; it is rebuilt only when the anonymizer setup or version changes. Claude only ever sees anonymized text of synthetic records; the anonymizer always runs locally. |
| Q29 | Fixture layout | The anonymizer's **toy-set layout** (`RawRecord`-shaped records, synthetic people directory, shift list, on-call files, as `toy.load_context` reads them), plus `reference.yaml` with the key facts written in role terms. Tracked in `summarizer/tests/fixtures/`, flagged `synthetic: true`. |
| Q30 | Leaks in the bench | Per incident, the report counts (1) names left in the anonymized input (exact, since the people are synthetic and listed) and (2) names in each summary (the step 5 check). The grading sheet has a "personal data in this summary" tick. |
| Q31 | Summaries correcting the anonymizer | Not in this plan: [feature debt](../feature-debt.md), to be designed from Q30's counts. |
| Q32 | Out of v1 | `which_parts`, a CMS glossary in the prompt (would be `incident/v2`), `daily_summary`, PPTX slides. |

## Steps

### 0. `LlamaClient` and `check_endpoint` → `utils` (Q14) — PRs operations-orchestra/utils#6, operations-orchestra/anonymizer#30, operations-orchestra/example-device#10
- [x] `utils/utils/llama.py` holds `LlamaClient`, `LlamaError`, `check_endpoint`, `EndpointRefused`, `ModelLoadError` and the allowlist; the anonymizer imports them from `utils`, its tests unchanged and green
- [x] Tests in `utils`: hosted endpoints refused, loopback and RFC 1918 accepted, an allowlist cannot admit a hosted API (moved from `anonymizer/tests/test_model.py`)
- [x] `example-device/pixi.toml`: a `test-summarizer` task (`pytest ../utils/tests` for now: `summarizer/tests` does not exist yet, and pytest fails on a missing path; step 2 adds it)

### 1. New `record` repository (Q22, Q23) — PRs operations-orchestra/record#1, operations-orchestra/utils#7, operations-orchestra/aggregator#1, operations-orchestra/anonymizer#31, operations-orchestra/example-device#11, operations-orchestra/orchestrator#1, operations-orchestra/sparsifier#1, operations-orchestra/summarizer#1
- [x] Repository `operations-orchestra/record` with package `record`: `RawRecord`, `SourceAdapter`, `Entry` and the link and status constants, `Anonymized`, `RecordStore`, `schema.sql`
- [x] The `Describer` protocol, `register()` and `describe()` with the design's fallback (`'<type> on <element>: <payload keys>'`)
- [x] Every import updated in `anonymizer`, `aggregator`, `summarizer`, `utils`, `example-device`, `orchestrator`, `sparsifier`; no shims; `../record` on the pixi `PYTHONPATH`
- [x] The `record` tests (store tests moved from where they are now) run in the gate
- [x] [Feature debt](../feature-debt.md): pay back the anonymizer's "`RawRecord` is imported across repositories"
- [x] `utils/scripts/setup-workspace.sh` clones `record`

### 2. Summarizer types and prompt layout (Q1, Q8)
- [ ] `Sentence`, `Summary` (`text` property, `purpose`, `model`, `prompt`), `PartSpan`, `SummaryFailed(reason)` and the `Summarizer` protocol as in the design; the old skeleton `Summary` goes
- [ ] `summarizer/prompts/incident/v1.md`, loaded by purpose; an unknown purpose raises
- [ ] A prompt file that has produced a stored summary is never edited: a test checks a hash list of released prompts
- [ ] `example-device/pixi.toml`: `test-summarizer` gains `../summarizer/tests`, the summarizer's first tests

### 3. Input numbering and the batch planner (Q9)
- [ ] Entries numbered `[S1]…[Sn]` in `t_start` order, free text as is, structured entries through `describe()`; summarizer-produced entries are left out
- [ ] A `BatchPlanner` that measures the numbered input against the model's context with room for the reply and returns a plan: one call, or "too long" → `SummaryFailed("input_too_long")`. This is the single seam for map-reduce later (Q9)
- [ ] An internal `PartialSummary` type, never storable (no `to_entry`), so the seam has its type; not used yet
- [ ] Tests: ordering, describe fallback, own output excluded, too-long input, cites map back to entry ids

### 4. Qwen backend (Q14)
- [ ] `LlamaSummarizer` built only with a `utils.LlamaClient`; grammar for `[{"sentence": "...", "cites": ["S1"]}]`; temperature 0, seed, thinking off (and a `thinking` setting for the bench, Q17)
- [ ] Checks: JSON parses, every sentence cites, every cite is one of `S1…Sn`; any failure → `SummaryFailed` with its reason; no retry loop, no partial summary
- [ ] Tests against a stub server: a good answer, an uncited sentence, an unknown cite, broken JSON, a timeout; a hosted URL is refused at construction (Q16)
- [ ] Gate test: no summarizer module imports `anthropic`, and `anthropic` is not among its dependencies (Q24)

### 5. Names check on the output (design "Names check")
- [ ] The draft goes through anonymizer Passes 1 and 2 before it is stored; every hit is replaced and returned as a highlighted span for the reviewer
- [ ] Tests: an invented synthetic name, expanded initials, a clean summary

### 6. `to_entry()` (design "Storage")
- [ ] `Summary.to_entry(incident)` builds the `HI` / `report` / `summary/<purpose>` entry, `review_status=proposed`, `producer`, `producer_version`, `t_start`/`t_end` from the cited entries, and one `direct` link per cite with status `proposed`
- [ ] Test: a summary stored in a `RecordStore` and read back

### 7. Slide-text adapter in `utils` (Q10, Q20)
- [ ] `utils` slide adapter (a `SourceAdapter`): a PDF deck → one `RawRecord(source="slides", native_id="<deck>#<n>", author=<presenter>, text=…)` per slide, with `pypdf`
- [ ] Slides with no text are skipped and counted
- [ ] Tests on a small synthetic PDF built in the test; a slide record runs through the anonymizer facade
- [ ] [Known limitations](../known-limitations.md): text only; what plots and images on a slide say is not seen

### 8. Fixture template and checklist (Q13, Q25, Q29)
- [ ] `summarizer/tests/fixtures/TEMPLATE/`: an empty incident in the toy-set layout (records, people, shift list, on-call) plus `reference.yaml`, flagged `synthetic: true`
- [ ] `summarizer/tests/fixtures/README.md`: the checklist for writers (20–30 entries of a few sentences, synthetic people only, names written as people would, key facts in role terms, no LLM-written text)
- [ ] A loader and a test that every fixture loads and is flagged synthetic
- [ ] The team then writes the incidents (not a session task)

### 9a. Local bench (Q17–Q19, Q27, Q28, Q30)
- [ ] `python -m summarizer.bench`: anonymizes each fixture once with the chosen anonymizer setup (default `qwen`) and freezes the entries; rebuilds only when the setup or version changes
- [ ] Runs Qwen3-8B thinking off and thinking on on the frozen entries
- [ ] Report: per incident and setup, `SummaryFailed` reasons, time, names left in the anonymized input, names in the summary; anonymizer setup and version, model and prompt version
- [ ] A blind grading sheet (A/B/C…, key in a separate file): supported/unsupported per sentence, key facts covered, a personal-data tick
- [ ] A setup interface the hosted bench plugs into without the summarizer knowing about it

### 9b. `hosted-bench` repository (Q16, Q24)
- [ ] Repository `operations-orchestra/hosted-bench`: depends on `summarizer` and `anthropic`; adds Opus 5.5, Sonnet 5.5 and Haiku 5.5 setups at effort `low`, structured outputs with the same JSON schema, 3 repeats per incident
- [ ] Reads only frozen entries of fixtures flagged `synthetic: true`; refuses anything else, Record entries included (tested)
- [ ] No credentials → Claude setups skipped and reported as such
- [ ] Writes into the same report and grading sheet as 9a
- [ ] Design amendment confirmed: the bench-only exception to "local models only"

### 10. First measurement run (Q15, Q18) — blocked until at least 5 hand-written incidents exist
- [ ] Run 9a and 9b on every fixture; graders fill in the sheet
- [ ] Record `dev-log/summarizer/YYYY-MM-DD-benchmark.md`: the gap between Qwen3-8B and the Claude ceiling, leak counts, failures
- [ ] Propose a pass bar and a decision rule for the team; decide whether a larger local model is worth trying
- [ ] `graphify update .`, a session record and the graph report for that date

## Open questions

- **Pass bar and decision rule:** set after the first graded run (step 10).
- **Summaries correcting the anonymizer:** [feature debt](../feature-debt.md), from Q30's counts.
- **Evaluation for training labels and model collapse:** design-doc open item 1, still open.
