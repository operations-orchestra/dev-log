# Salvatore: Pass 1 plan for the anonymizer, and the Orchestra Docker image

Development of the anonymizer started with a plan for pass 1, the deterministic pass, based on `design-docs/2026-11-20-anonymizer-design.md`. Before any anonymizer code, Salvatore asked for the Docker image the design calls for. The result:

- **The plan:** pass 1 in nine steps, from the example data to the test suite. Three decisions are still open.
- **The image:** `operations-orchestra`. It builds from `example-device/pixi.lock`, runs the whole test suite (108 tests) during the build, and its smoke test passed on Salvatore's Mac.
- **The graph:** rebuilt from code only.

No anonymizer code was written in this session, and nothing has been committed yet.

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | Start developing the anonymizer, beginning with an implementation plan for pass 1 based on the 20 November design doc.<br>led_to: #A1 |
| ☐ H2<br>🎯 Direction | Build the Docker image before writing anonymizer code, and call it `operations-orchestra`. Salvatore offered a Dockerfile in `dev-log/containers/` as a starting point.<br>led_to: #A2 |
| ☐ H3<br>🎯 Direction | The proper Dockerfile goes in `utils`, as the design already says, not in `dev-log/containers/`. The draft Dockerfile has since been removed from `dev-log`.<br>led_to: #A3, #A4, #A5 |
| ☐ H4<br>💡 Origination | Ran every build on his Mac and regenerated `pixi.lock` with his local pixi (0.84.2). He reported two build failures, a lock-file mismatch and a test that needs git, and then a successful build and smoke test.<br>led_to: #A7, #A8 |
| ☐ H5<br>🎯 Direction | Rebuild the graph, write up this session, and continue Pass 1 in a fresh task because this one got dirty.<br>led_to: #A9 |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **The Pass 1 plan:**<br>1. Scaffolding: synthetic `shiftlist.example.yaml` and `people.example.yaml`, the `.gitignore`, and `rapidfuzz`.<br>2. `people.py`: `PeopleDirectory` with a YAML implementation and the overlay merge.<br>3. `shiftlist.py`: strict validation that names the file and line, local time converted with `zoneinfo`, windows treated as [start, end).<br>4. `variants.py`: normalisation with an index map back to the original text, because ß→ss changes its length.<br>5. `matcher.py`: tiered matching (exact, then multi-token, then fuzzy, with short names whole-word only), longest span first, possessives, uncertain spans kept as hints for pass 2, and a generic `[email]` regex.<br>6. Wiring into `Anonymized`, with fields walked recursively.<br>7. A `model.py` stub with a private-endpoint check.<br>8. The tests named in the design.<br>9. Close-out.<br>`RoleDirectory`, which looks people up by name, is replaced by the shift list plus the directory, which use ids.<br>depends_on: #H1<br>Never discussed |
| ☐ A2 | Turned down the `dev-log/containers/Dockerfile`:<br>- it came from another project ("RPG Battle Map")<br>- it could not build, because of a `chmod` on a misspelled path<br>- it used Python 3.12 with pip instead of 3.11 with pixi<br>- it lacked `pyyaml`, `pytest` and `rapidfuzz`, and carried torch, OpenCV and an X/noVNC stack the Orchestra doesn't use<br>- it mounted all of `$HOME`<br>depends_on: #H2 |
| ☐ A3 | `utils/Dockerfile` has two stages:<br>- **Build:** the `ghcr.io/prefix-dev/pixi` image runs `pixi install --locked` in `example-device/` and writes a shell-hook entrypoint, so pixi isn't needed at run time. The build fails if any Orchestra package doesn't import or `pytest` fails.<br>- **Runtime:** `ubuntu:24.04`, running as user `orchestra` (uid 10001), with `ORCHESTRA_SHIFTLIST=/run/orchestra/shiftlist`, `ORCHESTRA_PEOPLE=/run/orchestra/people` and `/models` as empty mount points.<br>The build context is `operations-orchestra/`: `docker build -f utils/Dockerfile -t operations-orchestra .`<br>depends_on: #H3 |
| ☐ A4 | `utils/Dockerfile.dockerignore` is an allowlist. It admits only the seven code repositories, then keeps out `.git`, `.pixi`, `planning/`, `out/`, `config/llm.yaml`, any real shift list, people file or overlay (only `*.example.yaml` gets in), and model weights. So personal data cannot enter the image by accident.<br>depends_on: #H3 |
| ☐ A5 | `utils/docker-compose.yml`:<br>- an `internal: true` network, so containers can't reach the internet<br>- a read-only root filesystem, with `/tmp` as tmpfs<br>- the shift list and people folders mounted read-only, from `ORCHESTRA_SHIFTLIST` and `ORCHESTRA_PEOPLE`; both are required<br>- the pass-2 model sidecar left as a comment until the team vote<br>depends_on: #H3<br>Never run |
| ☐ A6 | `example-device/pixi.toml` gains `rapidfuzz`, as the design asks, and the `linux-aarch64` platform. Docker on Apple Silicon builds Linux ARM images, and the lock file covered only `linux-64`. |
| ☐ A7 | First build failure, "lock file not up-to-date": the lock was written by pixi 0.84.2, but the image used 0.72.2. The Dockerfile now pins `PIXI_VERSION=0.84.2`, with a comment that it must equal the pixi that wrote `pixi.lock`.<br>depends_on: #H4 |
| ☐ A8 | Second build failure: `test_git_holds_only_an_example_without_keys` called `git`, which the image doesn't have, and the image has no `.git` either, by design. In `example-device/tests/test_agent.py`, the two git checks now run only when both git and `.git` are present. The check that `llm.example.yaml` holds no keys runs everywhere. The test is unchanged in a normal checkout.<br>depends_on: #H4 |
| ☐ A9 | Installed graphify 0.9.110 in the assistant's shell on Salvatore's Mac (not in his own environment) and ran `graphify update .`. It is a code-only update with no LLM cost.<br>depends_on: #H5 |

<details><summary>Minor details (9)</summary>

- M1 AI: at the start of the session, `graphify` was not installed in the assistant's shell, so the CLAUDE.md rule to query the graph before reading files was not followed. The design doc, the session record, the anonymizer skeleton and `adapters/base.py` were read directly.
- M2 AI: the anonymizer skeleton imports `adapters.base.RawRecord` from `example-device`, a dependency between repos that works only through `PYTHONPATH`. Left as it is for pass 1.
- M3 AI: `RawRecord.t_recorded` is in epoch seconds UTC (`utils/timeutil.py`), while shift files give local times with a `timezone`. This is why step 3 of #A1 converts the times.
- M4 AI: the assistant's shell has neither Docker nor pixi, so it could not build the image or regenerate the lock.
- M5 AI: the first pixi version, 0.72.2, came from a web search for the newest release. The version actually installed on Salvatore's Mac was found later, in `example-device/.pixi/envs/default/conda-meta/pixi`.
- M6 AI: the graph went from 1,073 nodes, 2,194 edges and 68 communities to 1,113, 2,239 and 75. New files in it: `utils/docker-compose.yml`, `utils/utils/indico_dl.py` (untracked), and the two summarizer design docs from 30 November. Those docs were read for structure only, with no semantic extraction. 14 communities were renamed after their most-connected node.
- M7 AI: the assistant could not delete `graphify-out/.graph.html.stale` and `graphify-out/.rebuild.lock`, because this session has no delete permission.
- M8 AI: no git commands were run. Everything sits uncommitted on `prototype/synthetic-record`.
- M9 Salvatore ended the session to continue in a fresh task.

</details>

## Open questions
- **Pass 1 decisions** (#A1):
  - the jargon and common-word list: a tracked `jargon.yaml` plus wordlists, and in which languages besides English
  - names of 4 characters, which the design doesn't cover: proposed as exact, case-insensitive, whole-word matches
  - the e-mail of someone on shift: their role, or `[email]`? Proposed: their role, with `[email]` for anyone else
- **Commit to feature branches:**
  - `utils`: `Dockerfile`, `Dockerfile.dockerignore`, `docker-compose.yml`
  - `example-device`: `pixi.toml`, `pixi.lock`, `tests/test_agent.py`
  - and decide what to do with the untracked `utils/utils/indico_dl.py`
- **`docker compose`** has not been run yet (#A5).
- **Semantic graph rebuild:** `/graphify .` and `graphify label`, for the summarizer docs and this record.
- **The pass-2 model vote,** still open.
- **Build not started:** the anonymizer, pass 1 steps 1–9.

<details><summary>Links and evidence</summary>

- H1, A1 → [design-docs/2026-11-20-anonymizer-design.md](../design-docs/2026-11-20-anonymizer-design.md)
- A1, M2 → anonymizer `anonymizer/__init__.py` (skeleton, branch `prototype/synthetic-record`); example-device `adapters/base.py`
- M3 → utils `utils/timeutil.py`
- A3, A4, A5, A7 → utils `Dockerfile`, `Dockerfile.dockerignore`, `docker-compose.yml` (uncommitted)
- A6 → example-device `pixi.toml`, `pixi.lock` (uncommitted)
- A8 → example-device `tests/test_agent.py` (uncommitted)
- A3 → [Pixi docs: container deployment](https://pixi.prefix.dev/v0.67.2/deployment/container/)
- graph → [2026-12-01-graph-report.md](2026-12-01-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-01-anonymizer-pass1-plan-and-docker |
| member | salvatore |
| product | anonymizer (plan), utils (Docker image), example-device (pixi, one test) |
| product_type | build |
| span | 2026-12-01 |
| approval | individual |
</details>
