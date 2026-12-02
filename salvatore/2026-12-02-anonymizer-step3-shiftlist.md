# Salvatore: anonymizer step 3, shift list

Salvatore ran step 3 of the anonymizer Pass 1 plan in Claude Code in his own terminal. The result:

- **anonymizer**: new `anonymizer/shiftlist.py`. `ShiftList.load(people, path=None)` reads every `*.yaml` file under `$ORCHESTRA_SHIFTLIST` (subfolders too) and validates each one. Any error stops start-up with a `ShiftFileError` that names the file and line. Each `Shift` holds its local window, its time zone, its crew of `Posting(roles, people)`, and the closed window in epoch seconds UTC. `on_shift(t)` and `on_shift_any(*ts)` return `{id: (role, …)}`.
- **Shared YAML reader**: the line-aware reader from step 2 moved to `anonymizer/_yamlfile.py` (`YamlFile`, `DataFileError`). `PeopleFileError` now subclasses `DataFileError`; the people module behaves the same and its tests pass unchanged.
- **Synthetic example**: `tests/fixtures/shiftlist.example/`, three shifts on 2040-03-01/02 (Europe/Zurich): a one-hour hand-over, a gap overnight, and Li Hua Yu in a different role on each day. Documented in the fixtures README.
- **Tests**: `tests/test_shiftlist.py`, 70 tests. 8 commits: one per box, plus a follow-up to box 1.
- **Gate green** in the image, run by the session: 108 + 161 passed.
- **PR** (pushed and opened by the session): [anonymizer#4](https://github.com/operations-orchestra/anonymizer/pull/4). The dev-log changes went to `main`.

## Goal

[Anonymizer Pass 1 plan](../anonymizer/dev-plan.md), step 3: Shift list.

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Started the session with "Start step 3 in plan anonymizer". Step 2's PR (#3) was already merged, so the step branched off `main`.<br>led_to: #A1–#A8 |
| ☐ H2<br>⚖️ Decision | Asked why shift files do not use UTC. Kept the format as is: local times with a required `timezone` (UTC files say `timezone: UTC`), no offsets in the times. Asked for it to be a known limitation.<br>depends_on: #A1 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **Local times are read as the raw YAML scalar** and parsed with `datetime.fromisoformat`, because PyYAML reads `2040-03-01T07:00` (no seconds) as a plain string but `07:00:00` as a timestamp. A UTC offset in `start` or `end` is refused: the zone comes from `timezone` only, so the two cannot disagree.<br>depends_on: #H1 |
| ☐ A2 | **Daylight-saving edges:** a local time that happens twice takes the earlier instant for `start` and the later for `end` (`fold`), so the window only grows and nobody on shift is missed. A local time the clock skips stops start-up. Fractional seconds round outwards (start down, end up). Logged as a known limitation.<br>depends_on: #H1 |
| ☐ A3 | **Order of first appearance (Q6):** shifts are taken in order of UTC start, then path; postings in file order. `on_shift_any` takes its instants in the order given, so `on_shift_any(t_event, t_recorded)` lists the people at `t_event` first. The dict keys follow the same order.<br>depends_on: #H1 |
| ☐ A4 | **The folder:** `load()` takes an explicit path, or falls back to `$ORCHESTRA_SHIFTLIST`. Neither given, a missing folder, or a folder with no `*.yaml` file stops start-up: nobody on shift, ever, would let every name through Pass 1 unnoticed. These folder-level errors report line 0.<br>depends_on: #H1 |
| ☐ A5 | **A `*.yml` file stops start-up** instead of being ignored, because a shift saved with the wrong extension would be skipped silently and its names never matched. Other files (README, notes) are ignored.<br>depends_on: #H1 |
| ☐ A6 | **Strict fields:** unknown and duplicate fields are refused at both levels (shift and posting), as in step 2, so a typo cannot silently drop a crew. Duplicate roles or ids within a posting are merged, not refused.<br>depends_on: #H1 |
| ☐ A7 | **The shared reader:** `_File` and its error class moved from `people.py` to `_yamlfile.py`, with the error class as a parameter, so both loaders report `<path>:<line>:` the same way.<br>depends_on: #H1 |
| ☐ A8 | **Where the example lives:** `tests/fixtures/shiftlist.example/`, next to the people examples and behind `fixture_path()`'s guard. The guard refuses a folder named `shiftlist`, not `shiftlist.example`, and the `.gitignore` entry `shiftlist/` does not match it either.<br>depends_on: #H1 |

<details><summary>Minor details (6)</summary>

- M1 AI: the anonymizer checkout was on `main` at `5c7cc6b` (step 2 merged as #3). No step-3 branch existed on GitHub. Git identity from `git config` (set in this shell).
- M2 AI: tests ran in `operations-orchestra:latest` with the skill's `docker run` command, plus `PYTHONDONTWRITEBYTECODE=1`. `zoneinfo` and the `tzdata` package are in the image (599 zones).
- M3 AI: boxes 1–6 each started red for the right reason (missing module, missing validation, missing `t_start`, missing `on_shift`/`on_shift_any`, missing example folder). Three expected line numbers in the box 2 table were wrong in the first draft of the test (off by one, and PyYAML reports an unclosed list at end of file); the test was corrected before the commit.
- M4 AI: box 7's tests passed on first run, because the behaviour came in test-first with boxes 1–5. To show they can fail, a half-open-interval mutation was applied and reverted: it turned 3 of them red.
- M5 AI: the staged-diff check's e-mail pattern first flagged `@pytest.fixture`; it was tightened. No real hits. All names in the new fixtures are the synthetic people from `people.example.yaml`.
- M6 AI: graph rebuilt with `graphify update .` (code only), 1083 nodes. The report's `shiftlist` mentions are the code modules `shiftlist.py` and `test_shiftlist.py`.

</details>

## Feature debt added
- The shift list is read once at start-up; a changed shift file needs a restart.
- `on_shift()` scans every shift on each lookup.

## Known limitations added
- "On shift" means listed in a shift file, for the whole window: early arrivals, late leavers and unrecorded swaps are missed by Pass 1.
- Shift times are local, never UTC with an offset: `timezone` is required, and `07:00Z` or `07:00+01:00` stops start-up (#H2).
- Around a daylight-saving change, shift windows err on the wide side; a skipped local time stops start-up.

## Open questions
- **Next task:** anonymizer step 4, Normalisation.

<details><summary>Links and evidence</summary>

- PR → [anonymizer#4](https://github.com/operations-orchestra/anonymizer/pull/4)
- Box 1, A4, A7 → anonymizer `9214c5d`; A5 → `45e7828`
- Box 2, A1, A6 → anonymizer `3518a86`
- Box 3, A2 → anonymizer `bb04bbc`
- Box 4, A3 → anonymizer `5c04044`
- Box 5, A3 → anonymizer `b76322b`
- Box 6, A8 → anonymizer `b50d7d2`
- Box 7 → anonymizer `fd01a89`
- graph → [2026-12-02-graph-report.md](2026-12-02-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-02-anonymizer-step3-shiftlist |
| member | salvatore |
| product | anonymizer (step 3) |
| product_type | code |
| span | 2026-12-02 |
| approval | individual |
</details>
