# Salvatore: summarizer-text step 1, the shared shapes move to a new `record` repository

Salvatore asked to start step 1 of the summarizer text plan. The result:

- **New repository `record`** (package `record`, standard library only): `RawRecord` and `SourceAdapter` (`raw.py`, from `example-device/adapters/base.py`), `Entry` and its constants (`entry.py`, from `utils`), `Anonymized` (`anonymized.py`, from `anonymizer/__init__.py`), `RecordStore`, `StoredEntry` and the other store types with `schema.sql` and `schema_doc.py` (from `aggregator`).
- **The `Describer` registry** (`record/describers.py`): the `Describer` protocol, `register(source, type, describer)` and `describe(entry)`, with the design's fallback `'<type> on <element>: <payload keys>'`. It takes an `Entry` or a `StoredEntry`.
- **Every import updated, no shims**, in `anonymizer`, `aggregator`, `summarizer`, `utils`, `example-device`, `orchestrator` and `sparsifier`. The old homes neither define nor expose the moved names. `adapters/base.py` keeps the five adapters still to write, and `aggregator` keeps `linker.py` and `view.py`. `../record` is on the pixi `PYTHONPATH` and pytest's `pythonpath`. The image's dockerignore admits `record`, and its build checks `import record`.
- **New guard test** `example-device/tests/test_record_imports.py`: it fails on any import of a moved name from its old home, on any old definition still in place, and on an old home that still exposes a moved name. It also checks that `record` is on both paths. `test_boundaries.py` now lets every package import `record`, lets `record` import nothing of ours, and no longer lets `anonymizer` or `summarizer` import `adapters`. SQL may live only in `record`.
- **The store tests moved** from `example-device/tests/test_store.py` to `record/tests/test_store.py`. `pixi run test-summarizer` now runs `pytest ../utils/tests ../record/tests`.
- **The viewer follows the move.** Its interfaces page reads `record/raw.py`, `record/anonymized.py` and `record/describers.py`. Its source pages serve `record/`, and the "write" source spot points at `record/store.py`.
- **`setup-workspace.sh` clones `record`.** A `utils` test checks this, and also that the script clones every repository the image admits.
- **Feature debt paid:** "`RawRecord` is imported across repositories".
- **Gate green** in the `operations-orchestra:latest` image, exit 0: example-device 127 passed; anonymizer 986 passed, 1 skipped; utils + record 69 passed.
- **PRs** → [record#1](https://github.com/operations-orchestra/record/pull/1) · [utils#7](https://github.com/operations-orchestra/utils/pull/7) · [aggregator#1](https://github.com/operations-orchestra/aggregator/pull/1) · [anonymizer#31](https://github.com/operations-orchestra/anonymizer/pull/31) · [example-device#11](https://github.com/operations-orchestra/example-device/pull/11) · [orchestrator#1](https://github.com/operations-orchestra/orchestrator/pull/1) · [sparsifier#1](https://github.com/operations-orchestra/sparsifier/pull/1) · [summarizer#1](https://github.com/operations-orchestra/summarizer/pull/1)

## Goal

[Summarizer text plan](../summarizer/dev-plan-text.md), step 1: New `record` repository (Q22, Q23).

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Asked to start step 1 of the summarizer text plan (Q22, Q23: the shared shapes and the store move to a new `record` repository, with no re-export shims).<br>led_to: #A1, #A2, #A3, #A4, #A5, #A6 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **`schema_doc.py` (`TABLES`) moved with `schema.sql`**, and all of `store.py`'s exports went with `RecordStore`: `StoredEntry`, `IncidentView`, `LinkView`, `PartRef`, `ENTRY_ROLES`, `INCIDENT_ROLES`, `INCIDENT_LABELS`, `SCHEMA_VERSION`. Q22 names only `RecordStore` and `schema.sql`, but `schema_doc.py` describes that schema and is "kept next to" it. `aggregator/__init__.py` now exports nothing.<br>depends_on: #H1 |
| ☐ A2 | **No shims, read strictly.** `anonymizer/__init__.py` and `adapters/base.py` still name `Anonymized` and `RawRecord` in their annotations. They import them only under `TYPE_CHECKING`, so `anonymizer.Anonymized` and `adapters.base.RawRecord` no longer resolve, and a test checks this. Three anonymizer tests that read `anonymizer.Anonymized`'s docstring and field notes now read `record.Anonymized`. `anonymizer`'s `__all__` drops `Anonymized`.<br>depends_on: #H1 |
| ☐ A3 | **The fallback sorts payload keys** (`hv_state on HV-12: channel, value`). The store writes payloads as JSON with sorted keys, so without sorting an entry would read differently before and after it is stored. With an empty payload the line is `'<type> on <element>'`, with no colon. Registering a describer again for the same `(source, type)` replaces the old one. The module is `record/describers.py`, not `describe.py`, so that `record.describe` stays the function.<br>depends_on: #H1 |
| ☐ A4 | **`record` imports the standard library only** (tested). Its modules carry a `ROLE` line, because the example-device viewer's interfaces page requires one for every file it lists. The page now lists `record/raw.py`, `record/anonymized.py` and `record/describers.py` in place of the classes that left `adapters/base.py` and `anonymizer/__init__.py`.<br>depends_on: #H1 |
| ☐ A5 | **Boundary rules tightened.** `anonymizer` and `summarizer` may no longer import `adapters`, which is the point of paying back the debt. `record` may import none of our packages. `test_sql_lives_only_in_the_aggregator` became `test_sql_lives_only_in_record`.<br>depends_on: #H1 |
| ☐ A6 | **The skill's gate command puts `/work/record` on `PYTHONPATH`** (`dev-log/skills/orchestra-dev-session/SKILL.md`). Without it, the gate's documented `docker run` cannot import `record`.<br>depends_on: #H1 |

<details><summary>Minor details (7)</summary>

- M1 AI: no `feature/summarizer-text-step1` branch was on GitHub. Step 0's three PRs were merged, so every repository branches from `main`. `aggregator`, `orchestrator`, `sparsifier` and `summarizer` were on `prototype/synthetic-record`, which equals `main`, and were switched to `main` first. `record` held only its initial commit (LICENSE).
- M2 AI: every box went red first: an import error for boxes 1 and 2; 45 old imports and old definitions in place for box 3; a missing task path and the store tests not yet moved for box 4; `record` missing from `REPOS` for box 6. Box 5 is a dev-log entry.
- M3 AI: the `utils` commit for box 3 first included the `setup-workspace.sh` change. It was split out locally, before anything was pushed, so that box 6 has its own red-to-green commit.
- M4 AI: READMEs (`example-device`, `anonymizer`, `aggregator/aggregator`) and `example-device/docs/DESIGN.md` now point at `record`. The historical rows in DESIGN.md's decisions table and in `GUI_PLAN.md` were left as written.
- M5 AI: `pixi.lock` is unchanged, so the gate ran on the existing image with the tree mounted. `utils/Dockerfile` and its dockerignore did change, so the image was also rebuilt from the step branches under a separate tag (`operations-orchestra:summarizer-text-step1`); at Salvatore's request, `:latest` was then pointed at it too. The build succeeded: `import record` and the example-device suite run inside the build (127 passed) were green.
- M6 AI: a `BrokenPipeError` traceback from the stub server's thread is printed during the anonymizer suite. It fails no test.
- M7 AI: the graph report names only tracked code, nothing from private or uncommitted material.

</details>

## Feature debt added
None. Paid: "`RawRecord` is imported across repositories" (Anonymizer section).

## Known limitations added
None.

## Open questions
None.

<details><summary>Links and evidence</summary>

- PR → [record#1](https://github.com/operations-orchestra/record/pull/1) (merge first) · [utils#7](https://github.com/operations-orchestra/utils/pull/7) · [aggregator#1](https://github.com/operations-orchestra/aggregator/pull/1) · [anonymizer#31](https://github.com/operations-orchestra/anonymizer/pull/31) · [example-device#11](https://github.com/operations-orchestra/example-device/pull/11) · [orchestrator#1](https://github.com/operations-orchestra/orchestrator/pull/1) · [sparsifier#1](https://github.com/operations-orchestra/sparsifier/pull/1) · [summarizer#1](https://github.com/operations-orchestra/summarizer/pull/1)
- [Plan](../summarizer/dev-plan-text.md) · [summarizer design](../design-docs/2026-11-30-summarizer-design.md)
- Commits: record `266e779` (box 1), `820ff5f` (box 2), `ef9509b` (box 3), `95731a8` (box 4); utils `5d3987e` (box 3), `b45166e` (box 6); aggregator `60878f4`, anonymizer `b0f6a9b`, orchestrator `8018743`, sparsifier `38f6630`, summarizer `ba4ee68` (box 3); example-device `a76884d` (box 3), `070b355` (box 4)
- graph → [2026-12-04-graph-report.md](2026-12-04-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-04-summarizer-text-step1-record-repository |
| member | salvatore |
| product | summarizer-text (step 1) |
| product_type | code |
| span | 2026-12-04 |
| approval | individual |
</details>
