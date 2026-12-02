# Salvatore: anonymizer step 2, people

Salvatore ran step 2 of the anonymizer Pass 1 plan in Claude Code in his own terminal. The result:

- **anonymizer**: new `anonymizer/people.py` with a frozen `Person`, a `PeopleDirectory` protocol (`get`, `ids`, `refresh`), and `YamlPeopleDirectory`, which loads a directory file and an optional overlay. Every invalid file stops start-up with a `PeopleFileError` that names the file and line.
- **Synthetic examples**: `tests/fixtures/people.example.yaml` (five invented people on `example.org`) and `tests/fixtures/people.overlay.example.yaml` (Helen, 余丽华, Mo, the Muhammad spellings, JD), documented in the fixtures README.
- **Tests**: `tests/test_people.py`, 54 tests. 6 commits, one per box.
- **Gate green** in the image, run by the session: 108 + 91 passed.
- **Graph, code only from now on**: the graph had picked up the new example YAML files, and still held the docs from the last full build. On Salvatore's call it now holds code only, in every session: `.graphifyignore` leaves out docs, data and config, and the graph is built only with `graphify update .`.
- **PRs** (pushed and opened by the session): [anonymizer#3](https://github.com/operations-orchestra/anonymizer/pull/3) for step 2, [utils#1](https://github.com/operations-orchestra/utils/pull/1) for the code-only graph. The dev-log changes went to `main`.

## Goal

[Anonymizer Pass 1 plan](../anonymizer/dev-plan.md), step 2: People.

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Started the session with "Start step 2 in plan anonymizer". Step 1's PR (#2) was already merged, so the step branched off `main`.<br>led_to: #A1–#A7 |
| ☐ H2<br>🎯 Direction | Saw that `graphify-out/graph.html` held more than code, and decided the graph should cover the code only, for every session.<br>led_to: #A8, #A9 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **File format:** both files are YAML mappings keyed by the directory id, the shape the design shows for the overlay. The directory takes `familyname`, `givenname` (required), `emails`, `logins` (optional lists); the overlay takes `nicknames`, `spellings`, `aliases`. Any other field is refused in both files, so a typo such as `nickname:` cannot silently drop a person's nicknames.<br>depends_on: #H1 |
| ☐ A2 | **Ids are integers**, as in the design's shift-list example (`people: [123456]`), so step 3 can compare them with the shift list directly. A string id is refused.<br>depends_on: #H1 |
| ☐ A3 | **`Person` validates itself:** both names are non-empty strings, and every collection is stored as a tuple of non-empty strings, so a stray `logins: jdoe` is refused instead of split into characters. A person with only one name cannot be listed (see *Known limitations added*).<br>depends_on: #H1 |
| ☐ A4 | **Line numbers:** the loader walks the YAML node tree, so each error names the line of the id, field or value at fault. It also refuses duplicate ids and duplicate fields, which plain PyYAML would silently overwrite (the last one would win, and the first's names would leak).<br>depends_on: #H1 |
| ☐ A5 | **Empty files:** an empty directory stops start-up, because it would leave every name unmatched. An empty overlay is allowed: it adds nothing and hides nothing.<br>depends_on: #H1 |
| ☐ A6 | **`refresh()`** on the YAML directory re-reads both files and swaps the snapshot only when both are valid; on an error the old snapshot stays and the error is raised. Nothing calls it on a schedule yet (Q13).<br>depends_on: #H1 |
| ☐ A8 | **What counts as code:** `.py` and `.js` sources. The workspace `.graphifyignore` leaves out `*.md`, `*.yaml`, `*.yml`, `*.toml`, `*.json`, `*.html`, `*.txt` and `*.pdf`, so config files such as `docker-compose.yml` and `pixi.toml` are out too. The graph was rebuilt with `graphify update . --force`: 1410 → 989 nodes, all from code, and the dated report names no doc or data file.<br>depends_on: #H2 |
| ☐ A9 | **Where the rule is written:** the workspace `CLAUDE.md` and `.graphifyignore`, their tracked copies in `utils/workspace/`, `install-tools.sh`'s closing hint, and in dev-log the skill (phases 1 and 5, guardrails; plugin 0.1.1), the README setup step and plan step 12. The `graphify section` hint is gone, since it needs Markdown in the graph.<br>depends_on: #H2 |
| ☐ A7 | **Where the examples live:** in `tests/fixtures/`, so they stay behind `fixture_path()`'s guard against real file names. Step 11's toy experiment can read them from there.<br>depends_on: #H1 |

<details><summary>Minor details (6)</summary>

- M1 AI: the anonymizer checkout was on `feature/anonymizer-step1` (merged as #2). The session checked out `main`, pulled it to `0ad4ec7`, and branched `feature/anonymizer-step2`. No step-2 branch existed on GitHub.
- M2 AI: tests ran in `operations-orchestra:latest` with the skill's `docker run` command, plus `PYTHONDONTWRITEBYTECODE=1`.
- M3 AI: boxes 5 and 6 each started with one red test (the fixtures README did not list the files; an empty overlay was refused). The other tests added under those boxes were already green, because the example files and the validation came in with boxes 3 and 4. A first version of the `.gitignore` test was itself buggy and was fixed before it was committed.
- M4 AI: the staged-diff check's e-mail pattern first flagged `@pytest.mark.parametrize`; the pattern was tightened. No real hits. All addresses committed are on `example.org`.
- M5 AI: `graphify section` crashed with a `KeyError` on the design doc's headings, so the People section was read from the design doc directly.
- M6 AI: the graph files from before the code-only rebuild were backed up to the session's scratchpad, not to the workspace.

</details>

## Feature debt added
None. The CMS directory and the daily refresh were already logged (Q13).

## Known limitations added
- Every person needs a family name and a given name, and an integer id. Someone known by a single name cannot be listed in the YAML directory, so Pass 1 never matches them.

## Open questions
- **Next task:** anonymizer step 3, Shift list.

<details><summary>Links and evidence</summary>

- PR → [anonymizer#3](https://github.com/operations-orchestra/anonymizer/pull/3), [utils#1](https://github.com/operations-orchestra/utils/pull/1)
- Box 1 → anonymizer `84ac3e5`
- Box 2 → anonymizer `6e66a3a`
- Box 3, A1, A2, A4, A6 → anonymizer `f6d68b3`
- Box 4 → anonymizer `fb9b662`
- Box 5, A7 → anonymizer `a86ad45`
- Box 6, A5 → anonymizer `9b5f5c8`
- A8, A9 → utils `3ae5646` ([utils#1](https://github.com/operations-orchestra/utils/pull/1)), dev-log `efcb067`, [anonymizer/dev-plan.md](../anonymizer/dev-plan.md) step 12
- graph → [2026-12-02-graph-report.md](2026-12-02-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-02-anonymizer-step2-people |
| member | salvatore |
| product | anonymizer (step 2), utils and dev-log (code-only graph) |
| product_type | code, process |
| span | 2026-12-02 |
| approval | individual |
</details>
