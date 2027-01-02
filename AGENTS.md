# AGENTS.md

This repository is part of **Flight Wall v2**, a multi-repo project built by
humans and agents. This file is the cross-repo map; keep it current. Canonical
shared text: fw-gsd
[docs/agents-md-template.md](https://github.com/tempest-concorde/fw-gsd/blob/main/docs/agents-md-template.md).

## This repo

**fw-os** — Fedora bootc application OS image: GPIO, quadlets, ADS-B feeder
containers (readsb/fr24feed/status), cert renewal, secret sync. CI:
`.github/workflows/ci.yml`, `adsb-images.yml`; tests in `tests/`.

## Repo map

| Repo | Role | Owns |
|------|------|------|
| [fw-gsd](https://github.com/tempest-concorde/fw-gsd) | Planning hub (Spec Kit) | Specs, plans, tasks, constitution, status |
| [fedora-bootc-pi](https://github.com/tempest-concorde/fedora-bootc-pi) | Platform image | Fedora bootc base: Tailscale, WiFi, node-exporter |
| [fw-os](https://github.com/tempest-concorde/fw-os) | Application OS image | GPIO, quadlets, ADS-B feeder containers, cert renewal, secrets |
| [fw-app](https://github.com/tempest-concorde/fw-app) | Application | Go REST API, auth, LED control, web UI |
| [fw-cicd](https://github.com/tempest-concorde/fw-cicd) | CI/CD library | Reusable workflows, digest-sync, baseline-audit, signing |

## Planning: Spec Kit, not GSD

- All planning lives in **fw-gsd** under `specs/NNN-*/` (Spec Kit). The legacy
  GSD system (`.planning/`) is frozen — do not create or follow GSD artifacts.
- Authority order: the fw-gsd constitution
  (https://github.com/tempest-concorde/fw-gsd/blob/main/.specify/memory/constitution.md)
  → specs → plans → tasks. Current status:
  https://github.com/tempest-concorde/fw-gsd/blob/main/current_status.md
- **fw-gsd is private**: fullsend agents cannot read it at run time. This
  AGENTS.md carries the cross-repo context; paste any relevant fw-gsd
  spec/plan/constitution excerpt into the issue when filing. Never make a
  fw-gsd link the only source of task context.

## Implementation: fullsend by default

- Component repos are implemented by **fullsend** agents by default: an issue in
  the owning repo → fullsend code agent → pull request → human merge.
- All changes land via pull request with Conventional Commits; a human merges.
  Never push to `main` in a component repo.
- Baseline agent working agreements: `docs/agents-scaffold.md`.

## Issue routing (fullsend is repo-scoped)

Route issues to the repo that owns the affected code — not in the repo where you
found the problem:

- **Fullsend agents**: do not run `gh issue create` — the sandbox's GitHub
  access is read-only. Route cross-repo work through triage `split` /
  prerequisite creation, which may target the other public Flight Wall repos.
  Cross-repo `move` is unreliable (the destination cross-link fails with
  repo-scoped tokens); a human transfers misfiled issues with
  `gh issue transfer`. fw-gsd is
  private and operator-driven: draft the issue in a comment for a human to
  file.
- **Humans / local agent sessions**:

      gh issue create -R tempest-concorde/<repo> --title "..." --body "..."

- Spec/plan/task/constitution gaps → fw-gsd (a human files it)
- Base image, Tailscale, WiFi, node-exporter → fedora-bootc-pi
- Quadlets, ADS-B containers, secrets, cert renewal, OS build → fw-os
- API, auth, LED control, web UI, Go module vulns → fw-app
- Reusable workflows, digest-sync, baseline-audit, signing → fw-cicd