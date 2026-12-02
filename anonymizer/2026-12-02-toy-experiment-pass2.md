# Anonymizer: toy experiment with Pass 2 (step 17)

*2026-12-02. [Dev plan](dev-plan.md), step 17. Synthetic data only: the six invented people of `anonymizer/tests/fixtures/people.example.yaml` and its overlay, and random phone numbers. Follows the [Pass 1 toy experiment](2026-12-02-toy-experiment.md) of step 11. Pass 2 is spaCy named-entity recognition (option D, Q32), combined with Pass 1 as in step 16.*

## How it was run

In the `operations-orchestra:latest` image, network off, writing only to a scratch folder:

```bash
F=../anonymizer/tests/fixtures
orchestra synth --preset tiny --out OUT --people $F/people.example.yaml --overlay $F/people.overlay.example.yaml
python -m anonymizer.toy OUT --people $F/people.example.yaml --overlay $F/people.overlay.example.yaml --model en_core_web_sm
```

The same with `--preset small`, and with `--model stub` for Pass 1 alone. New since step 11:

- **The generator inserts phone numbers** (step 17, box 1): about 15 % of records give one, as `+41 22 …`, `+41 (0)22 …`, `+4122…`, `0041 22 …`, `+33 4 50 …`, `022 …`, `076/….….…`, or a 5-digit extension after `ext`, `tel.`, `phone:`, `call`, `mobile` or `Tel`. The digits are random. Each is an audit mark like a name. Phones use their own random stream, so a seed inserts the same names as without them.
- **`anonymizer.toy` takes the model** (`--model`, default `en_core_web_sm`, `stub` for Pass 1 alone), and its report runs Pass 1 alone next to both passes, listing what the model caught that Pass 1 missed and the false positives only the model made.
- The directory has six people since step 13 (one on-call expert), so the rota and the stub numbers differ from step 11's.

`en_core_web_trf` is not in the default image (Q40): it was run with its packages installed in a scratch folder (see *`en_core_web_trf`* below).

## Results

Recall and over-redaction are `audit.score()` on the audit sample (seed 0, n 200); the other columns are over every record.

| Preset | Pass 2 | Records | Audit recall | Audit over-redaction | Replaced (by the model) | Unresolved hints | Marked | Missed | False positives |
|---|---|---|---|---|---|---|---|---|---|
| tiny | stub | 51 | 0.830 (44/53) | 0.000 (0/43) | 43 (0) | 1 | 53 | 9 | 0 |
| tiny | `en_core_web_sm` | 51 | **0.981** (52/53) | **0.038** (2/53) | 53 (10) | 0 | 53 | 1 | 2 |
| tiny | `en_core_web_trf` | 51 | **1.000** (53/53) | **0.000** (0/52) | 52 (9) | 0 | 53 | 0 | 0 |
| small | stub | 392 | 0.831 (143/172) | 0.000 (0/142) | 299 (0) | 2 | 359 | 55 | 0 |
| small | `en_core_web_sm` | 392 | **0.965** (166/172) | **0.088** (16/181) | 369 (70) | 1 | 359 | 11 | 26 |
| small | `en_core_web_trf` | 392 | **0.988** (167/169) | **0.012** (2/169) | 353 (54) | 0 | 359 | 3 | 2 |

By kind of mark (every record):

| Preset | Pass 2 | On shift | Off shift | E-mails | Phones |
|---|---|---|---|---|---|
| tiny | stub | 37 / 38 | 0 / 8 | 1 / 1 | 6 / 6 |
| tiny | `en_core_web_sm` | 38 / 38 | **7 / 8** | 1 / 1 | 6 / 6 |
| tiny | `en_core_web_trf` | 38 / 38 | **8 / 8** | 1 / 1 | 6 / 6 |
| small | stub | 225 / 227 | 0 / 53 | 29 / 29 | 50 / 50 |
| small | `en_core_web_sm` | 226 / 227 | **43 / 53** | 29 / 29 | 50 / 50 |
| small | `en_core_web_trf` | 227 / 227 | **50 / 53** | 29 / 29 | 50 / 50 |

Speed (small, in the image on the developer's laptop, CPU): Pass 1 alone 0.2 ms per record, with `en_core_web_sm` 2.8 ms, with `en_core_web_trf` 26 ms, for texts of 77 characters on average. The audit samples differ by one record (201 and 200) because the sample adds records with unresolved hints.

## What spaCy catches that Pass 1 missed

- **Off-shift names**: 0 → 81 % (small), 0 → 7 of 8 (tiny). Full names, family names alone, particle names ("van der Berg") and most typos of people not on shift are now replaced, as `[person]`.
- **Sentence-start hints**: the hints Pass 1 left at the start of a sentence ("Mark confirmed.") are resolved to the person's role when spaCy marks the name (step 16, Q36, Q37). Unresolved hints drop from 2 to 1 (small) and 1 to 0 (tiny).
- **Phones need no model**: the Pass 1 regex finds all 56 generated numbers.

What `en_core_web_sm` still misses (small, 11): the family name "Doe" alone, 5 times ("Doe confirmed.", "Discussed with Doe."): spaCy does not tag it alone, and Pass 1 holds it as a hint at a sentence start or does not match it off shift, logins of people off shift (`lyu`, `mellis`), the nickname "Mo" (twice), and two typos of off-shift people ("Ingrid Solebrg", "Mohamamd Haddad").

With `en_core_web_trf` only 3 are left (small): the nickname "Mo" twice and the login `lyu`, all of people off shift. It also tags "Doe" alone and the off-shift typos.

## spaCy's false positives

With `en_core_web_sm`, all 26 (small) are model false positives; Pass 1 alone made none.

- **Run numbers: 15 of 26.** "Run 900015" is tagged as a person and becomes `[person]`. The run number is lost, which matters for the summarizer: the phone regex was written so run numbers survive (Q45), and Pass 2 undoes that.
- **"Module" at the start of a sentence: 6.**
- **Channel and power-supply names: 5** ("ch04", "ch13", "HOP04-ch07", "LV-HB-01").

With `en_core_web_trf` there are only 2: "Masked ch12" and "Masked ch04", a sentence-initial verb taken with a channel name. No run number is touched.

Over-redaction in the audit sample is 0.088 with `sm` and 0.012 with `trf` (small). The generator's texts are still templates, so this counts only the tagger's own mistakes, not names used as words.

## `en_core_web_trf`

Run on 2026-12-02. It needs `torch`, `spacy-transformers` and the pipeline, which are not in the default image (Q40). Install them once into a scratch folder `SITE` (network on, no data mounted), then run the toy with network off, `SITE` last on `PYTHONPATH`:

```bash
docker run --rm -v "$SITE":/site --entrypoint bash operations-orchestra:latest -c '
  source /opt/orchestra/shell-hook.sh
  pip install -q --target /site --extra-index-url https://download.pytorch.org/whl/cpu torch spacy-transformers spacy==3.8.16 \
    "en_core_web_trf @ https://github.com/explosion/spacy-models/releases/download/en_core_web_trf-3.8.0/en_core_web_trf-3.8.0-py3-none-any.whl"'

docker run --rm --read-only --tmpfs /tmp --network none -v "$PWD":/work:ro -v "$OUT":/out -v "$SITE":/site:ro \
  --entrypoint bash operations-orchestra:latest -c '
  source /opt/orchestra/shell-hook.sh
  export PYTHONPATH=/work/utils:/work/aggregator:/work/anonymizer:/work/summarizer:/work/sparsifier:/work/orchestrator:/work/example-device:/site
  export HF_HUB_OFFLINE=1 TRANSFORMERS_OFFLINE=1
  cd /work/example-device; F=../anonymizer/tests/fixtures
  for p in tiny small; do python -m anonymizer.toy /out/$p --people $F/people.example.yaml --overlay $F/people.overlay.example.yaml --model en_core_web_trf --force; done'
```

`OUT` holds the `tiny` and `small` toy sets made by `orchestra synth` as above. The results are in the tables above. Loading the pipeline prints a `torch.jit.script` deprecation warning from `torch` 2.15; it is harmless.

## What this means

1. **Pass 2 raises recall from 0.83 to 0.97–0.98 with `sm` and 0.99–1.00 with `trf`**, almost entirely on off-shift names. `trf` also cuts over-redaction from 0.04–0.09 to 0–0.01, at about 10 times the cost (26 ms against 2.8 ms per record on CPU), and needs `torch` in the image. The go/no-go recall target is still to be set (Q42); these numbers argue for `trf` as the default once the image can carry it.
2. **Run numbers and detector names are `sm`'s main cost** (`trf` makes almost none of these mistakes). A cheap fix: drop a PERSON span with a digit in it, or one that is a jargon or detector-name pattern (`Run \d+`, `ch\d+`, `LV-…`), before replacement. Logged as feature debt; not built in this step.
3. **Logins and nicknames of people off shift are caught by neither pass** with either pipeline: spaCy does not know them and Pass 1 matches only people on shift. A lone common-word family name ("Doe will follow up.") is missed by `sm` but caught by `trf`.

Limitations and debt from this: [known limitations](../known-limitations.md), [feature debt](../feature-debt.md) (entries tagged *anonymizer dev-plan step 17*).
