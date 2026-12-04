# Anonymizer: every setup, measured from scratch

*2026-12-03. [Dev plan](dev-plan.md) step 27 (Q67). Synthetic data only. Replaces the toy-only benchmark and the slides' hand-judged re-scoring (`docs/rescore_examples.py`).*

## What was run

`python -m anonymizer.bench` (anonymizer step 27) runs every input end to end, Pass 1 then Pass 2, through five setups:

| Setup | Span finder | Hint referee |
|---|---|---|
| `pass1` | none | none: every hint left (the fixed `word` policy) |
| `trf` | spaCy `en_core_web_trf` | spaCy tags (Q48) |
| `qwen` | Qwen3-8B (`LlamaSpanModel`) | Qwen3-8B (`LlamaReferee`) |
| `combined` | `trf` and Qwen3-8B together | Qwen3-8B |
| `combined-tags` | `trf` and Qwen3-8B together | spaCy tags |

The input sets:

| Set | Inputs | Context | What is scored |
|---|--:|---|---|
| **tests** | 306 | Every distinct text the anonymizer's test suite runs through Pass 1 (`bench collect`: a pytest plugin records each text with the people, roles and word list its test gives). `test_bench.py` is left out: it runs the other sets. | 94 texts have the output their test pins (rows); the rest only time, hints and calls. |
| **slides** | 64 | Every example row of `docs/slides.md` (slides 1–10 and *Known failures*) in its slide's context; the 5 author and broken-Pass-2 rows are structural and not run. Each text now has its **right output written down** (`bench_slides.py`). | rows right |
| **hint** | 182 | The hint probe set, each sentence with its candidate alone on shift as Shift leader and the tracked word lists, so Pass 1 makes the hint (`HB` becomes the candidate's nickname). 3 ambiguous entries are run but not scored. | people caught, words kept, extra replacements, rows |
| **span** | 60 | The span probe set, nobody on shift (its people are the ones Pass 1 cannot know). | people caught, words kept, extra, rows |
| **toy** | 392 | The `small` toy set (`orchestra synth --preset small`), each record whole against its shift list, scored by the generator's marks per string (text and fields). | audit recall and over-redaction (as `audit.score`, over every record), rows |

A **row is right** when every output matches its expected output (where pinned), every target is right, nothing outside the targets is replaced, and, for the toy set, every mark is covered and nothing else replaced. A held-back input is never right.

**Where and on what:** in the `operations-orchestra:latest` image, reaching `llama-server` on the host as `http://host.docker.internal:8080`; the developer's laptop (Apple M5 Pro), Qwen3-8B Q4_K_M on the GPU, `-np 1`, as in the [probes](2026-12-03-llm-probe.md). The setups use their production settings: a 10 s request timeout with one retry, and a 30 s deadline per Pass 2 call.

**Two runs.** The scores below are from the **final run**, made with the final code. A first run, made before two harness fixes that touch only the probe sets (see *Harness notes*), gave the same scores on the tests, slides and toy sets except for held-back inputs. The first run took 16 minutes on a quiet laptop. The final run took 43 minutes, with the laptop busy with other work (load average 11–13). So **times are from the first run**, and held-back counts are given for both runs.

## Results

### Toy set (392 records, 444 marked occurrences)

| Setup | Recall | Over-redaction | Rows right | Held back | ms/record median (mean) |
|---|--:|--:|--:|--:|--:|
| `pass1` | 0.833 (370/444) | 0.000 (0/365) | 326/392 | 0 | 1 (1) |
| `trf` | 0.993 (441/444) | **0.000** (0/436) | **389/392** | 0 | **19** (25) |
| `qwen` | 0.982 (434/442) | 0.018 (8/437) | 375/392 | 1 | 190 (341) |
| `combined` | **1.000** (439/439) | 0.018 (8/442) | 382/392 | 2 | 215 (374) |
| `combined-tags` | **1.000** (444/444) | 0.018 (8/447) | 383/392 | 1 | 207 (325) |

- A held-back record is not scored for recall: its marks are not counted (it never reaches the Record). Rows count it as wrong.
- `trf` misses `Mo` twice and the login `lyu` once. Qwen3-8B misses `Helen` twice, `Mo`, and four names in field values (`Doe`, `Mark`, `mellis`, `Solberg`); with both finders nothing is missed.
- **All 8 wrong replacements come from the Qwen3-8B finder**, so all three setups that use it have them: `cc` before an e-mail token 5 times (Pass 1 has already written `cc [email]`, and Qwen reads `cc` as a name), the role phrase `HCAL DOC` written in the raw text twice, and `call` once. `trf` replaced nothing wrongly.
- The toy set gives almost no hints (0.02 per record): its templates hardly use names that are also words. It measures the finder, not the referee.

### Slides (64 rows with right outputs)

| Setup | Rows right | Wrong rows |
|---|--:|---|
| `pass1` | 43/64 | the 21 rows left to Pass 2 (off-shift people, sentence-start hints, lone family names, …) |
| `trf` | **62/64** | `jd` over-redacted (7.1), the typo `Mxhxmmxd` left (7.3) |
| `qwen` | 55/64 | `Mark the run bad` (2.2, 3.2), `Jane Doe paged nobody.` leaked (2.6), `Straße` (3.3), 7.1 (`yu`, `MO`, `jd`, `JDK`), 7.3 (`Hadxyd`, `Mxhxmmxd` left), `the turner` (9.4), `the victor` and `Case A` (K.2, K.3) |
| `combined` | 55/64 | as `qwen` but 2.6 (the leak is covered by `trf`); 3.5 held back in the final run (56/64 in the first) |
| `combined-tags` | 58/64 | `Straße`, 7.1, 7.3, `the turner`, `Case A` (K.2, K.3): the Qwen finder's false positives; the tag referee keeps the verbs |

Per slide, rows right:

| Slide | `pass1` | `trf` | `qwen` | `combined` | `combined-tags` |
|---|:-:|:-:|:-:|:-:|:-:|
| 1 · Whole pipeline | 3/6 | 6/6 | 6/6 | 6/6 | 6/6 |
| 2 · Whole pipeline | 4/5 | 5/5 | 3/5 | 4/5 | 5/5 |
| 3 · Writing the tokens | 5/6 | 6/6 | 4/6 | 3/6 | 5/6 |
| 4 · Writing the tokens | 5/5 | 5/5 | 5/5 | 5/5 | 5/5 |
| 5 · Pass 2 finds names | 0/5 | 5/5 | 5/5 | 5/5 | 5/5 |
| 6 · Finding names | 7/7 | 7/7 | 7/7 | 7/7 | 7/7 |
| 7 · Finding names | 6/7 | 5/7 | 5/7 | 5/7 | 5/7 |
| 8 · Names that are words | 3/7 | 7/7 | 7/7 | 7/7 | 7/7 |
| 9 · Jargon, e-mails, overlaps | 6/8 | 8/8 | 7/8 | 7/8 | 7/8 |
| 10 · Shared names | 4/4 | 4/4 | 4/4 | 4/4 | 4/4 |
| Known failures | 0/4 | 4/4 | 2/4 | 2/4 | 2/4 |
| **Total** | **43/64** | **62/64** | **55/64** | **55/64** | **58/64** |

### Hint probe set (182 hints: 90 people, 89 words)

| Setup | People caught | Words kept | Extra | Rows right | Referee calls/hint | Held back |
|---|--:|--:|--:|--:|--:|--:|
| `pass1` | 5/90 | 89/89 | 1 | 94/179 | – | 0 |
| `trf` | 77/90 | 56/89 | 7 | 127/179 | 0.73 | 0 |
| `qwen` | **89/90** | **70/89** | 12 | **148/179** | 0.66 | 0 |
| `combined` | 87/88 | **70/89** | 13 | 145/179 | 0.61 | 2 |
| `combined-tags` | 88/90 | 54/89 | 13 | 130/179 | 0.61 | 0 |

Per group, people caught · words kept:

| Group | `trf` | `qwen` | `combined` | `combined-tags` |
|---|:-:|:-:|:-:|:-:|
| lowercase | 18/26 · 24/24 | 25/26 · 19/24 | 24/25 · 19/24 | 24/26 · 23/24 |
| `HB` | 19/19 · **0/23** | 19/19 · 23/23 | 18/18 · 23/23 | 19/19 · **0/23** |
| `Will`, `Mark`, `Turner` | 22/22 · 6/14 | 22/22 · 1/14 | 22/22 · 1/14 | 22/22 · 6/14 |
| name-word | 6/8 · 6/8 | 8/8 · 8/8 | 8/8 · 8/8 | 8/8 · 6/8 |
| lower-case `will`/`mark` | 4/6 · 8/8 | 6/6 · 8/8 | 6/6 · 8/8 | 6/6 · 8/8 |
| next to a name | 5/6 · 6/6 | 6/6 · 6/6 | 6/6 · 6/6 | 6/6 · 6/6 |
| *tune half, rows* | 59/91 | 73/91 | 72/91 | 61/91 |
| *held-out half, rows* | 68/88 | 75/88 | 73/88 | 69/88 |
| two Victors | 3/3 · 2/2 | 3/3 · 1/2 | 3/3 · 1/2 | 3/3 · 1/2 |

- Here the whole setup decides, not the referee alone: a finder span over the hint settles it without a referee call. The numbers agree with the [referee probe](2026-12-03-llm-probe.md#step-25-the-grown-probe-set) (Qwen 88/90 and 66/89, tags 77/90 and 52/89 alone).
- **The Qwen referee is the better referee** (people and words), mainly on `HB` the detector (23/23 against 0/23). **The tag referee keeps `Will` and `Mark` used as words more often** (6/14 against 1/14).
- *Extra* counts other stretches replaced in the probe sentences: for the LLM finder mostly words next to the hint (`the expert`, `ieta`, `per`). The names put back for role tokens are not counted (see *Harness notes*).
- Both halves of the probe set tell the same story; the prompts were not tuned on either.
- `pass1` makes its hint for every entry except three kinds Pass 1 decides alone: `pat` (a short lower-case name, left), `Turner` (not in the word lists, replaced), `Mark` before a number (a word, Q60 b).

### Span probe set (60 texts: 45 people, 45 words)

| Setup | People caught | Words kept | Extra | Rows right |
|---|--:|--:|--:|--:|
| `pass1` | 0/45 | 45/45 | 0 | 19/60 |
| `trf` | 40/45 | 43/45 | **0** | **54/60** |
| `qwen` | 41/45 | **44/45** | 1 | 55/60 |
| `combined` | **44/45** | 43/45 | 1 | **57/60** |
| `combined-tags` | 44/45 | 41/43 | 1 | 56/60 (one text held back) |

As in the [finder probe](2026-12-03-llm-finder-probe.md), now with the case-insensitive second look (step 23): Qwen3-8B 41/45 (39 before). Together the finders miss only `jdoe2` (the digit filter, Q65). The one extra replacement is Qwen's (`per`).

### Test-suite texts (306)

The texts carry no labels. 94 have the output their own test pins, but those pins are the output of the test's own setup, mostly Pass 1 alone. So a Pass 2 setup that misses a pin has usually *caught* something Pass 1 left (`Ask Smith` → `Ask [person]`). The set gives:

- **A Pass 1 regression check:** `pass1` matches all 76 pins of tests that run Pass 1 alone (34 through the facade with the stub finder, 42 through `match` + `pass1`).
- **How often Pass 2 changes Pass 1's output:** `trf` 83 texts, `qwen` 94, `combined` 98, `combined-tags` 95 of 306.
- **Load and time**, below. One test text was held back (`combined`, final run).

### Hints, referee calls and time

| Set | Hints per text | Referee calls per text: `trf` / `qwen` / `combined` / `combined-tags` |
|---|--:|---|
| tests | 0.31 | 0.19 / 0.16 / 0.15 / 0.15 |
| slides | 0.44 | 0.28 / 0.23 / 0.22 / 0.22 |
| hint | 0.96 | 0.70 / 0.63 / 0.59 / 0.59 |
| toy | 0.02 | 0.00 / 0.01 / 0.00 / 0.00 |

Time per input, median (mean), first run:

| Set | `pass1` | `trf` | `qwen` | `combined` | `combined-tags` |
|---|--:|--:|--:|--:|--:|
| tests | 0 (1) | 15 (18) | 111 (150) | 131 (165) | 124 (183) |
| slides | 1 (1) | 18 (46) | 234 (597) | 239 (302) | 235 (443) |
| hint | 0 (0) | 22 (25) | 180 (295) | 192 (250) | 134 (248) |
| span | 0 (0) | 13 (17) | 172 (173) | 175 (180) | 176 (177) |
| toy (per record: text and fields) | 1 (1) | 19 (25) | 190 (341) | 215 (374) | 207 (325) |

**Stalls and held-back inputs.** Each run had about 15 inputs that took 10 s: the request timed out and the retry answered. They were all short texts, so the server stalled; it was not writing a long answer. The stalls make the Qwen setups' mean about twice their median. `trf` never stalled.

| | First run (quiet laptop) | Final run (busy laptop) |
|---|--:|--:|
| Inputs through an LLM setup | 3,012 | 3,012 |
| Held back | 2 (both after two timeouts) | 9 (2 after timeouts, 7 failing fast, in 11 ms to 1.3 s) |
| Held back by setup | `combined` 1, `combined-tags` 1 | `qwen` 1, `combined` 6, `combined-tags` 2 |

The fast failures were not reproduced: the same inputs ran 160 times without one. The bench kept only the exception type, so their cause is unknown. The bench now keeps the `Pass2Unavailable` message and the type of each cause below it, so the next run will show it. Either way, they are server-side failures (`-np 1`, one slot, on a laptop shared with other work), not wrong answers.

- Lower-case `will`/`mark` calls: the toy templates have almost none, so the referee load on real shift-log text is still unknown. On the slides and test texts, one text in four or five makes a referee call.

## What the numbers say

1. **No setup wins everywhere.** On the toy set, the closest to real records, both combined setups reach recall 1.000; `trf` is close at 0.993 with no over-redaction and about a tenth of the time. On the slides `trf` gets the most rows right (62/64), on the span probe `combined` (57/60), on the hint probe `qwen` (148/179).
2. **The Qwen finder adds recall and over-redaction together.** Over `trf` it catches the names `trf` misses (`Mo`, `lyu`, `Okonkwo`, `mkrause`), and it is behind all of the combined setups' wrong replacements: `cc` before an e-mail token, role phrases, `Straße`, `Case A`, short lower-case words (`yu`, `MO`, `JDK`).
3. **The referee choice is a trade-off on words.** The Qwen referee gets `HB` the detector right and lower-case names; the tags keep `Will`/`Mark` used as words more often. `combined-tags` beats `combined` on the slides (58 against 55) through `Mark the run bad` (2.2, 3.2) and one held-back row.
4. **The slides alone were misleading** (Q67), as expected: they favour the tag referee and `trf`, while the hint probe and the toy set favour Qwen as referee and the combined finder.
5. **Held back is rare but not zero** with Qwen3-8B: 2 and 9 of 3,012 LLM-setup inputs in the two runs, from server stalls and fast server failures, not from slow answers. One shared `-np 1` server on a busy laptop is the worst case; the experiment's server is another matter, still to be measured.

## Proposed targets (Q42, Q61)

**Agreed on 4 December 2026** as proposed below. They are still to be checked against an audit of real records (Q61): the toy set is template text, so the numbers in the third column are starting points, not findings:

| Number | Proposed target | Toy set today (best setup) | Why |
|---|---|---|---|
| **Audit recall** (go/no-go, Q18) | **≥ 0.99**, and a sample big enough to show it: about **400 marked occurrences** | 1.000 (combined), 0.993 (`trf`) | A leak is the costly error. A 200-record sample holds about 170 marked occurrences. Even with no miss, its 95 % lower bound (Wilson) is only 0.978, and one miss drops it to 0.968. With about 400 occurrences and at most one miss, the lower bound is about 0.986, close to the target. |
| **Over-redaction** (reported, Q18) | **≤ 0.03** | 0.000 (`trf`), 0.018 (Qwen finder) | Over-redaction costs readability, not privacy; 3 % keeps the Record readable and leaves room for the LLM finder. |
| **Held back** | **≤ 0.5 %** of records, every one retried | 0–0.5 % per LLM setup (first run 0–0.3 %, final run up to 0.5 % for `combined` on the toy set) | A held-back record is lost until it is retried. |
| **Time per record** | **≤ 1 s** median on the experiment's server | 0.02 s (`trf`), 0.2 s (Qwen, laptop GPU) | Fits a shift log's rate with a wide margin. |

Recommended next measurement: the audit of real records (Q61) with the two strongest candidates, `trf` and `combined-tags`, before any prompt tuning (Qwen's `cc` reading is the first candidate for tuning on the `tune` half).

## Harness notes

Found and fixed while measuring, before the final run:

- **Role tokens in the probe sentences.** The probe sets are written as Pass 1's output, with tokens such as `[DQM shifter]`. Passed as raw text, those tokens were not Pass 1's, so Pass 2's clipping (Q38) did not protect them, and the Qwen finder's spans inside them counted as extra replacements: 14 per Qwen setup in the first run, and rows lost (Qwen's next-to-name 7/12). The bench now puts back a name for each token, an invented person on shift with that role, so Pass 1 writes the token again. Those names are neither scored nor counted as extra. This changed only the hint and span sets.
- **The test-suite capture** leaves out `test_bench.py`, which runs the slides and probe sets itself.
- **The miss listing** no longer lists every replacement of an input without marks as "wrongly replaced". The scores were not affected.

## Reproduce

```bash
# workspace root, image built from example-device/pixi.lock; llama-server with Qwen3-8B on the host
docker run --rm --read-only --tmpfs /tmp -v "$PWD":/work:ro -v "$OUT":/out \
  --entrypoint bash operations-orchestra:latest -c '
    source /opt/orchestra/shell-hook.sh
    export PYTHONPATH=/work/utils:/work/aggregator:/work/anonymizer:/work/summarizer:/work/sparsifier:/work/orchestrator:/work/example-device
    F=/work/anonymizer/tests/fixtures
    cd /work/example-device && orchestra synth --preset small --out /out/toy-small --people $F/people.example.yaml --overlay $F/people.overlay.example.yaml
    cd /work/anonymizer && python -m anonymizer.bench collect /out/capture.jsonl
    python -m anonymizer.bench run --tests /out/capture.jsonl --slides --hint --span --toy /out/toy-small \
      --llm-url http://host.docker.internal:8080 --allow host.docker.internal --json /out/bench.json --misses'
```

`--setup` picks setups (default all five); `--limit N` takes the first N inputs of each set for a quick look. Every output of every setup is in the JSON file, next to its input and expected output.
