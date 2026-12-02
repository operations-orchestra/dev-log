# Salvatore: anonymizer step 9, Pass 2 interface

Salvatore ran step 9 of the anonymizer Pass 1 plan in Claude Code in the developer's own terminal, right after step 8. The result:

- **anonymizer**: new `anonymizer/model.py`: the `SpanModel` protocol (`find(text, hints) -> list[Span]` on `Pass1Result.text`, Q22), `StubModel` (finds nothing), `check_endpoint(url, allow=())` with `EndpointRefused`, and `Pass2Unavailable` with `run_pass2(model, result)`, which holds the record back on any failure (Q16). `Pass2Unavailable` is exported from the package. `tests/conftest.py` registers the `model` marker and the `--run-model` option.
- **Tests**: `tests/test_model.py`, 54 tests (one marked `model`, skipped by default). 5 commits, one per box.
- **Gate green** in the image, run by the session: 108 passed, then 472 passed and 1 skipped.
- **PR** (pushed and opened by the session): [anonymizer#10](https://github.com/operations-orchestra/anonymizer/pull/10). The dev-log changes went to `main`.

## Goal

[Anonymizer Pass 1 plan](../anonymizer/dev-plan.md), step 9: Pass 2 interface (`model.py`).

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Merged step 8 (#9) and started step 9 ("Start step 9 in plan anonymizer").<br>led_to: #A1–#A6 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **`SpanModel` is a `runtime_checkable` Protocol.** Any object with `find(text, hints)` counts as one. Its docstring says a model must raise on any failure, timeouts included.<br>depends_on: #H1 |
| ☐ A2 | **The endpoint check parses the URL and never resolves it.** Accepted: `localhost`, loopback (also IPv4-mapped), RFC 1918. Refused: anything else, link-local and `0.0.0.0` included, and any scheme other than http(s). User info is ignored (`localhost@api.openai.com` is checked as api.openai.com). Nothing is resolved, so the check needs no network and DNS cannot redirect it.<br>depends_on: #H1 |
| ☐ A3 | **The allowlist takes networks and internal domain names.** A domain admits itself and its subdomains, compared without case or a trailing dot. An entry that reaches the public internet (`is_global`, `/0`) or a domain of fewer than three labels (`com`, `openai.com`) raises `ValueError`, so a careless allowlist cannot admit a hosted API by accident. The refusal names the host, never the path or query.<br>depends_on: #A2 |
| ☐ A4 | **Hold-back is `run_pass2(model, result)`, which raises `Pass2Unavailable`.** The `anonymize()` facade is step 10, so this step builds the guard it will call. Any exception from the model, output that is not a list of `Span`, or a span that does not fit the text it read → `Pass2Unavailable`, chained to the cause. Its message names only the error type, never the text or the model's own message.<br>depends_on: #H1 |
| ☐ A5 | **A timeout is the model client's own exception.** `run_pass2` has no watchdog thread: a hung thread cannot be killed in Python, and the real client (HTTP) has request timeouts. Logged as feature debt.<br>depends_on: #A4 |
| ☐ A6 | **`model` tests are opt-in with `--run-model`**, registered in `tests/conftest.py` (the marker and the option), since the anonymizer tests run without an ini file of their own. The marked test reads `$ORCHESTRA_MODEL_ENDPOINT`, checks it, then skips until a client exists. The skip behaviour is tested with `pytester`.<br>depends_on: #H1 |

<details><summary>Minor details (5)</summary>

- M1 AI: `main` was at `f1daebe` (step 8 merged), and the step branch was cut from it. No step 9 branch existed on GitHub.
- M2 AI: tests ran in `operations-orchestra:latest` with the skill's `docker run` command.
- M3 AI: each box started red for the right reason: module, name or option missing, and the `model` marker unregistered under `--strict-markers`.
- M4 AI: the staged-diff e-mail check flagged `localhost@api.openai.com` in the endpoint tests. It is URL user info in a hosted-endpoint test, not anyone's address, and was allowed.
- M5 AI: graph rebuilt with `graphify update .` (code only). The report names nothing from private material.

</details>

## Feature debt added
- Pass 2 timeouts are the model client's job (#A5).
- The `model` test has no client to run against (#A6).

## Known limitations added
- The Pass 2 endpoint check reads the URL only and never resolves a name (#A2, #A3).
- Any Pass 2 failure holds the record back, bad output included (#A4).

## Open questions
- **Next task:** anonymizer step 10, the facade and the audit. `anonymize()` calls `run_pass2` and lets `Pass2Unavailable` through.

<details><summary>Links and evidence</summary>

- PR → [anonymizer#10](https://github.com/operations-orchestra/anonymizer/pull/10)
- Box 1, A1 → anonymizer `1dc6e70`
- Box 2 → anonymizer `2ab2b13`
- Box 3, A2, A3 → anonymizer `52f7129`
- Box 4, A4, A5 → anonymizer `08bfa57`
- Box 5, A6 → anonymizer `7593a38`
- graph → [2026-12-02-graph-report.md](2026-12-02-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-02-anonymizer-step9-model |
| member | salvatore |
| product | anonymizer (step 9) |
| product_type | code |
| span | 2026-12-02 |
| approval | individual |
</details>
