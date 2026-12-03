# Anonymizer Pass 2: a local LLM as the hint referee

*2026-12-03. Follows the walkthrough of the failing Pass 2 rows in `anonymizer/docs/slides.md` (dev-plan round 6, Q47–Q51). Status: design; step 19 of [the anonymizer dev plan](../anonymizer/dev-plan.md) is the first step.*

Related: [anonymizer design](2026-11-20-anonymizer-design.md) (option A) · [toy experiment with Pass 2](../anonymizer/2026-12-02-toy-experiment-pass2.md)

## Why

Pass 1 knows who a candidate is. When it can't tell whether a word is that person or an ordinary word, it hands the word to Pass 2 as a **hint**: `Will` or `Mark` at a sentence start, a nickname like `HB`, a lowercase `victor`. Deciding needs a reading of the sentence. `en_core_web_trf` only approximates that with entity and part-of-speech tags, and the walkthrough found where that stops working:

| Probe (synthetic, `trf`) | Result |
|---|---|
| `Will` at a sentence start, 7 positions, all meaning the person | Tagged `AUX` every time, the same as a true modal (`Will the crate come back?`). Q48 can only replace them all. |
| A lowercase single name that is also a noun (13 person, 12 word sentences) | PERSON or PROPN: 8/13 people caught, 0/12 words flagged. The 5 leaks (`victor checked the plots`, `grant will take the night shift`, `ping dean about HV`, `hunter reset the crate`, `handed over to grant at 15:00`) are tagged `NOUN`, like the words. No tag separates them. |
| `HB`, a nickname that is also detector jargon (9 person, 12 detector uses) | PERSON: 9/9 people, but 4/12 detector uses (Q51 chose jargon wins instead). |
| `en_core_web_sm` on the same sets | Weaker everywhere (1/13 lowercase people, 0/9 `HB`). |

`trf` stays good at what it does well: it finds names **nobody declared** (`Smith`, `Kari`, `Ola`; Q47).

## Goal: plug and play

Pass 2 is made of **pluggable parts**, each chosen by a setting, so a collaboration can use whatever tools it has:

| Part | Job | Backends |
|---|---|---|
| **Span finder** (`SpanModel`, exists) | Find names Pass 1 doesn't know | `SpacyModel` (`en_core_web_sm`, `en_core_web_trf`), later an LLM, `StubModel` for tests |
| **Hint referee** (new) | For each Pass 1 hint, decide whether it's the candidate person or a word | spaCy tags (Q48's rule, and PERSON or PROPN for lowercase), a local LLM, a fixed policy (always replace / never replace) |

- **Nothing is scrapped:** the `trf` route (span finder plus tag-based referee) stays a complete, supported setup.
- **Every backend obeys the hard rule:** raw text goes only to a model on this machine or the experiment's network. An LLM backend is reached through `check_endpoint()`.
- **A failure holds the record back** (Q16), whichever part fails.

## The LLM referee

- **Runtime:** **option A** of the design vote, a `llama.cpp` server (`llama-server`) with an OpenAI-compatible API, serving a small instruct model in GGUF format. On the developer's laptop it runs on the host. In production it's a sidecar inside the experiment's network.
- **One narrow question per hint**, naming the candidate. The model never searches free text and can't invent spans. It only labels a span Pass 1 already found:

  > Sentence: "victor checked the plots". Is "victor" here the person Victor Knuteson, or an ordinary word? Answer `person` or `word`.

- **Deterministic:** temperature 0 and a constrained answer (JSON schema or grammar), so a run can be repeated and audited.
- **Cost:** only records with hints are sent, a small fraction, so a few hundred milliseconds or even seconds per call on CPU fit the budget that ruled out an LLM over every record.

## The LLM span finder (L7)

*Added 2026-12-03 with dev-plan step 22; probed in [the finder probe](../anonymizer/2026-12-03-llm-finder-probe.md). The contract is `anonymizer/finder.py`; step 23 builds `LlamaSpanModel` on it.*

- **Input:** Pass 1's rewritten text only (Q22, Q54), one call per string Pass 2 reads: the record's text and each string value in `fields`. Names Pass 1 knew are already role tokens (`[Shift leader]`). Every record is sent, not only records with hints, since a name Pass 1 does not know leaves no hint.
- **Same runtime as the referee:** `llama-server`, reached through `check_endpoint()`, temperature 0, a fixed seed, Qwen3's thinking turned off through the chat template.
- **The prompt** (system message, then `Entry:` and the text as the user message):

  > You read one entry from the shift log of a particle-physics experiment. Names already known have been replaced by role tokens in square brackets, such as [Shift leader]; leave those alone. List every other reference to a person: full names, given or family names alone, nicknames, logins and initials, exactly as written in the entry. Do not list detector, channel or subsystem names, run or fill numbers, jargon, abbreviations, product or software names, or ordinary words. Answer with a JSON list of strings, [] if there is none.

- **A grammar-constrained answer:** a JSON list of strings of 1 to 48 characters, with no quote, backslash or control character inside, so the answer always parses (`FINDER_GRAMMAR`). Any other answer, or a failed call, holds the record back (Q16).
- **The model gives names, never offsets.** The code finds each name **whole word, as written** (case included) in the text it sent, at every occurrence (`locate_names`). A name inside a longer returned name is one span. So the model cannot point at the wrong place, and a name it repeats is replaced everywhere.
- **A name the text does not hold** (the model invented it, or changed its spelling or case) is **dropped and counted**: there is nothing to replace, so nothing of it can leak, and holding the record back would make a harmless slip cost a record. The probe found one real cost: Qwen3-8B returned lower-case `marta` and `ingrid` capitalised, so they were dropped and leaked. **Decided (Q63):** step 23 adds a case-insensitive second look, still whole word, before such a name is dropped. A combined finder (spans from Qwen3-8B and `trf`, which miss different people) becomes a setup too (Q64).
- **The pipeline's filters apply**, as to every finder: the jargon list (Q39) and the digit and detector-name filter (step 21); spans inside a Pass 1 token are dropped and spans across one are clipped (Q38).

## Decisions (2026-12-03)

| # | Topic | Decision |
|---|---|---|
| L1 | Where an LLM goes first | A **hint referee**, not a replacement for the span finder. `trf` keeps finding undeclared names. |
| L2 | Runtime | **Option A:** `llama.cpp` `llama-server`, OpenAI-compatible, local or private-network only. |
| L3 | `trf` | Kept as a full, supported option. Pass 2's parts are plug and play. |
| L4 | Lowercase single names (`the victor` against `asked victor`) | **Decided (2026-12-03, after the [probe](../anonymizer/2026-12-03-llm-probe.md)):** the LLM referee, **Qwen3-8B** (Q4_K_M), decides lowercase hints; `trf`'s PERSON-or-PROPN rule is the fallback setup. In the probe Qwen3-8B caught 13/13 lowercase people and kept 9/12 words; `trf` caught 6/13 and kept 12/12. |
| L5 | First step | A **probe** of local LLMs against the tag rules on a labelled synthetic set, as a planned dev-plan step (19), before any referee is built. |
| L6 | `HB` and other nicknames that are jargon | **Decided (2026-12-03): the LLM referee decides them; they are no longer left as jargon.** Supersedes Q51's "jargon wins": a listed nickname or alias that is in `jargon.txt` is matched again and becomes a hint, and the referee decides person or detector from the sentence. In the probe Qwen3-8B got `HB` right in 21/21 sentences (9 people, 12 detector uses). The `trf` setup's handling of such a hint is not tuned (Q58). |
| L7 | Qwen3-8B as the Pass 2 baseline | **Decided (2026-12-03, [dev-plan Q53–Q54](../anonymizer/dev-plan.md)):** Qwen3-8B does **both** parts, the span finder and the referee. Supersedes L1. The LLM span finder is probed first (step 22): it reads only Pass 1's rewritten text (Q22), never the raw record, returns names as written and the code finds them; since Pass 1's output of every record is then sent to the LLM, the probe measures the time per record. `trf` with the tag referee (Q48) stays as the non-LLM benchmark setup (L3), with `en_core_web_trf` the default spaCy model. |

## Open questions (after the probe)

The [probe](../anonymizer/2026-12-03-llm-probe.md) (step 19) answers some of them; the answers are marked.


- Which model and size: is accuracy against speed good enough on CPU, or is a GPU needed? **Probe:** Qwen3-8B Q4_K_M, the only one clearly better than the tags (35/35 people, 21/31 words); Gemma 3 4B is weaker, Llama 3.2 3B misses 20 of 35 people. On the laptop, 0.1 s per hint on GPU and 0.5 s on CPU, which fits since only records with hints are sent. Production hardware not measured.
- Does Q48 (replace a hint unless it's a main verb) stay as the tag-based referee's rule, and what does the LLM referee do on an unclear answer: replace or keep? **Probe:** with the grammar the answer is always `person` or `word`; a failed call raises and the record is held back (Q16). The LLM does no better than Q48 on sentence-start `Will`/`Mark` (6/6 read as the person) but gets `HB` right in 21/21, so Q48's future is still open. **Decided (Q56):** Q48 stays as the tag referee's rule in the `trf` setup; the LLM referee decides every hint in the `qwen` setup.
- Should the LLM also become a span finder, or share its server with the summarizer? **Decided (L7):** it becomes the span finder too, after a probe. **Finder probe (step 22):** on 60 synthetic texts Qwen3-8B caught 39/45 people and kept 44/45 words, against 40/45 and 43/45 for `trf`, at 165 ms per record on GPU and 364 ms on CPU (13 ms for `trf`); they miss different people, and together miss one. Sharing the server with the summarizer is still open.
- The Pass 1 bugs left from the walkthrough: `Mark 1 prototype` (a common-word name before a number) and the second `Victor` (the winner, or the person?). **Decided (Q60):** fixed in dev-plan step 24.
- How the gate's container (`--network none`) and the toy experiment reach a server on the host, e.g. `host.docker.internal` on the `check_endpoint` allowlist. **Probe:** done that way, the host given with `--allow host.docker.internal`; the gate keeps `--network none`.
