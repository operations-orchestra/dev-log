# Salvatore: Designing the summarizer for text-only incidents

The summarizer was a skeleton: a `Summary` dataclass, a `Summarizer` protocol taking `list[Anonymized]`, and three named purposes (`root_cause`, `followup`, `daily_summary`). A design review ("grill me", four rounds) cut the scope to a first version that only handles text:

- **Input:** the anonymized logbook entries of one incident, a few hundred words, plus structured entries that appear only as citations.
- **Output:** a draft of one or two paragraphs in which every sentence cites its sources.
- **Review:** a shifter always reviews the draft and has the final say. The AI pre-fills; it never decides.

The design is written up in `design-docs/2026-11-30-summarizer-design.md`. Evaluation is deferred because of a concern about model collapse. Slide decks and `daily_summary` get their own planning later. No code was written in this session.

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🛠️ Correction | Start smaller than an incident root cause: summarize text of a few hundred words into "less than a paragraph or two". The length is set by the prompt alone ("summarize in 1–2 paragraphs"), which in Salvatore's experience keeps verbosity down.<br>**Before:** `root_cause` first, with a hard character limit checked in code, one retry, then truncation at a sentence boundary, and an output ceiling of about 150 words.<br>**Now:** no length check in code.<br>**Why key:** sets the scope of v1, and the small input is what makes a CPU-only model realistic.<br>corrects: the AI's proposal of `root_cause` and a code-enforced character limit<br>led_to: #A1, #A7 |
| ☐ H2<br>🛡 Constraint | Never send the summarizer's input to a hosted model, even though it is already anonymized. Some customers outside CMS cannot send even anonymized text out, for proprietary or security reasons.<br>**Why key:** makes "local models only" a product rule for every customer, not only a CMS rule about raw text.<br>led_to: #A1 |
| ☐ H3<br>🎯 Direction | A failed draft stops and requires a human summary from the shifters. A complicated incident needs a human in the loop anyway, and these human summaries will become labels for reinforcement learning. AI can be trusted with routine reports ("everything normal", "a power supply tripped, known vendor problem"), not with a problem nobody has seen before.<br>corrects: the AI's proposal to store no summary and let the orchestrator retry later<br>led_to: #A5 |
| ☐ H4<br>🛠️ Correction | The AI always drafts and a human always checks; nothing is filtered out first. Accuracy should improve as reviewed incidents accumulate and become training labels.<br>corrects: the AI's proposal to call the summarizer only for incidents the orchestrator rates "known", and send "uncertain" and "new" ones straight to a person<br>led_to: #A5 |
| ☐ H5<br>🎯 Direction | Structured sources pass through as citations, for example "The high voltage for this power supply had a fault, see [link]", where the link leads to the details.<br>led_to: #A3 |
| ☐ H6<br>🎯 Direction | People write their summaries in the logbook, and the Orchestra links to them as the central piece of text (a `direct` link created by the aggregator). The viewer links to the logbook entry. A final check for personal data at the end has to be done by a human, following instructions.<br>led_to: #A5, #A6 |
| ☐ H7<br>💡 Origination | The data formats for citing structured sources are ours to design and belong to the sparsifier. After the AI argued that the summarizer needs only an interface, Salvatore agreed that only a protocol has to be defined now.<br>led_to: #A2 |
| ☐ H8<br>🎯 Direction | AI drafts are stored separately and never overwritten, but are hidden in the monitoring until a person asks for them.<br>led_to: #A5 |
| ☐ H9<br>🛡 Constraint | Evaluation is deferred: Salvatore asked for a draft first. The concern is model collapse from summarizing text that a model generated.<br>led_to: #A11, #A13 |
| ☐ H10<br>🎯 Direction | Prompt versioning is critical for replays. |
| ☐ H11<br>🛠️ Correction | `which_parts` stays in the summarizer: it gives span ranges pointing into the summarizer's output, so in the project's naming this span extraction is part of the summarizer. Only its protocol is needed now.<br>corrects: the AI's proposal to move `which_parts` out to the anonymizer stage as a pass-2 task<br>led_to: #A12 |
| ☐ H12<br>🎯 Direction | Local GPU resources may also be found, so run the same model twice, on CPU and on GPU. A draft within 10 minutes is fine. |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | The summarizer shares the anonymizer's pass-2 setup: the llama.cpp server sidecar, the `openai_compatible` backend, the internal-only compose network, and by default the same weights with a different prompt. "Must also summarize well" is added as a criterion for the pass-2 vote. The summarizer refuses non-local endpoints, as the anonymizer does.<br>depends_on: #H1, #H2 |
| ☐ A2 | Input changes from `list[Anonymized]` to `list[utils.Entry]`. A `Describer` protocol in `utils`, with a registry keyed by `source/type`, turns any entry into one line. Each producer registers its own describers. A generic fallback means a missing describer never blocks a summary.<br>depends_on: #H7 |
| ☐ A3 | Code numbers the inputs `[S1]…[Sn]`. The model returns only JSON, `[{sentence, cites}]`, and code assembles the text and maps each ID to an entry. Code rejects the draft if the JSON does not parse, a sentence has no citation, or an ID is not one of the inputs. There is no retry. The model never writes links.<br>depends_on: #H5 |
| ☐ A4 | A summary is stored as an `Entry` with `record_class=HI`, `kind=report`, `type=summary/<purpose>`, `review_status=proposed`, `producer=summarizer:<model>` and `producer_version=<purpose>/v<n>`. Each citation becomes a `direct` link with status `proposed`. |
| ☐ A5 | A shifter accepts a draft (`confirmed`), corrects it or rejects it. A corrected or rejected draft is kept, and the shifter's logbook summary is linked to it as its replacement. Each pair of AI draft and final summary, with its inputs, model and prompt, is one training example. Any failure marks the incident as needing a human summary.<br>depends_on: #H3, #H4, #H8 |
| ☐ A6 | The review screen highlights every span pass 2 marked as uncertain. Confirming a summary requires ticking "no personal data remains". Salvatore chose this option over instructions alone.<br>depends_on: #H6 |
| ☐ A7 | One input check stays in code: if the inputs do not fit the model's context window with room for the reply, the model is not called and the incident goes to a shifter. This is because llama.cpp can otherwise cut the input silently.<br>depends_on: #H1 |
| ☐ A8 | Triggers: the orchestrator closing an incident, or a shifter clicking "draft summary". Inputs: exactly the entries linked to the incident by `direct` links with status `proposed` or `confirmed`, ordered by `t_start`. The summarizer does not search. |
| ☐ A9 | Every draft goes through anonymizer passes 1 and 2 before it is stored, because a model can invent a name or expand initials. |
| ☐ A10 | Prompts are files, `summarizer/prompts/<purpose>/v<n>.md`. A version is never changed once it has produced a stored summary.<br>depends_on: #H10 |
| ☐ A11 | Proposed in the design doc, not discussed: the summarizer never takes its own past summaries as input, as a guard against model collapse.<br>depends_on: #H9<br>Never discussed |
| ☐ A12 | The AI's reading of #H11, not confirmed: `which_parts(summary) -> list[PartSpan]`, where each span is a character range in `Summary.text` with a part and a role (filed, mentioned, affected, suspected, cause).<br>depends_on: #H11<br>Never discussed |
| ☐ A13 | Listed as open in the design doc: whether a draft accepted unchanged counts as a full training label, or a weaker one because it may be a rubber stamp.<br>depends_on: #H9<br>Never discussed |

<details><summary>Minor details (8)</summary>

- M1 AI: the `grill-me` skill can only be started by the user, so the review ran with the `grilling` skill instead.
- M2 AI: the skeleton's input type `list[Anonymized]` is what raised the question in #H2: the rule "raw text never reaches a hosted model" did not technically cover anonymized text.
- M3 AI: `utils.Entry` already had `review_status` (proposed, confirmed, corrected, rejected) and `direct`/`indirect` links with statuses, so #A4 and #A5 needed no new fields.
- M4 AI: no elog adapter exists yet, only `control_archive` and `dqm_archive`; the path for human summaries depends on it.
- M5 AI: estimated 20–60 s per draft for a quantized 7–8B model on CPU with under 1k tokens in and about 150 out. This was not measured.
- M6 AI: the sparsifier skeleton already produces `Entry` objects with `raw_ref`, which is why the summarizer needs only the `Describer` protocol (#A2).
- M7 Asked for a draft of the design doc before evaluation was settled.
- M8 AI: `graphify` is not installed in the shell the assistant used, so the graph was not rebuilt and the graph report linked below must be generated on Salvatore's machine.

</details>

## Open questions
- **Evaluation and model collapse:**
  - whether synthetic `example-device` incidents may be used for testing, or only real anonymized logbooks
  - the pass bar
  - how labels are weighted (#A13)
  - the "never its own output" rule (#A11)
- **Slide decks:** their own brainstorming and planning documents.
- **`daily_summary`** and summaries at the end of a shift.
- **Sparsifier formats** and its describers.
- **Elog adapter.**
- **`which_parts` implementation:** confirm #A12 first.
- **The pass-2 model vote,** which now decides the summarizer's model too (#A1).
- **Build not started:** `summarizer` (protocols, `Summary.to_entry`, prompts) and `utils` (`Describer`, registry).

<details><summary>Links and evidence</summary>

- H1–H12, A1–A13 → [design-docs/2026-11-30-summarizer-design.md](../design-docs/2026-11-30-summarizer-design.md)
- A1 → [design-docs/2026-11-20-anonymizer-design.md](../design-docs/2026-11-20-anonymizer-design.md), option A; orchestrator `orchestrator/llm_config.py`
- M2 → summarizer `summarizer/__init__.py` (skeleton, branch `prototype/synthetic-record`)
- M3, A4 → utils `utils/entry.py`
- M4 → example-device `adapters/`
- M6 → sparsifier `sparsifier/__init__.py`
- H2 → `operations-orchestra/CLAUDE.md`, section "Personal data: hard rules"
- graph → [2026-11-30-graph-report.md](2026-11-30-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-11-30-summarizer-design |
| member | salvatore |
| product | summarizer, utils (design only; branch prototype/synthetic-record) |
| product_type | design |
| span | 2026-11-30 |
| approval | individual |
</details>
