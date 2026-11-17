# Getting started

## Prerequisites

You need five things on your machine. Everything else (Python, packages, the RL stack) lives inside the dev container, so you don't install it yourself.

- **Git.** To clone the repo and commit. Set your name and email once (`git config --global user.name ...` / `user.email ...`), since the container reuses them.
- **Docker.** Docker Desktop on Windows and macOS, Docker Engine on Linux. It has to be *running* before you open the project.
- **VS Code with the Dev Containers extension** (`ms-vscode-remote.remote-containers`). This is what builds the container and connects the editor to it.
- **WSL, if you're on Windows.** Install Ubuntu through WSL, turn on WSL integration in Docker Desktop, and clone the repo *inside* WSL (`~/...`, not `/mnt/c/...`). File access across that boundary is painfully slow.
- **uv** comes with the container, so you don't install it. Still worth knowing what it is: it's our package manager. `pyproject.toml` says what we depend on, `uv.lock` pins exact versions, and the two are always committed together.

Then:

1. Clone the repo, open the folder in VS Code (from WSL on Windows).
2. Follow [Quickstart (from README)](https://github.com/Industrial-Data-Science-AGH/smart-grid#quickstart-for-development).

## Contributing guidelines

### Where your code goes

- **Learning and experiments:** `sandboxes/<imie>/<some_feat>/`.
- **Shared, reusable code:** `src/core/`, through a pull request.

**Imports go one way only:** sandboxes import from `core`, never the other way around, and never from someone else's sandbox. If you want something from another sandbox, that's the signal it should move into `core`. Make a PR that promotes it, and then everyone imports it from there.

Also: don't name sandbox files after packages (`core.py`, `grid2op.py`, `env.py`). Python will happily import your file instead of the real thing.

### Branches

Branches are named after the feature they hold, not after people, unless they are specifically for learning/experimenting. Once ready to work on a feature, change the branch. Transition into core is just the very last step.: `feat/scenario-pack`, `fix/heuristic-reward`, `docs/decision-refactor`. That also means **branches can be shared**: if two of you work on the scenario pack, you both push to `feat/scenario-pack`.

### The everyday loop

```bash
# 1. start from an up-to-date main
git switch main
git pull --ff-only              # fails loudly if your main has diverged: good, ask before forcing anything

# 2. go to your feature branch (create it with -c the first time)
git switch -c feat/my-feature   # or: git switch feat/my-feature

# 3. work, then commit
git add <files>                 # prefer explicit files over `git add -A`
git commit -m "feat: short description of what changed" 
# or better yet setup vscode as the commit message editor:
# git config --global core.editor "code --wait"

# 4. pick up your teammates' commits on the same branch
git pull --rebase

# 5. bring in what landed on main meanwhile
git fetch
git merge origin/main           # merge, NOT rebase: the branch is shared, so we don't rewrite its history

# 6. publish
git push
```

Why merge `main` in instead of rebasing onto it? Rebasing rewrites commits, and on a shared branch that breaks everyone else's copy. `pull --rebase` in step 4 is fine because it only replays *your* unpushed commits.

### Pull requests

When the feature is ready (or ready enough for feedback), open a PR into `main`:

- **From the web UI:** push the branch, GitHub shows a "Compare & pull request" banner. Easiest option.
- **From the terminal with `gh` (GitHub CLI):** `gh pr create --fill-verbose` uses your commit messages (titles and bodies) as the PR description, so good commit messages pay off here. `gh` isn't in the container; run it on your host.

Someone reviews it, and then it gets merged.

## Practical notes

**Issues are imperfect, and that's fine.** This is an experimental project and nobody knows the exact shape of the work in advance. If an issue is vague, wrong or outdated, say so in the issue, ask, or rewrite it. Questions are cheaper than a week spent on the wrong thing.

**Why the wiki exists.** Two reasons:

- *Permanence.* Things said on Discord or in a meeting disappear. Things written here stay, and the next person can find them.
- *Context for tools.* You may assemble context of the project by just running tools like Claude Code on the cloned wiki repository.
  
**The principle:** During discussion, we would like for everyone to be one the same page and the wiki shall serve us for that purpose. Thus, everyone is highly encouraged to:

- modify/update the wiki - preffered short reasoning in commit message (note: multiline commit messages are spliced together).
- start a discussion thread on Discord - in important cases, when the info looks wrong or otherwise off.

**The handbook and the study guide are snapshots.** The [[Handbook (Claude)|init_Handbook.md]] and the [[Starter Guide (Claude)|init_StarterGuide.md]] **were written at one moment by Claude (based on manually built context)** and the project moves on. Treat them as primers, not oracles: they get you started and show the reasoning, but they can be wrong or outdated. If something looks off, make an edit or bring it up. They also assume a high level of project maturity at points, like configured MLFlow and complete CI pipelines - take those with a grain of salt.

If we agree something there is wrong or inaccurate:

1. it gets removed from the doc (or corrected), and
2. the decision gets logged here in the wiki, under `docs/`.

These wiki decision notes can be rough: a few lines with the date, what was decided, why, and who was in the discussion. They're our internal working log. The polished, outward-facing decision records live in the code repo (`docs/decisions/`) and go through PR review; a rough note here can be promoted to one when it matters for the code.

Related to the Handbook are:

- [[Paper Notes (Handbook, Claude)|init_Handbook_paper_notes]] - notes about relevant literature.
- [[Issues Backlog (Handbook, Claude)|init_Handbook_backlog]] - issues proposed by Claude.
