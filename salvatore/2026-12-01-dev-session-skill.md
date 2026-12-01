# Salvatore: a skill for every development session, and setup scripts

Salvatore asked for a skill that every developer uses for every development session, and asked to be grilled on it. Three rounds of questions (Q1–Q23) settled the design. The result:

- **The skill:** `orchestra-dev-session`, at `dev-log/skills/orchestra-dev-session/SKILL.md`. One session implements one numbered step of one `dev-log/<component>/dev-plan.md`, test-first. It ends with a PR, a rebuilt graph and a session record here.
- **Distribution:** `dev-log` is now a Claude Code plugin marketplace (`.claude-plugin/`). Install directions for any number of developers are in the README. The same text was proposed as Salvatore's own account skill.
- **Setup scripts** in `utils` `main`: `scripts/setup-workspace.sh` and `scripts/install-tools.sh`.
- **The anonymizer plan** has a `Gate:` line and branches per step (`feature/anonymizer-step<N>`).
- **Committed** to `dev-log` `main` and `utils` `main`, **not pushed**: Salvatore pushes.

No component code was written.

## What Salvatore did

| Approve | Claim |
| :-- | --- |
| ☐ H1<br>🎯 Direction | A skill for all development in the project: start a session, read the dev plan and the graph, implement one step, log unbuilt features in `feature-debt` and limitations in `known-limitations`, compile and run unit tests, commit when green and re-graphify, write a session summary under his folder, end the session. Grill him on it.<br>led_to: #A1 |
| ☐ H2<br>💡 Origination | When the gate stays red, pause and ask the developer, using grilling to refine (Q7).<br>led_to: #A2 |
| ☐ H3<br>💡 Origination | The team will be 6–10 developers or more, not just Martin and Salvatore (Q12).<br>led_to: #A3, #A4 |
| ☐ H4<br>💡 Origination | No claim markers on steps: work is asynchronous and the team is closed (Q14).<br>led_to: #A1 |
| ☐ H5<br>🎯 Direction | Write scripts for setup steps 1 (workspace) and 2 (tools), and put them in `utils`.<br>led_to: #A5 |
| ☐ H6<br>🎯 Direction | Branch per step, `feature/anonymizer-step0` and so on, in the anonymizer plan as well.<br>led_to: #A6 |
| ☐ H7<br>🎯 Direction | Write this record, commit everything, the `utils` part on `main`. Salvatore pushes. |

## AI decisions

☐ All AI claims and minor details below are recorded accurately

| Endorse | AI decision |
| :-- | --- |
| ☐ A1 | **The design, recommendations accepted:**<br>- Q1: records in `dev-log/<member>/YYYY-MM-DD-topic.md`<br>- Q2, Q3: the developer names the component; the skill proposes the first unticked numbered step; one commit per checkbox<br>- Q4: debt and limitations per the files' own definitions, tagged with the plan step; both files allowed<br>- Q5: red → green per checkbox<br>- Q6: each plan has a `Gate:` line; no gate, no session<br>- Q8, Q15: one branch and one PR per step, `feature/<component>-step<N>`; a human merges<br>- Q9: code push → graph rebuild → record → graph report → one `dev-log` commit<br>- Q10: the skill drafts the record; the developer approves it<br>- Q11: personal-data paths are hard stops, with a staged-diff check before every commit<br>- Q16: member from `git config orchestra.member`<br>- Q17: all repositories side by side, pulled at start; `git pull --rebase` before the `dev-log` commit<br>- Q18: the existing record format plus Goal, Feature debt added, Known limitations added<br>- Q19: no plan or a finished plan → stop; plans come from design sessions<br>- Q21: tick the boxes when the PR opens, with its link<br>- Q22: a step whose predecessor is unmerged branches from it (stacked PR)<br>- Q23: warn when the step branch already exists on origin<br>depends_on: #H1, #H4 |
| ☐ A2 | **Q13, red gate:** the skill runs its own grilling round (numbered questions, each with a recommendation), not `/grill-me`, which only a user can start. After 2 rounds still red: an unpushed `wip:` commit, boxes unticked, failures under *Open questions*.<br>depends_on: #H2 |
| ☐ A3 | **Q12, Q20, distribution:** the repository copy is the source of truth; `dev-log` is a Claude Code plugin marketplace (`orchestra` plugin), invoked as `/orchestra:orchestra-dev-session`. The skill is user-invoked only (`disable-model-invocation`), so it costs nothing in other sessions.<br>depends_on: #H3 |
| ☐ A4 | Wrote `skills/orchestra-dev-session/SKILL.md` (8 phases, each ending on a *done when* line), `.claude-plugin/marketplace.json` and `plugin.json`, and a README section with one-time setup and per-session use.<br>depends_on: #H3 |
| ☐ A5 | **Setup scripts** (`utils` `aa37751`): `setup-workspace.sh` clones missing repositories next to `utils` (SSH, or `--https`) and installs the workspace `CLAUDE.md` and `.graphifyignore` from tracked copies in `utils/workspace/`, keeping a local version that differs unless `--force`. `install-tools.sh` checks or installs git, Python 3.10+, pixi, `gh` (and signs in), graphify (`graphifyy` on PyPI, plus `graphify install`), writes `.claude/settings.json` hooks with that machine's graphify path, and runs `pixi install` in `example-device`.<br>depends_on: #H5 |
| ☐ A6 | **Anonymizer plan:** a `Gate:` line (`cd example-device && pixi run test`); a step-0 box to add `test-anon` to it; step 0 merges `prototype/synthetic-record` into `main` and works on `feature/anonymizer-step0`; step 12 checks that every step's PR is merged instead of opening `feature/pass1`. Q14 keeps its wording with a dated revision note.<br>depends_on: #H6 |

<details><summary>Minor details (7)</summary>

- M1 AI: the skill's session record follows the newest record in the member's folder, so the format is not copied into the skill.
- M2 AI: `setup-workspace.sh` was run on this workspace (all present) and on an empty folder (seven repositories cloned over HTTPS). `install-tools.sh` was checked for syntax only: it installs software, so it was not run on the assistant's Linux shell.
- M3 AI: `utils` was committed to `main` through a temporary worktree, because the checkout on `prototype/synthetic-record` has an unrelated `.gitignore` change and an untracked `utils/indico_dl.py`; both were left alone. The untracked `scripts/` and `workspace/` copies were then removed from that checkout, so switching it to `main` is not blocked. They are in `aa37751`.
- M4 AI: `main` in `utils` holds only the license and README so far; the package and the Docker files are still on `prototype/synthetic-record`.
- M5 AI: graphify was reinstalled (`graphifyy`) in the assistant's shell and `graphify update .` was run; the report names nothing from uncommitted or private material.
- M6 AI: delete permission was granted for `operations-orchestra/` so git could remove its lock files and the worktree. Nothing else was deleted except the untracked copies in M3.
- M7 AI: commits use the name and e-mail from the repositories' recent commits, since the shell has no git identity. `.DS_Store` in `dev-log` was left untracked.

</details>

## Open questions
- **Push** `dev-log` `main` and `utils` `main` from Salvatore's terminal.
- **Run `install-tools.sh` once on a Mac** to confirm it end to end.
- **Each developer** sets `git config --global orchestra.member` and creates their folder in `dev-log/`.
- **Semantic graph rebuild** (`/graphify .`) for the new docs. This session ran only `graphify update .`.
- **Next task:** step 0 of the anonymizer plan, run through `/orchestra:orchestra-dev-session`.

<details><summary>Links and evidence</summary>

- H1, A1–A4 → [skills/orchestra-dev-session/SKILL.md](../skills/orchestra-dev-session/SKILL.md), [README.md](../README.md), `.claude-plugin/`
- A5 → utils `aa37751` (`scripts/setup-workspace.sh`, `scripts/install-tools.sh`, `workspace/`)
- A6 → [anonymizer/dev-plan.md](../anonymizer/dev-plan.md)
- graph → [2026-12-01-graph-report.md](2026-12-01-graph-report.md)
</details>

<details><summary>Record details</summary>

| Field | Value |
| --- | --- |
| claudoperation | 0.3 |
| session | 2026-12-01-dev-session-skill |
| member | salvatore |
| product | dev-log (skill, marketplace, README, anonymizer plan), utils (setup scripts) |
| product_type | process |
| span | 2026-12-01 |
| approval | individual |
</details>
