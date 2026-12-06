# AGENTS.md

Guidance for AI agents working in this repository.

## Project

ML coursework repo (MMU). Tutorials live in `tut/`, the coursework project in
`project/` (a separate repo — see below), reusable package code in `src/ml/`.
Python 3.14, managed with **uv** inside a **devenv** (Nix) shell.

## Environment & commands

- Enter the env: `devenv shell` (direnv auto-loads it).
- The `devenv` CLI is not installed system-wide. Use `nix-shell -p devenv`
  (pre-approved by the owner), then `devenv shell` inside it.
- Dependencies: **uv only** — `uv add <pkg>`, `uv sync`, run via `uv run <cmd>`.
  Never `pip install`; never edit `uv.lock` by hand.
- JupyterLab: run the `lab` script (→ `uv run jupyter lab --no-browser`).
- Lint/format: `ruff check` / `ruff format` (provided by devenv).
- Missing system tool? Ask permission before `nix-shell -p <pkg>`.

## Repo layout

- `tut/tN/` — week N tutorial: notebooks plus their datasets (CSV/images).
  New tutorial work goes in the matching `tN/` folder.
- `tut/*.zip` — original course material. Read-only; extract, don't modify.
- `project/` — **git submodule**: an independent repo with its own
  `AGENTS.md` and human collaborators.
  - Do not modify it from root-level work unless explicitly asked.
  - When working inside it, **its own AGENTS.md takes precedence** over this file.
- `src/ml/` — importable package (uv build backend). Keep notebook-only
  experiments out of here unless they are meant to be reused.

## Notebook rules

- Keep existing cell outputs; never clear or re-run whole notebooks unless
  explicitly asked.
- Minimal, targeted edits; preserve cell order and existing structure.
- Data paths relative to the notebook's own folder.
- Prefer the existing stack: pandas, scikit-learn, seaborn, kneed.

## Code style

- Type hints on new functions; follow the surrounding style.
- Run ruff on changed Python files before finishing.

## Working with others

Other agents and humans may work in this repo concurrently.

- Check `git status` / diff before editing.
- Treat unfamiliar changes as someone else's work — never revert or overwrite
  them.
- Keep edits minimal and scoped to the task.

## Git & safety

- **Root repo:** each agent commits under its own per-repo identity; never
  touch global git config.
- **`project/` (shared repo):** commits are authored by the human owner.
  When an agent contributes, add a `Co-authored-by:` trailer identifying
  itself — e.g. `Co-authored-by: A-chan <noreply@opencode.ai>`
- Shared-repo etiquette: no force-push, no rewriting shared history, follow
  the sub-repo's own conventions.
- Never commit submodule contents from the root repo — only the gitlink
  pointer, and only when asked.
- Don't commit `.venv/`, `.devenv/`, `.direnv/` (already gitignored).
- Don't modify raw datasets or the tutorial zips.
- Ask before adding heavy dependencies (e.g. torch, tensorflow).

## 0rwx badge convention

READMEs (root and `project/`) may carry a [0rwx](https://0rwx.com) AI-usage
badge: `AI:0` handmade, `AI:R` AI-inspired, `AI:W` AI collaboration,
`AI:X` AI-made.

- Agents must **never remove or downgrade** the badge.
- Keep it honest: agent-written code means the work is at least **AI:W**.
- Editing READMEs/badges is the human's job — agents leave them alone.
