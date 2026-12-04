---
name: orchestra-dev-session
description: One Operations Orchestra development session. Use when the developer says "start step N in plan Y" (or "do step N of the <component> plan", "next step of the anonymizer plan") — implements that step of dev-log/<component>/dev-plan.md (or dev-plan-<name>.md for "plan <component>/<name>") test-first, runs the gate, rebuilds the graph, ticks the plan, summarises the session, and pushes and opens PRs only after the developer approves. A human merges.
---

# Orchestra dev session

One session = one numbered step of one plan in `dev-log/<component>/` (`dev-plan.md`, or `dev-plan-<name>.md` when the component has several), started by the developer's request ("start step 2 in plan anonymizer"). Each phase ends on its **done when** line; reach it before starting the next phase.

**One approval, at the end.** The request itself authorises the work: implement, test, gate, graph, plan update, session record, all local. Nothing is pushed, and no PR is opened, until the developer approves the summary in phase 6. A human merges every PR; never merge.

The session stops before the end only for these:
- the plan is missing, fully ticked, has no `Gate:` line, or the requested step does not exist (phase 2);
- the step's branch already exists on GitHub (phase 2);
- a staged-diff check hits (any commit);
- the gate is red (phase 4).

Paths are relative to the workspace root `operations-orchestra/`, which holds every repository side by side (`dev-log/`, `anonymizer/`, `utils/`, `example-device/`, …). Run git, graphify and the gate wherever that checkout lives: the developer's own shell, or the shell on their linked computer.

## Install and start

The skill ships as the `orchestra` plugin in the `dev-log/` repository (`.claude-plugin/marketplace.json` names the marketplace `operations-orchestra`). Install it once per machine, from Claude Code:

```
/plugin marketplace add <workspace root>/dev-log
/plugin install orchestra@operations-orchestra
```

Then `/reload-plugins` (or restart Claude Code). Start a session in plain words, e.g. "Start step 2 in plan anonymizer", or with `/orchestra:orchestra-dev-session anonymizer step 2`.

Member: `git config --global orchestra.member <name>`. When it is unset, phase 1 derives it (see there).

## Where to run the session (recommendation)

Run the session in **Claude Code in the developer's own terminal**, from the workspace root. That shell already has what the skill needs: Docker for the gate, SSH to GitHub, `gh`, the developer's git identity, pixi and graphify. Every phase then runs end to end; the developer approves once, at the end.

Other setups work, but with manual steps. A cloud session linked to the computer, for example, runs in a shell without Docker, SSH or `gh`: the developer runs the gate, pushes and opens the PRs. When the session starts in such a shell, say so in the first reply, list the phases the developer will do by hand, and recommend restarting in Claude Code in their terminal. Then carry on if they prefer.

## Guardrails (every phase)

The personal-data rules in `operations-orchestra/CLAUDE.md` bind this session. You are a hosted model, so in practice:

- Work from synthetic data only: `*.example.yaml` files and fixtures you write yourself. Leave unread and unopened `$ORCHESTRA_SHIFTLIST`, `shiftlist/`, `people.yaml`, `people.overlay.yaml`, `audit/` and `example-device/planning/`.
- **Staged-diff check** before every commit in any repository: `git diff --cached --name-only` lists none of those paths, and the staged diff contains no real person's name, login or e-mail. Synthetic addresses on the reserved `example.org`, `example.com` and `example.net` domains are allowed. Any other hit stops the commit; tell the developer.
- **Authorship:** list the developer as the git author and committer of every commit, with Claude as co-author: end each message with a `Co-Authored-By: Claude …` trailer. Take the developer's name and e-mail from their git config, or from their own commits in that repository when the session's shell has none (`git log -1 --format='%an <%ae>'`), and pass them as `GIT_AUTHOR_NAME`/`GIT_AUTHOR_EMAIL`/`GIT_COMMITTER_NAME`/`GIT_COMMITTER_EMAIL`. Never commit as a generic or bot identity.
- Explore code through the graph first: `graphify query`, `graphify explain`, `graphify path`. Read raw files only for lines the graph located. The graph holds code only, so read plans, design docs and records directly.

## Where tests and the gate run

Run every test and the plan's `Gate:` command inside the Docker image `operations-orchestra:latest` (built by `utils/Dockerfile` from `example-device/pixi.lock`), not in a local pixi or Python environment. The image has no pixi, so `pixi run <task>` becomes the task's command from `example-device/pixi.toml` (`test` → `pytest -q`, `test-anon` → `pytest ../anonymizer/tests`). Mount the working tree read-only over a separate path so the image's own environment stays visible, and put the mounted repositories first on `PYTHONPATH`. From the workspace root:

```bash
docker run --rm --read-only --tmpfs /tmp --network none \
  -v "$PWD":/work:ro --entrypoint bash operations-orchestra:latest -c '
    source /opt/orchestra/shell-hook.sh
    export PYTHONPATH=/work/record:/work/utils:/work/aggregator:/work/anonymizer:/work/summarizer:/work/sparsifier:/work/orchestrator:/work/example-device
    cd /work/example-device
    pytest -q -p no:cacheprovider && pytest -q -p no:cacheprovider ../anonymizer/tests'
```

- Mount nothing else: no shift list, people directory or audit folder. Tests use synthetic fixtures only.
- `example-device/pixi.lock` changed on the branch → rebuild first: `docker build -f utils/Dockerfile -t operations-orchestra:latest .`
- The session's shell cannot reach Docker (no `docker` client or socket, e.g. a cloud session on a linked computer) → say so at once. While implementing, run the tests in a pixi environment solved from the same `pixi.lock` (`pixi run --frozen`, with `detached-environments` set so the developer's own `.pixi/envs` is left alone), and label every such result *provisional*. The gate counts as green only after the developer has run the command above and reported green.

## 1. Start

1. Member: `git config --get orchestra.member`. Unset → take the `dev-log/` folder whose name matches the developer's `git config user.name` (first name, lower case, e.g. `salvatore`). Say which one you used in the summary, and give the developer `git config --global orchestra.member <name>`. No folder matches → ask (the one question allowed here).
2. Layout: every repository the plan touches, plus `dev-log/`, exists under the workspace root. Missing → stop and say which.
3. `git pull` in every repository under the workspace root.
4. Graph: `graphify-out/graph.json` missing → build it with `graphify update .` (code only, no LLM cost).

**Done when:** member known, repositories present and pulled, graph present.

## 2. Pick the step

The developer's request names the plan and the step: "start step N in plan Y". No separate approval: the request is the approval.

**Plan names.** A component with one plan is named by the component (`plan anonymizer` → `dev-log/anonymizer/dev-plan.md`). A component with several plans is named `<component>/<name>` (`plan summarizer/text` → `dev-log/summarizer/dev-plan-text.md`). Below, `<plan>` is `<component>` or `<component>-<name>` (e.g. `summarizer-text`): it names the branch, the session record and the PR title. Step numbers may carry a letter (`9a`, `9b`); `N-1` is the step listed just before.

1. Read the plan file (`dev-log/<component>/dev-plan.md` or `dev-plan-<name>.md`; decisions tables included: they bind the implementation).
2. Stop, and say a plan comes from a separate design session, when the plan is missing, every step is ticked, or the plan has no `Gate:` line. Stop also when step `N` does not exist or is already ticked.
3. No step number given ("the next step of plan Y") → take the first step with an unticked box and say which in the first reply.
4. Mention earlier steps that are only partly ticked, then carry on.
5. Branch check: `git ls-remote --heads origin feature/<plan>-step<N>` in the component repo. Present → **stop**: give its last commit's author and date, and ask: continue on it, or pick another step.

**Done when:** step `N` is known and no one else's branch is in the way.

## 3. Branch

- Base: `main`, unless step `N-1` has an unmerged PR; then base on `feature/<plan>-step<N-1>` (stacked). Step `N-1` has a box ticked but no pushed branch → stop and tell the developer.
- In every repository the step changes: check out the base, pull it, and create `feature/<plan>-step<N>`.

**Done when:** the step branch is checked out.

## 4. Implement, red → green, gate

For each checkbox in the step, in order:

1. Write the test first and run it: it goes **red** for the right reason.
2. Write the smallest code that turns it **green**.
3. Staged-diff check, then one **local** commit per checkbox, message naming the step and box.

While implementing, log as you go (edit the shared files in `dev-log/`, under the component's section, using each file's own definition at its top):

- **Feature debt** (`dev-log/feature-debt.md`): a shortcut or unbuilt feature we intend to pay back. Needs a *Pay back:* line.
- **Known limitation** (`dev-log/known-limitations.md`): behaviour a user of the output must know about.
- An item can belong in both. Tag every entry with its source: `*(<component> dev-plan step N)*`.

A design question the plan and its decisions tables do not settle → pick the answer that keeps later steps simplest, note it as an AI decision, and list it in the summary under *Decisions to confirm*. Do not stop for it.

Then run exactly the plan's `Gate:` command, in the image (see *Where tests and the gate run*).

- **Green** → phase 5.
- **Red** → pause. Run a **grilling round** with the developer: number each question about the failure (what the test expects, what the design decided, what to change), give your recommended answer under each, and wait for answers. Apply them, run the gate again.
- Still red after **2 grilling rounds** → stop coding. Commit the work as `wip: <step>` on the step branch, leave the step's boxes unticked, and go to phase 5 with the failing tests under *Open questions*. The branch stays unpushed whatever the developer answers in phase 6.

**Done when:** every box has a test that went red then green and a commit, and the gate is green (or the 2-round limit was reached).

## 5. Graph, plan, record, summary (all local)

1. Rebuild the graph from the workspace root: `graphify update .` (add `--force` if files moved or were deleted). The graph holds **code only**: `.graphifyignore` keeps out docs, data and config. Never run `/graphify .`, which extracts docs with an LLM.
2. Copy `graphify-out/GRAPH_REPORT.md` to `dev-log/<member>/YYYY-MM-DD-graph-report.md` (overwrite if present), and check it names nothing from private or uncommitted material.
3. Gate green → tick the step's boxes in the plan. The PR reference in the step heading is added in phase 7, once the PR exists.
4. Draft the session record `dev-log/<member>/YYYY-MM-DD-<plan>-step<N>-<slug>.md` in the format of the newest record in `dev-log/<member>/` (or any member's, if it is the first): title `# <Member>: <topic>`, the human-decisions table, the AI-decisions table, minor details, and *Links and evidence* in a `<details>` block, with `- graph → [YYYY-MM-DD-graph-report.md](YYYY-MM-DD-graph-report.md)`. Add these sections: **Goal** (plan + step), **Feature debt added**, **Known limitations added**. *Open questions* carries every grilling decision still unsettled and any red tests. Use `PR → (opened on approval)` as a placeholder.
5. Draft the PR message for each changed repository:
   - Title: `<plan> step <N>: <step heading>`, e.g. `anonymizer step 0: Repository setup`, `summarizer-text step 1: New record repository`.
   - Body, in this order: *Summary* (one or two sentences: which plan step, what it delivers); *Plan boxes* (each box this repository covers, as a ticked checklist, with its commit hash); *Tests* (what was added, red → green, and the gate result with where it ran: image or provisional); *Design notes for the reviewer* (the AI decisions a reviewer should check); *Feature debt / known limitations added* (or "None"); *Related PRs* (the other repositories' PRs for the same step, and `Depends on <repo>#<n> — merge that first` when stacked); *Before merging* (anything the reviewer must do first). End with the attribution lines from the system reminder, if any.
   - Staged-diff check on the body: no real name, login or e-mail.

**Done when:** graph, report, plan, record and PR messages are ready locally; nothing is pushed.

## 6. Summary and approval

Give the developer **one** summary, then ask whether it is okay to push:

- the step and what it delivers, with one line per box and its commit;
- the gate result and where it ran;
- *Decisions to confirm*: the AI decisions the plan did not settle;
- feature debt and known limitations added;
- what will be pushed: the step branch(es), the PR(s) that will be opened (titles), and the dev-log commit (record, graph report, plan, debt and limitation files);
- the paths of the record draft and the PR message files, for the developer to read in full.

Then wait.

- **Okay** → phase 7.
- **Changes asked** → apply them. When code changes, test-first again and rerun the gate. Show what changed, and ask again.
- **Gate was red** (2-round limit) → push nothing. Commit the dev-log record locally only if the developer asks, and end the session.

**Done when:** the developer has said okay.

## 7. Push, PRs, dev-log

1. Push each step branch.
2. `gh pr create --title … --body-file …` in each changed repository: base `main`, or the previous step branch when stacked (GitHub retargets it to `main` when that one merges). Never merge.
3. Fill in the PR URLs: the step heading in the plan (e.g. `### 2. People — PR operations-orchestra/anonymizer#12`), and the record's *Links and evidence* in place of the placeholder.
4. In `dev-log/`: stage the record, the graph report, the plan, `feature-debt.md` and `known-limitations.md`; staged-diff check; **commit**, then `git pull --rebase` (resolve conflicts in the shared files by keeping both sides' entries), then push. Commit before pulling, so no stash is needed.
5. Commit nothing else from `graphify-out/` anywhere.

When the session cannot push or has no `gh`, give the developer the PR messages and the commands instead.

**Done when:** the step branches and the dev-log commit are pushed and each PR has a URL. Give the developer the PR URLs and the record path, then end the session.
