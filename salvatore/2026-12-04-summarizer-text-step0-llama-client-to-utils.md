# Salvatore: summarizer-text step 0, the local-model client moves to `utils`

Salvatore asked to start step 0 of the summarizer text plan. The result:

- **`utils/utils/llama.py`** now holds `LlamaClient`, `LlamaError`, `check_endpoint`, `EndpointRefused`, `ModelLoadError` and the allowlist (`RFC1918`, `LOCAL_NAMES`, `_allowlist`, `_is_local_ip`), moved unchanged from `anonymizer/llama.py` and `anonymizer/model.py`. `anonymizer/llama.py` is gone; the anonymizer imports from `utils.llama`. The summarizer's Qwen backend (step 4) will use the same client.
- **The infrastructure tests moved to `utils/tests/test_llama.py`**: the 30 `check_endpoint` tests from `anonymizer/tests/test_model.py` and the one direct `LlamaClient` test from `test_llama_span_model.py`. Tests that go through `LlamaReferee` or `LlamaSpanModel` stay in the anonymizer: they check each part's own errors and start-up question.
- **`StubLlama`**, the stub `llama-server`, moved from `anonymizer/tests/test_referee.py` to `utils/utils/testing.py`; six anonymizer test files import it from there, and the summarizer's tests will too.
- **14 new client tests in `utils`**: the names live in `utils.llama`, a hosted URL is refused at construction, the error bases, and, against `StubLlama`, retry, `retries=0`, timeout, no text in the error, deterministic body with thinking off, grammar only when given, and `server_up` (ok, 503, 500, no server).
- **`pixi run test-summarizer`** runs `pytest ../utils/tests`. `summarizer/tests` joins it in step 2 (a new box there).
- **Gate green** in the `operations-orchestra:latest` image: example-device 128 passed; anonymizer 986 passed, 1 skipped; utils 45 passed.
- **PRs** → [utils#6](https://github.com/operations-orchestra/utils/pull/6), [anonymizer#30](https://github.com/operations-orchestra/anonymizer/pull/30), [example-device#10](https://github.com/operations-orchestra/example-device/pull/10)

## Goal

[Summarizer text plan](../summarizer/dev-plan-text.md), step 0: `LlamaClient` and `check_endpoint` → `utils` (Q14).

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Asked to start step 0 of the summarizer text plan (Q14: the model client and the endpoint check move to `utils`).<br>led_to: #A1, #A2, #A3 |
| ☐ H2<br>🎯 Direction | Reviewing the summary, set the rule: tests of the anonymizer stay in the anonymizer, tests of the `llama` infrastructure move to `utils`. Asked to move the client tests and `StubLlama` too.<br>led_to: #A4 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **No re-exports from the anonymizer.** "Its tests unchanged" is read as *test bodies* unchanged: only the import lines of seven anonymizer test files change, from `anonymizer.model` / `anonymizer.llama` to `utils.llama`. `anonymizer.model` still imports `ModelLoadError`, since `SpacyModel` raises it, but nothing relies on finding it there. Same rule as Q22 (no shims).<br>depends_on: #H1 |
| ☐ A2 | **The messages are no longer Pass 2's.** `EndpointRefused` now says "model endpoint …" instead of "Pass 2 endpoint …", and the health-check `ModelLoadError` says "<part> cannot start" instead of "Pass 2 cannot start", since the summarizer raises them too. No test matched the old wording.<br>depends_on: #H1 |
| ☐ A3 | **`test-summarizer` = `pytest ../utils/tests` for now.** The plan's `pytest ../summarizer/tests ../utils/tests` would fail: `summarizer/tests` does not exist on `main`, and pytest stops on a missing path. Step 2 gains a box to add it. An `example-device` test checks that every path the test tasks name is a folder, so a task cannot run nothing and look green.<br>depends_on: #H1 |
| ☐ A4 | **Sorting the tests by H2's rule.** Only `test_the_client_retries_once_then_raises` built a `LlamaClient` directly, so only it moved; the referee's and finder's retry and health-check tests stay, since they check `RefereeError`, `FinderError` and each part's start-up question. The client's body, timeout, `retries=0` and `server_up` had been tested only through those parts, so direct tests were added in `utils` (green on first run: the code exists; the file went red first on the missing `utils.testing`). `StubLlama` lives in the `utils` package (`utils.testing`), not in `utils/tests`, so other repositories can import it; the `llama` fixtures stay local to each test file.<br>depends_on: #H2 |

<details><summary>Minor details (5)</summary>

- M1 AI: no `feature/summarizer-text-step0` branch was on GitHub; all three repositories branch from `main`. `example-device` was still on the merged `feature/anonymizer-step26` and was switched to `main` first.
- M2 AI: box 2's tests were moved, not written: they were green on their first run in `utils`, since the code they test had moved in box 1. Box 1's and box 3's new tests went red first (import error, missing task).
- M3 AI: `anonymizer/README.md` now puts `../utils` on `PYTHONPATH` for the plain-venv test run and names `utils.llama.check_endpoint`.
- M4 AI: `pixi.lock` is unchanged (a task only), so the image was not rebuilt.
- M5 AI: the graph report names only tracked code; nothing from private or uncommitted material.

</details>

## Feature debt added
None.

## Known limitations added
None.

## Open questions
None.

<details><summary>Links and evidence</summary>

- PR → [operations-orchestra/utils#6](https://github.com/operations-orchestra/utils/pull/6) (merge first) · [operations-orchestra/anonymizer#30](https://github.com/operations-orchestra/anonymizer/pull/30) · [operations-orchestra/example-device#10](https://github.com/operations-orchestra/example-device/pull/10)
- [Plan](../summarizer/dev-plan-text.md) · [summarizer design](../design-docs/2026-11-30-summarizer-design.md)
- Commits: utils `4138c54` (box 1), `1de33e6`, `2b1cf2a` (box 2); anonymizer `1d45d12` (box 1), `41c3d52`, `ba245aa` (box 2); example-device `4966ee2` (box 3)
- graph → [2026-12-04-graph-report.md](2026-12-04-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-04-summarizer-text-step0-llama-client-to-utils |
| member | salvatore |
| product | summarizer-text (step 0) |
| product_type | code |
| span | 2026-12-04 |
| approval | individual |
</details>
