# Summarizer: design decisions

*Status: draft, 2026-11-30; amended 2026-12-04 (see "Amendments" at the end, and the [text plan](../summarizer/dev-plan-text.md)). Covers text-only v1. Evaluation, slide decks, `daily_summary` and the sparsifier's formats are open (last section).*

The summarizer drafts a short summary of an incident from the Record entries linked to it. Every sentence cites the entries it drew on. A shifter always reviews the draft and has the final say. The summarizer pre-fills; it never decides.

## Scope of v1

- **Input:** text, a few hundred words: the anonymized logbook entries of one incident, plus structured entries (readings, certification, DQM) that appear only as citations.
- **Output:** one or two paragraphs. The length is set by the prompt ("summarize in 1–2 paragraphs"), not checked in code.
- **Purpose:** one incident at a time. `daily_summary` and slide decks come later.

## Hard rules

- **Local models only, for every customer.** The summarizer talks only to a model on the same machine or on the private network, and refuses to start otherwise. This holds even though its input is already anonymized: some customers cannot send even anonymized text out (proprietary or security reasons), and the anonymizer's recall is not 100%.
- **A person has the final say.** No AI summary counts as approved until a shifter confirms it.
- **The model never writes links or pointers.** It cites `[S1]…[Sn]`; code maps them.

## When it runs and what it reads

- **Triggers:** the orchestrator closes an incident, or a shifter clicks "draft summary" in the viewer.
- **Inputs:** exactly the entries linked to the incident by `direct` links with status `proposed` or `confirmed`, ordered by `t_start`. The summarizer does not search; choosing what belongs to an incident is the orchestrator's and aggregator's job.
- **Never its own output:** entries produced by the summarizer are excluded from its inputs, so it never summarizes a summary (see "model collapse" below). *Proposed; to confirm.*
- **Context check:** if the inputs do not fit the model's context window with room for the reply, the model is not called and the incident goes to a shifter. This is a safety check (llama.cpp may otherwise cut the input silently), not a style rule.

## Interfaces (protocols only)

The sparsifier's internals are not needed. The summarizer needs only that every structured item is a `utils.Entry` with a `raw_ref`, and a way to turn it into one line of text.

```python
# utils, next to Entry
class Describer(Protocol):
    def describe(self, entry: Entry) -> str:
        """One line a person or a model can read, e.g. 'PS HV-12: fault'."""

def register(source: str, type: str, describer: Describer) -> None: ...
def describe(entry: Entry) -> str:
    """Looks up source/type. Fallback: '<type> on <element>: <payload keys>', so a missing
    describer never blocks a summary."""
```

Each producer (an adapter, the anonymizer, the sparsifier) registers describers for its own entry types.

```python
# summarizer
@dataclass(frozen=True)
class Sentence:
    text: str
    cites: list[str]                  # Record entry ids, at least one

@dataclass(frozen=True)
class PartSpan:
    start: int                        # character offsets into Summary.text
    end: int
    part: str                         # detector part, e.g. "HBP02"
    role: str                         # filed, mentioned, affected, suspected, cause

@dataclass(frozen=True)
class Summary:
    sentences: list[Sentence]
    purpose: str                      # "incident" in v1
    model: str                        # model name and version
    prompt: str                       # "<purpose>/v<n>"

    @property
    def text(self) -> str: ...        # sentences joined, without citation markers
    def to_entry(self, incident: str) -> Entry: ...

class SummaryFailed(Exception):
    reason: str   # input_too_long, model_error, timeout, bad_json, uncited_sentence, unknown_cite

class Summarizer(Protocol):
    def summarize(self, entries: list[Entry], purpose: str) -> Summary:
        """Raises SummaryFailed; never returns a partial summary."""

    def which_parts(self, summary: Summary) -> list[PartSpan]:
        """Which detector parts the summary is about, as span ranges into its text."""
```

`which_parts` is span extraction on the summarizer's own output, so it belongs here. Only its protocol is defined now. It returns spans, the same idea as the anonymizer's pass-2 contract, and its roles are the part-reference roles already used in the Record.

## Model contract

- **What the model sees:** the inputs numbered by code, one per line: logbook text as is, structured entries through `describe()`, e.g. `[S3] PS HV-12: fault`.
- **What it returns:** JSON only, `[{"sentence": "...", "cites": ["S1", "S3"]}]`. Code assembles the text.
- **Checks in code:** the JSON parses; every sentence cites at least one input; every cite is one of `S1…Sn`. Any failure raises `SummaryFailed`. There is no retry loop.
- **Structured sources pass through as citations:** "The high voltage of this supply had a fault, see [S3]". The viewer turns the cite into a link that follows the entry's `raw_ref` to the details.
- **Names check on the output:** before storing, the draft goes through anonymizer passes 1 and 2, because a model can invent a name or expand initials. Any hit is replaced and highlighted for the reviewer.

## Storage as a Record entry

| Field | Value |
|---|---|
| `record_class` | `HI` (human interpretation) |
| `kind` | `report` |
| `type` | `summary/<purpose>` |
| `t_start`, `t_end` | span of the cited entries |
| `review_status` | `proposed` |
| `producer` | `summarizer:<model>` |
| `producer_version` | `<purpose>/v<n>` (the prompt) |

Each cite becomes a `direct` link with status `proposed`. `Summary` is a thin layer that builds this entry; there is one storage path.

## Review by a shifter

- **Accept:** the AI entry becomes `confirmed`.
- **Correct or reject:** the AI entry becomes `corrected` or `rejected` and is kept, never overwritten. The shifter writes the summary in the logbook; the elog adapter brings it in through the anonymizer, and the Orchestra links it to the incident as the summary that replaces the draft.
- **The viewer** shows the human summary. The AI draft is hidden until a person asks for it.
- **Personal data:** the review screen highlights every span pass 2 marked uncertain, and confirming requires ticking "no personal data remains". Shifters are told to write roles, not names; the anonymizer still runs on their text as on all other text.
- **Labels:** each pair of AI draft and final summary, with its inputs, model, prompt and decision, is one example for later training.

## Failure

Any `SummaryFailed` stops the draft. The incident is marked as needing a human summary by the shifters, and the failure is recorded with model, prompt and input ids. The summarizer never falls back to another endpoint and never stores a partial summary.

## Model and deployment

- **Shared with anonymizer pass 2:** the same llama.cpp server sidecar, the same `openai_compatible` backend, the same internal-only `docker-compose` network, weights mounted at run time. Same weights as pass 2 by default, with a different prompt; the model is a profile, so it can be split off later.
- **Sizing:** under 1k tokens in and about 150 out. A quantized 7–8B model should fit on CPU. Two benchmark runs, CPU and GPU, with the same model and the same inputs.
- **Speed budget:** a draft within 10 minutes of the trigger. CPU is the default; GPU is optional if available locally.
- **Input to the pass-2 vote:** the chosen model must also summarize well, not only tag spans.

## Prompts

- Each prompt is a file, `summarizer/prompts/<purpose>/v<n>.md`.
- A version is never changed once it has produced a stored summary; any edit is a new version.
- `producer_version` names it, so every summary, label and replay traces back to the exact prompt.

---

## Open

1. **Evaluation (deferred).** No test set or pass bar yet. The concern is *model collapse*: summarizing, and later training on, text that a model generated. Points to settle:
   - whether the synthetic incidents in `example-device` may be used for testing at all, or only real anonymized logbooks;
   - training labels from human-reviewed summaries only, and whether "accepted unchanged" counts as a full label or a weaker one (it may be rubber-stamping);
   - the rule above that the summarizer never reads its own output.
2. **Slide decks.** Their own brainstorming and planning documents: adapter, unit (deck or slide), names on slides, plots.
3. **`daily_summary`** and summaries at the end of a shift.
4. **Sparsifier formats** and its describers; designed separately, against the `Describer` protocol.
5. **Elog adapter.** Not written yet; the human-summary path depends on it.
6. **`which_parts` implementation**, against the protocol above.

---

## Amendments

### 2026-12-04 (text plan, rounds 1–5)

Decisions in full: [`summarizer/dev-plan-text.md`](../summarizer/dev-plan-text.md).

1. **Input size.** Usually 20–30 entries of a few sentences, a few hundred words in all; any number is allowed. The sizing above holds. *(Q2)*
2. **Room for map-reduce.** v1 makes one call, but: cites always name original Record entries (a later merge step passes them through); a **batch planner** is the single place that decides what happens to input that does not fit (today: to a shifter; later: map-reduce); partial summaries are an internal type and are never stored. *(Q3, Q9)*
3. **Shared types move to a new `record` package**: `RawRecord`, `SourceAdapter`, `Entry`, `Anonymized`, the `Describer` registry and `RecordStore`. The interfaces above import from `record`, not `utils`. *(Q22, Q23)*
4. **Model client in `utils`.** `LlamaClient` and `check_endpoint` move from the anonymizer to `utils`; the summarizer's answer is grammar-constrained. *(Q14)*
5. **Slide text** enters as ordinary records: a `utils` adapter turns a PDF deck into one `RawRecord` per slide (presenter as author), which the anonymizer handles like a logbook record. The summarizer does not know where an entry came from. *(Q10, Q20)*
6. **Bench-only exception to "local models only".** Claude Opus 5.5, Sonnet 5.5 and Haiku 5.5 are benchmarked as a reference ceiling, **only** on hand-written synthetic incidents, after the local anonymizer, from a separate repository (`hosted-bench`) that nothing depends on. The production summarizer is built only with a local `LlamaClient`, and its gate checks that it never imports `anthropic`. This is not a way to deploy a hosted model. *(Q15–Q18, Q24, Q28)*
7. **Evaluation, first part.** About 10 hand-written incidents (raw synthetic records in the anonymizer's toy-set layout, plus reference key facts), anonymized once and frozen, summarized by every bench setup, graded blind. The pass bar comes after the first run. Training labels and model collapse (open item 1) stay open. *(Q7, Q13, Q19, Q25, Q27–Q30)*

