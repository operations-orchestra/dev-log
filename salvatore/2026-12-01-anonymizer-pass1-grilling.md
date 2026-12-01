# Salvatore: grilling the anonymizer Pass 1 plan into a checklist

Salvatore asked for a Pass 1 implementation plan for the anonymizer, written as a checklist, and asked to be grilled on it. Two rounds of questions (Q1–Q21) settled every Pass 1 decision. The result:

- **The plan:** `dev-log/anonymizer/dev-plan.md`, a 12-step checklist (79 boxes) with both decision tables. No Pass 1 question is open. It replaces the nine-step plan in [the earlier record from the same day](2026-12-01-anonymizer-pass1-plan-and-docker.md) (#A1 there).
- **Two new cross-component logs:** `dev-log/known-limitations.md` and `dev-log/feature-debt.md`.
- **Committed** to `dev-log` `main` as `471fc1d`, but **not pushed**: neither the assistant's shell on the Mac nor the cloud workspace could reach GitHub.

No anonymizer code was written.

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Start the anonymizer with a Pass 1 plan, as a Markdown checklist, from the 20 November design. Grill him on it.<br>led_to: #A1, #A2 |
| ☐ H2<br>💡 Origination | Rejected case-sensitive matching as enough for names that are also words: "The tracker tripped. Mark the run bad." would still be replaced (Q2).<br>led_to: #A3 |
| ☐ H3<br>💡 Origination | Roles are the union over every IOV (shift file) that applies (Q6).<br>led_to: #A1 |
| ☐ H4<br>🎯 Direction | `audit()` is part of Pass 1, and draws a sample for humans to check (Q9).<br>led_to: #A4 |
| ☐ H5<br>🎯 Direction | Put the plan in `dev-log/anonymizer/dev-plan.md`, and start `dev-log/known-limitations` and `dev-log/feature-debt`, logging the cross-repo `RawRecord` import there (Q11).<br>led_to: #A5 |
| ☐ H6<br>🎯 Direction | No CMS directory or daily refresh yet. Start with toy experiments (Q13). |
| ☐ H7<br>🎯 Direction | Adopt the position rule (Q15) tentatively, and the local audit folder (Q19) for now. Record both in known limitations, because production needs something else.<br>led_to: #A5 |
| ☐ H8<br>🎯 Direction | Commit and push, then stop. Write this record first. One session per task. |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **Round 1 recommendations, accepted except Q2 and Q9:**<br>- Q1: match people on shift at `t_event` or `t_recorded`; `author_role` uses `t_recorded`<br>- Q3: `jargon.txt` plus a frozen English list<br>- Q4: fuzzy matching per token, for tokens of 5 or more characters<br>- Q5: every e-mail → `[email]`<br>- Q6: closed intervals, union of roles<br>- Q7: longest then leftmost<br>- Q8: a frozen `Span` type<br>- Q10: delete `RoleDirectory`<br>- Q11: tests in `anonymizer/tests/` run by a pixi task<br>- Q12: unknown overlay id stops start-up, recursive scan of `fields`<br>- Q13: YAML directory only<br>- Q14: merge the prototype into `main`, then `feature/pass1`<br>depends_on: #H1 |
| ☐ A2 | Wrote `dev-log/anonymizer/dev-plan.md`: decision tables, then steps 0–12 (setup, types, people, shift list, normalisation, word lists, variants, matcher, replacement, Pass 2 interface, facade and audit, toy experiment, wrap-up).<br>depends_on: #H1, #H5 |
| ☐ A3 | **Q15, position rule:** an exact single-token hit that is a common or jargon word is replaced when capitalised mid-sentence. At the start of a sentence or line, or in all caps, it becomes a hint for Pass 2.<br>**Q16:** because of that, a Pass 2 failure holds the record back. Pass 1 output alone never reaches the Record.<br>depends_on: #H2 |
| ☐ A4 | **Audit (Q17–Q20):** a seeded sample of 200, stratified by `source`, plus records with hints up to a cap. Local JSONL with the raw and anonymized text. Reviewers mark names and wrong replacements. Recall is the go/no-go figure; over-redaction is reported only. The sample lives in a git-ignored `audit/` folder. Toy runs take their marks from the generator. Q21: author roles joined with `/`.<br>depends_on: #H4 |
| ☐ A5 | Wrote `known-limitations.md` (8 anonymizer entries) and `feature-debt.md` (4 entries: the cross-repo `RawRecord`, no environment of its own, no CMS directory or refresh, Pass 2 a stub).<br>depends_on: #H5, #H7 |

<details><summary>Minor details (8)</summary>

- M1 AI: three choices made without asking: the source and license of the English list, seeding `jargon.txt`, and an endpoint allowlist of loopback, RFC 1918 or configured networks.
- M2 AI: this plan supersedes two points in the earlier plan from the same day: shift windows are now closed `[start, end]`, not `[start, end)`; and an on-shift person's e-mail becomes `[email]`, not their role.
- M3 AI: the `grill-me` skill could not be invoked by the assistant, so the `grilling` skill was used.
- M4 AI: `graphify` was not installed in the assistant's shell at the start, so the design doc, the anonymizer skeleton, `adapters/base.py`, `utils/timeutil.py` and `example-device/pixi.toml` were read directly. graphify 0.9.110 was installed (as `graphifyy`) before the graph rebuild.
- M5 AI: delete permission was granted for `operations-orchestra/`, so git can remove its own lock files. Nothing else was deleted.
- M6 AI: the shell has no git identity. The commit uses the name and e-mail from the repo's recent commits.
- M7 AI: the push failed in two places: SSH from the shell on the Mac ("Could not read from remote repository"), and an invalid `GH_TOKEN` in the cloud workspace.
- M8 AI: `.DS_Store` in `dev-log` was left untracked.

</details>

## Open questions
- **Push** `dev-log` from Salvatore's own terminal: `471fc1d`, plus this record and its graph report.
- **4-character names:** the plan makes fuzzy matching start at 5 characters and short names end at 3. Matching for 4 characters is not stated: exact, but case-sensitive or not? (It was raised in the earlier record and is still open.)
- **Languages besides English** for the common-word list.
- **Semantic graph rebuild** (`/graphify .`) for the new docs. This session ran only `graphify update .`.
- **Next task:** Step 0 of the plan.

<details><summary>Links and evidence</summary>

- H1, A1–A4 → [design-docs/2026-11-20-anonymizer-design.md](../design-docs/2026-11-20-anonymizer-design.md)
- A2 → [anonymizer/dev-plan.md](../anonymizer/dev-plan.md)
- A5 → [known-limitations.md](../known-limitations.md), [feature-debt.md](../feature-debt.md)
- M2 → [2026-12-01-anonymizer-pass1-plan-and-docker.md](2026-12-01-anonymizer-pass1-plan-and-docker.md)
- dev-log commit `471fc1d` (not pushed)
- graph → [2026-12-01-graph-report.md](2026-12-01-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-01-anonymizer-pass1-grilling |
| member | salvatore |
| product | anonymizer (plan), dev-log (limitations, debt) |
| product_type | plan |
| span | 2026-12-01 |
| approval | individual |
</details>
