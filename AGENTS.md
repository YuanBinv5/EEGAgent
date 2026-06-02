# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project status

This repository is currently a **skeleton**: the only tracked file besides `.git` is `README.md` (`# EEGAgent`). There is no application source, dependency manifest (`package.json`, `pyproject.toml`, `requirements.txt`, etc.), Docker/Compose config, CI workflow, or test suite on `main`.

When application code lands, re-scan the repo for manifests and update this file with concrete lint/test/run commands.

## Cursor Cloud specific instructions

### VM update script

The startup update script is a no-op (`true`) because there are no project dependencies to install yet.

### Services

| Service | Status |
|---------|--------|
| Application / API / UI | **Not present** — nothing to start |
| Database / Redis / Docker Compose | **Not configured** |

### What works today

- **Git**: clone, fetch, and branch operations against `origin` (`main` only).
- **Host tooling** (available on the Cloud VM for future work): Git, Node.js (via nvm), npm, Python 3.

### Lint / test / build / run

Not applicable until manifests and entrypoints exist. After code is added, prefer commands documented in `README.md` or package scripts; otherwise discover from `package.json`, `Makefile`, `pyproject.toml`, or `docker-compose.yml`.

### Gotchas

- Do not assume a monorepo or hidden packages — `git ls-tree -r HEAD` currently lists only `README.md`.
- The public name "EEGAgent" may refer to the research framework on [arXiv](https://arxiv.org/abs/2511.09947); this GitHub repo does not yet contain that implementation.
