# dev-log

Session records of the Operations Orchestra: what each person decided while working with an AI
assistant, what the assistant decided, and what is still open. One folder per member, one file
per session, named `YYYY-MM-DD-topic.md`.

Moved here from `example-device/sessions/` (branch `prototype/synthetic-record`) on 19 November
2026, so that records about any repository of the organization live in one place.

## Developing with Claude: the `orchestra-dev-session` skill

Every development session implements one step of a component's plan (`dev-log/<component>/dev-plan.md`), test-first, and ends with a PR, a rebuilt graph and a session record here. The skill is in [`skills/orchestra-dev-session/SKILL.md`](skills/orchestra-dev-session/SKILL.md); this repository is also a Claude Code plugin marketplace that serves it.

### One-time setup (each developer)

1. Set up the workspace: every repository side by side, plus the workspace `CLAUDE.md` and `.graphifyignore`:
   ```
   mkdir operations-orchestra && cd operations-orchestra
   git clone git@github.com:operations-orchestra/utils.git
   utils/scripts/setup-workspace.sh          # --https if you have no SSH key on GitHub
   ```
2. Install and check the tools (git, Python 3.10+, pixi, `gh` signed in, graphify and its Claude Code hooks), and build the `example-device` environment:
   ```
   utils/scripts/install-tools.sh
   ```
   Both scripts are safe to re-run. Then build the graph once, from `operations-orchestra/`: `graphify update .`. The graph holds code only; docs, data and config are kept out by `.graphifyignore`.
3. Tell the skill which folder here is yours:
   ```
   git config --global orchestra.member <your-folder-name>   # e.g. salvatore
   ```
4. Install the skill in Claude Code:
   ```
   /plugin marketplace add operations-orchestra/dev-log
   /plugin install orchestra@operations-orchestra
   ```
   To pick up changes later: `/plugin marketplace update operations-orchestra`.

### Each session

Start a fresh session in `operations-orchestra/` and say "Start step N in plan <component>" (or run `/orchestra:orchestra-dev-session <component> step N`). The session implements the step test-first, runs the gate, rebuilds the graph, ticks the plan and drafts the session record and PR messages, all locally. Then it shows you one summary and asks whether to push. On your okay it pushes, opens the PRs and commits the record to dev-log. A human merges. It stops earlier only for a red gate, a staged-diff hit, or a step whose branch already exists on GitHub (nobody claims steps, so that is how you learn someone else is on it).

### Rules the plans must follow

- Each plan has a `Gate:` line near the top: the single command that must pass before a step is pushed.
- Steps are numbered sections (`### N. Title`) with checkboxes. One session does one section on branch `feature/<component>-step<N>`, with one PR per step.
