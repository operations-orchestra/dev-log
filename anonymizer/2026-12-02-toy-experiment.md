# Anonymizer Pass 1: toy experiment (step 11)

*2026-12-02. [Dev plan](dev-plan.md), step 11. Synthetic data only: the five invented people of `anonymizer/tests/fixtures/people.example.yaml` and its overlay. Pass 2 is the stub, so every number here is Pass 1 alone (plus the e-mail regex).*

## How it was run

In the `operations-orchestra:latest` image, network off, writing only to a scratch folder:

```bash
F=../anonymizer/tests/fixtures
orchestra synth --preset tiny --out OUT --people $F/people.example.yaml --overlay $F/people.overlay.example.yaml
python -m anonymizer.toy OUT --people $F/people.example.yaml --overlay $F/people.overlay.example.yaml
```

`orchestra synth --people` turns each free-text entry of the synthetic Record into a raw record with an author and 0–2 inserted names, writes a synthetic shift list (8-hour shifts and day-long postings, UTC, rotating through the five people) and `marks.jsonl`, the inserted names in the audit's format (Q20). The mix, by design of the generator: about 25 % of mentions name someone **not on shift**; the forms are the full name, the given or family name alone, a login, an e-mail, a nickname, or the full name with two letters swapped; templates put the name mid-sentence or at the **start of a sentence**. `python -m anonymizer.toy` runs `Anonymizer.audit()` (seed 0, n 200), fills the sample from the marks, scores it with `audit.score()` unchanged, then reports Pass 1 on every record.

## Results

| Preset | Records | Audit sample | Recall (audit) | Over-redaction (audit) | Replaced | Unresolved hints | Marked occurrences | Missed | False positives |
|---|---|---|---|---|---|---|---|---|---|
| tiny (seed 1) | 51 | 51 | **0.644** (29/45) | **0.000** (0/29) | 29 | 3 | 45 | 16 | 0 |
| small (seed 1) | 392 | 202 | **0.742** (118/159) | **0.000** (0/121) | 258 | 6 | 335 | 77 | 0 |

The misses, split by whether the person named was on shift at `t_event` or `t_recorded` (all records, not only the sample):

| Preset | On shift: found | On shift: missed | Off shift: missed | E-mails: found |
|---|---|---|---|---|
| tiny | 28 | 4 | 12 | 1 |
| small | 234 | 6 | 71 | 24 |

- **On-shift recall is 0.875 (tiny) and 0.975 (small).** Every on-shift miss is the Q15 position rule at the start of a sentence: "Mark confirmed.", "Doe will follow up." ("doe" is in the English list), and "Mark Elils confirmed.", where the typo'd family name is replaced but the sentence-initial given name stays a hint, leaving "Mark [Shift leader] confirmed.".
- **Off-shift names are never caught by Pass 1**, as designed: full names, logins (jdoe), nicknames (JD, Mo, Helen) and typos of people not on shift all go through. They are 75 % (tiny) and 92 % (small) of all misses, so the headline recall mostly measures the generator's 25 % off-shift share, not Pass 1.
- **E-mails: all found**, on shift or not (the regex).
- **Fuzzy matching works on shift**: no mid-sentence typo of an on-shift person was missed.
- **No false positives**, but the generator's texts are templates with no word that is also one of the five names, so this says nothing about over-redaction on real logbook text.

## What this means

1. With Pass 2 a stub, recall is bounded by the share of off-shift mentions. The go/no-go recall must be measured with Pass 2 in place, on the full stream.
2. The position rule costs a few on-shift names per hundred. A cheap Pass 1 fix: replace a common-word hint that sits right next to a replaced span of the same person ("Mark" before "[Shift leader]" from "Elils"). Logged as feature debt.
3. Over-redaction needs text that uses names as words (Mark the run, Will, Rose, Doe) and glossary terms (ALICE). The generator's templates do not have them.

Limitations and debt from this: [known limitations](../known-limitations.md), [feature debt](../feature-debt.md) (entries tagged *anonymizer dev-plan step 11*).
