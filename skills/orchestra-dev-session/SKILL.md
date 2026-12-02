---
name: orchestra-dev-session
description: One Operations Orchestra development session — implement one step of a component's dev plan, test-first, through PR, graph rebuild and session record.
disable-model-invocation: true
---

# Orchestra dev session

One session = one numbered step of one `dev-log/<component>/dev-plan.md`. Each phase ends on its **done when** line; reach it before starting the next phase.

Paths are relative to the workspace root `operations-orchestra/`, which holds every repository side by side (`dev-log/`, `anonymizer/`, `utils/`, `example-device/`, …). Run git, graphify and the gate wherever that checkout lives: the developer's own shell, or the shell on their linked computer.

## Install and start

The skill ships as the `orchestra` plugin in the `dev-log/` repository (`.claude-plugin/marketplace.json` names the marketplace `operations-orchestra`). Install it once per machine, from Claude Code:

```
/plugin marketplace add <workspace root>/dev-log
/plugin install orchestra@operations-orchestra
```

Then `/reload-plugins` (or restart Claude Code). The skill is set to `disable-model-invocation`, so Claude cannot start it: the developer types it, naming the component and step, e.g. `/orchestra:orchestra-dev-session anonymizer step 1 (Types)`. A session told to "run the dev session" asks the developer to type that line.

Member: `git config --global orchestra.member <name>` (phase 1 asks when it is unset).

## Where to run the session (recommendation)

Run the session in **Claude Code in the developer's own terminal**, from the workspace root. That shell already has what the skill needs: Docker for the gate, SSH to GitHub, `gh`, the developer's git identity, pixi and graphify. Every phase then runs end to end; the developer only approves the step and the record.

Other setups work, but with manual steps. A cloud session linked to the computer, for example, runs in a shell without Docker, SSH or `gh`: the developer runs the gate, pushes and opens the PRs. When the session starts in such a shell, say so in the first reply, list the phases the developer will do by hand, and recommend restarting in Claude Code in their terminal. Then carry on if they prefer.

## Guardrails (every phase)

The personal-data rules in `operations-orchestra/CLAUDE.md` bind this session. You are a hosted model, so in practice:

- Work from synthetic data only: `*.example.yaml` files and fixtures you write yourself. Leave unread and unopened `$ORCHESTRA_SHIFTLIST`, `shiftlist/`, `people.yaml`, `people.overlay.yaml`, `audit/` and `example-device/planning/`.
- **Staged-diff check** before every commit in any repository: `git diff --cached --name-only` lists none of those paths, and the staged diff contains no real person's name, login or e-mail. A hit stops the commit; tell the developer.
- **Authorship:** list the developer as the git author and committer of every commit, with Claude as co-author: end each message with a `Co-Authored-By: Claude …` trailer. Take the developer's name and e-mail from their git config, or from their own commits in that repository when the session's shell has none (`git log -1 --format='%an <%ae>'`), and pass them as `GIT_AUTHOR_NAME`/`GIT_AUTHOR_EMAIL`/`GIT_COMMITTER_NAME`/`GIT_COMMITTER_EMAIL`. Never commit as a generic or bot identity.
- Explore code through the graph first: `graphify query`, `graphify explain`, `graphify path`, `graphify section`. Read raw files only for lines the graph located.

## Where tests and the gate run

Run every test and the plan's `Gate:` command inside the Docker image `operations-orchestra:latest` (built by `utils/Dockerfile` from `example-device/pixi.lock`), not in a local pixi or Python environment. The image has no pixi, so `pixi run <task>` becomes the task's command from `example-device/pixi.toml` (`test` → `pytest -q`, `test-anon` → `pytest ../anonymizer/tests`). Mount the working tree read-only over a separate path so the image's own environment stays visible, and put the mounted repositories first on `PYTHONPATH`. From the workspace root:

```bash
docker run --rm --read-only --tmpfs /tmp --network none \
  -v "$PWD":/work:ro --entrypoint bash operations-orchestra:latest -c '
    source /opt/orchestra/shell-hook.sh
    export PYTHONPATH=/work/utils:/work/aggregator:/work/anonymizer:/work/summarizer:/work/sparsifier:/work/orchestrator:/work/example-device
    cd /work/example-device
    pytest -q -p no:cacheprovider && pytest -q -p no:cacheprovider ../anonymizer/tests'
```

- Mount nothing else: no shift list, people directory or audit folder. Tests use synthetic fixtures only.
- `example-device/pixi.lock` changed on the branch → rebuild first: `docker build -f utils/Dockerfile -t operations-orchestra:latest .`
- The session's shell cannot reach Docker (no `docker` client or socket, e.g. a cloud session on a linked computer) → say so at once. While implementing, run the tests in a pixi environment solved from the same `pixi.lock` (`pixi run --frozen`, with `detached-environments` set so the developer's own `.pixi/envs` is left alone), and label every such result *provisional*. The gate counts as green only after the developer has run the command above and reported green.

## 1. Start

1. Member: `git config --get orchestra.member`. Unset → ask the developer for their `dev-log/` folder name and give them `git config --global orchestra.member <name>`. Use only this value as `<member>`.
2. Layout: every repository the plan touches, plus `dev-log/`, exists under the workspace root. Missing → stop and say which.
3. `git pull` in every repository under the workspace root.
4. Graph: `graphify-out/graph.json` missing → run `/graphify .` once (LLM cost; say so first).

**Done when:** member known, repositories present and pulled, graph present.

## 2. Pick the step

1. Ask which component. Read `dev-log/<component>/dev-plan.md` (decisions tables included: they bind the implementation).
2. Stop, and say a plan comes from a separate design session, when the plan is missing, every step is ticked, or the plan has no `Gate:` line.
3. Propose the first numbered step with an unticked box. Mention earlier steps that are only partly ticked.
4. Branch check: `git ls-remote --heads origin feature/<component>-step<N>` in the component repo. Present → warn with its last commit's author and date; ask: continue on it, or pick the next step.
5. Wait for the developer's OK.

**Done when:** the developer has approved one step `N`.

## 3. Branch

- Base: `main`, unless step `N-1` has an unmerged PR; then base on `feature/<component>-step<N-1>` (stacked). Step `N-1` has a box ticked but no pushed branch → stop and tell the developer.
- Create `feature/<component>-step<N>` in every repository the step changes.

**Done when:** the step branch is checked out.

## 4. Implement, red → green

For each checkbox in the step, in order:

1. Write the test first and run it: it goes **red** for the right reason.
2. Write the smallest code that turns it **green**.
3. Staged-diff check, then one commit per checkbox, message naming the step and box.

While implementing, log as you go (edit the shared files in `dev-log/`, under the component's section, using each file's own definition at its top):

- **Feature debt** (`dev-log/feature-debt.md`): a shortcut or unbuilt feature we intend to pay back. Needs a *Pay back:* line.
- **Known limitation** (`dev-log/known-limitations.md`): behaviour a user of the output must know about.
- An item can belong in both. Tag every entry with its source: `*(<component> dev-plan step N)*`.

**Done when:** every box of the step has a test that went red then green, and a commit.

## 5. Gate

Run exactly the plan's `Gate:` command, in the image (see *Where tests and the gate run*).

- **Green** → phase 6.
- **Red** → pause. Run a **grilling round** with the developer: number each question about the failure (what the test expects, what the design decided, what to change), give your recommended answer under each, and wait for answers. Apply them, run the gate again.
- Still red after **2 grilling rounds** → stop coding. Commit the work as `wip: <step>` on the step branch and leave it **unpushed**. Leave the step's boxes unticked. Skip phase 6 and go to phase 7, listing the failing tests under *Open questions*.

**Done when:** the gate is green, or the 2-round limit was reached.

## 6. Push, PR, graph

1. Push the step branch.
2. **Write the PR message for each changed repository, unasked**, and show it to the developer in the reply:
   - Title: `<component> step <N>: <step heading>`, e.g. `anonymizer step 0: Repository setup`.
   - Body, in this order: *Summary* (one or two sentences: which plan step, what it delivers); *Plan boxes* (each box this repository covers, as a ticked checklist, with its commit hash); *Tests* (what was added, red → green, and the gate result with where it ran: image or provisional); *Feature debt / known limitations added* (or "None"); *Related PRs* (the other repositories' PRs for the same step, and `Depends on <repo>#<n> — merge that first` when stacked); *Before merging* (anything the reviewer must do first, e.g. push `main` when the session fast-forwarded it). End with the attribution lines from the system reminder, if any.
   - Repeat the staged-diff check on the body: no real name, login or e-mail.
3. `gh pr create --title … --body-file …` in each changed repository: base `main`, or the previous step branch when stacked (GitHub retargets it to `main` when that one merges). Merging is for a human reviewer. When the session cannot push or has no `gh`, the developer opens the PRs with the messages from item 2.
4. Rebuild the graph from the workspace root: `graphify update .` (code only); `/graphify .` if docs changed; add `--force` if files moved or were deleted.

**Done when:** each PR has a message and a URL (or the developer has the messages to open them), and the graph is rebuilt.

## 7. Session record

1. Draft `dev-log/<member>/YYYY-MM-DD-<component>-step<N>-<slug>.md` in the format of the newest record in `dev-log/<member>/` (or any member's, if it is the first): title `# <Member>: <topic>`, the human-decisions table, the AI-decisions table, minor details, and *Links and evidence* in a `<details>` block. Add these sections: **Goal** (plan + step), **Feature debt added**, **Known limitations added**. *Open questions* carries every grilling decision still unsettled and any red tests.
2. Show the draft to the developer; apply their edits.

**Done when:** the developer approves the record.

## 8. dev-log commit

1. Copy `graphify-out/GRAPH_REPORT.md` to `dev-log/<member>/YYYY-MM-DD-graph-report.md` (overwrite if present). Link it from *Links and evidence*: `- graph → [YYYY-MM-DD-graph-report.md](YYYY-MM-DD-graph-report.md)`.
2. Gate green → tick the step's boxes in the plan and append the PR to the step heading, e.g. `### 2. People — PR operations-orchestra/anonymizer#12`.
3. In `dev-log/`: `git pull --rebase`, resolve conflicts in the shared files by keeping both sides' entries, run the staged-diff check (and confirm the graph report names nothing from private or uncommitted material), then **one commit**: the record, the graph report, the plan, `feature-debt.md`, `known-limitations.md`. Push.
4. Commit nothing else from `graphify-out/` anywhere.

**Done when:** the dev-log commit is pushed. Give the developer the PR URLs and the record path, then end the session.
