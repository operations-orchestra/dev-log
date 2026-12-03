# Anonymizer: LLM span-finder probe

*2026-12-03. [Dev plan](dev-plan.md) step 22 (Q54, Q55); [design](../design-docs/2026-12-03-anonymizer-llm-hint-referee.md#the-llm-span-finder-l7), L7. Synthetic data only.*

## What was run

`python -m anonymizer.probe --finder` (anonymizer step 22) asks each **span finder** for the people in every text of the tracked probe set `anonymizer/tests/fixtures/span_probe.example.yaml`, applies the filters every finder gets in the pipeline (jargon list, Q39; digit and detector-name filter, step 21), and scores the spans it keeps.

- **Probe set:** 60 invented texts as Pass 2 reads them (Pass 1's output, with role tokens such as `[Shift leader]`), 30 in a `tune` half and 30 in a `held-out` half. Person groups: lone family names (`Smith`, `Doe`, …), off-shift logins (`lyu`, `jdoe2`, …), nicknames (`Mo`, `Bea`, …), bare field values (`Smith`, `Okonkwo, Brennan`), lower-case names, non-English names (`Jürgen Weiß`, `Nguyễn Văn An`, `Takahashi-san`). Word groups: run and fill numbers, channel and detector names, jargon, product and software names (`Mark 1`, `Grafana`, `Firefox`). 45 person occurrences and 45 word stretches are labelled.
- **Scores:** a person is **caught** when a kept span touches it; a word is **kept** when no kept span touches it; **other** counts kept spans that touch no labelled stretch; **not in text** counts names the finder gave that the text does not hold.
- **Finders:** `SpacyModel` with `en_core_web_trf` (the `trf` setup's finder) and `en_core_web_sm`, and Qwen3-8B through the probe client `LlamaFinder`: the prompt and grammar of the [design](../design-docs/2026-12-03-anonymizer-llm-hint-referee.md#the-llm-span-finder-l7), temperature 0, seed 0, thinking off. The prompt was written once and **not tuned**: before the run it was only smoke-tested on four sentences, and not changed after.
- **Where and on what:** as the [referee probe](2026-12-03-llm-probe.md): in the `operations-orchestra:latest` image, reaching `llama-server` on the host as `http://host.docker.internal:8080` (`--allow host.docker.internal`); the developer's laptop, Apple M5 Pro, 48 GB; the same Qwen3-8B Q4_K_M file and `llama.cpp` build 12418, flags `-c 4096 -np 1 --jinja --no-webui`, GPU `-ngl 99`, CPU `-ngl 0`. Times are wall-clock per record from the client in the container.

## Results

| Finder | People | Words | Other | Not in text | ms/record (median, max) |
|---|---|---|---|---|---|
| `en_core_web_sm` | 15/45 | 43/45 | 2 | – | 1.7, 3.2 |
| `en_core_web_trf` | **40/45** | 43/45 | 0 | – | 13, 26 |
| **Qwen3-8B, GPU** | 39/45 | **44/45** | 7 (6 inside role tokens) | 2 | 165, 351 |
| Qwen3-8B, CPU | 39/45 | 45/45 | 6 (5 inside role tokens) | 2 | 364, 1554 (first call; p90 553) |

Per group, people caught (words kept where the group has words):

| Group | `trf` | Qwen3-8B (GPU) |
|---|---|---|
| family-name (9 people) | 8/9 | **9/9** |
| login (6) | 3/6 | 4/6 |
| nickname (7) | 7/7 | 7/7 |
| field (7) | **7/7** | 5/7 |
| lowercase (6) | **6/6** | 4/6 |
| non-english (9) | 8/9 | **9/9** |
| run-number, detector, jargon (21 words) | 21/21 | 21/21 |
| product (1 person, 7 words) | 1/1, 6/7 | 1/1, 7/7 |
| **tune / held-out** | 19/22 / 21/23 | 21/22 / 18/23 |

### What each one missed

- **`trf`:** `Okonkwo` (family name), the logins `jdoe2`, `mkrause` and `tvarga`, and `Takahashi` in `Takahashi-san`. It touched two words: `elog` (in the `jdoe2` sentence) and `Grafana`.
- **Qwen3-8B:** the logins `jdoe2` and `rbhatt`, the bare field values `Doe` and `lyu`, and lower-case `marta` and `ingrid`. It returned those two as `Marta` and `Ingrid`, which the text does not hold, so they were dropped and leaked (see below). It touched one word on GPU (`elog`, in the `jdoe2` sentence).
- **Both:** only `jdoe2`. Qwen listed it, but it holds a digit, so the step 21 filter drops it from **every** finder. A login with a digit is never found by Pass 2 ([known limitations](../known-limitations.md)).
- **`en_core_web_sm`** misses most lone names, logins, nicknames, field values and lower-case names (15/45). It is not a candidate.

### What the numbers say

- **Qwen3-8B is not better than `trf` as a finder on this set:** 39/45 against 40/45 people, 44/45 against 43/45 words. They miss **different** people: Qwen catches the family names, logins and non-English names `trf` misses; `trf` catches the lower-case names and bare one-word field values Qwen misses. Together (a span from either) they would miss only `jdoe2`.
- **Two of Qwen's six misses are the contract, not the model.** It found `marta` and `ingrid` but wrote them capitalised. A case-insensitive second look for a name not found as written would catch both: 41/45, without any prompt change. That change is proposed for step 23 (*decision to confirm*); it was not made here, since both are in the held-out half.
- **Its other spans are almost all role tokens.** 6 of its 7 other spans on GPU are `[Shift leader]`, `DQM shifter` or `Technical shifter`. Pass 2 drops a span inside a Pass 1 token (Q38), so in the pipeline they cost nothing. The one real false positive is `per` in `per kowalski, keep the run`.
- **No word group is a problem for either:** run and fill numbers, channels, detector names and jargon were all kept. For Qwen, the jargon and digit filters dropped 4 spans (among them `Mark 1` and `jdoe2`). `Mark` the person, next to `Mark 1` the product, was caught by both.
- **Tune against held-out:** Qwen 21/22 on the tune half, 18/23 on the held-out half. The held-out half holds the hard cases (`rbhatt`, `Doe` alone, `marta`, `ingrid`), so with 30 texts per half the gap says more about the set than about over-fitting: nothing was tuned.
- **Repeatability:** a second GPU run gave the same spans on all 60 texts. The CPU run differed on one text (`jdoe2 reset the crate, see elog from [Shift leader].`: no spans on CPU).

### Time budget

- **Qwen3-8B costs about 0.17 s per string on the laptop's GPU and 0.36 s on its CPU** (median; p90 0.26 s and 0.55 s), against 13 ms for `trf`. A bare field value is cheaper (84 ms median on GPU).
- **Every string is sent:** the record's text and each string in `fields`, one call each (feature debt "Pass 2 is called once per string"). A record with a text and three string fields costs four calls: about 0.7 s on GPU and 1.5 s on CPU.
- **That fits** a shift log: even at one call per 0.4 s on CPU, a single server handles about 9,000 strings an hour. The design's own speed budget (design 2026-11-20, open question 3) is still not set, so this is measured, not checked against a target. The step 27 toy benchmark measures it per record.

## What it settles

- **Q55: Q47 stays dropped** (confirmed 2026-12-03, Q62). The expert list would only help with **family names of experts**, and Qwen3-8B caught every lone family name in a sentence (9/9, `trf` 8/9). Its misses are bare one-word field values and logins, which an expert list of family names would not fix. Revisit after step 27 if the toy benchmark shows leaks of lone family names.
- **An LLM call per record fits the time budget** on the laptop, GPU or CPU (above), with one call per string.
- **Step 23 goes ahead**, as the plan says, with two changes, confirmed on 2026-12-03 (Q63, Q64): a **case-insensitive second look** for a returned name not found as written, still whole word; and **a combined finder** (spans from both Qwen and `trf`) as a setup to measure in step 27, since they miss different people.

Settled: logins with a digit are left alone, since logins should never show up in an entry (Q65). Still open: a bigger probe set (60 texts, written for this step); production hardware.

## Reproduce

```bash
# host
llama-server -m ~/models/gguf/Qwen3-8B-Q4_K_M.gguf --host 127.0.0.1 --port 8080 -c 4096 -np 1 -ngl 99 --jinja --no-webui
# workspace root
docker run --rm --read-only --tmpfs /tmp -v "$PWD":/work:ro --entrypoint bash operations-orchestra:latest -c '
  source /opt/orchestra/shell-hook.sh
  export PYTHONPATH=/work/utils:/work/aggregator:/work/anonymizer:/work/example-device
  python -m anonymizer.probe --allow host.docker.internal --misses \
    --finder spacy:en_core_web_trf --finder spacy:en_core_web_sm \
    --finder llm:qwen3-8b=http://host.docker.internal:8080'
```

For the CPU figures, run a second server with `-ngl 0` on another port and pass it as another `--finder llm:…`.
