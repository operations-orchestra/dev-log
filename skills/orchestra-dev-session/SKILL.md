---
name: orchestra-dev-session
description: One Operations Orchestra development session — implement one step of a component's dev plan, test-first, through PR, graph rebuild and session record.
disable-model-invocation: true
---

# Orchestra dev session

One session = one numbered step of one `dev-log/<component>/dev-plan.md`. Each phase ends on its **done when** line; reach it before starting the next phase.

Paths are relative to the workspace root `operations-orchestra/`, which holds every repository side by side (`dev-log/`, `anonymizer/`, `utils/`, `example-device/`, …). Run git, graphify and the gate wherever that checkout lives: the developer's own shell, or the shell on their linked computer.

## Guardrails (every phase)

The personal-data rules in `operations-orchestra/CLAUDE.md` bind this session. You are a hosted model, so in practice:

- Work from synthetic data only: `*.example.yaml` files and fixtures you write yourself. Leave unread and unopened `$ORCHESTRA_SHIFTLIST`, `shiftlist/`, `people.yaml`, `people.overlay.yaml`, `audit/` and `example-device/planning/`.
- **Staged-diff check** before every commit in any repository: `git diff --cached --name-only` lists none of those paths, and the staged diff contains no real person's name, login or e-mail. A hit stops the commit; tell the developer.
- Explore code through the graph first: `graphify query`, `graphify explain`, `graphify path`, `graphify section`. Read raw files only for lines the graph located.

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

Run exactly the plan's `Gate:` command.

- **Green** → phase 6.
- **Red** → pause. Run a **grilling round** with the developer: number each question about the failure (what the test expects, what the design decided, what to change), give your recommended answer under each, and wait for answers. Apply them, run the gate again.
- Still red after **2 grilling rounds** → stop coding. Commit the work as `wip: <step>` on the step branch and leave it **unpushed**. Leave the step's boxes unticked. Skip phase 6 and go to phase 7, listing the failing tests under *Open questions*.

**Done when:** the gate is green, or the 2-round limit was reached.

## 6. Push, PR, graph

1. Push the step branch.
2. `gh pr create` in each changed repository: base `main`, or the previous step branch when stacked (GitHub retargets it to `main` when that one merges). Body: the step, its boxes, debt and limitations added, and `Depends on <repo>#<n> — merge that first` when stacked. Merging is for a human reviewer.
3. Rebuild the graph from the workspace root: `graphify update .` (code only); `/graphify .` if docs changed; add `--force` if files moved or were deleted.

**Done when:** each PR has a URL and the graph is rebuilt.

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
