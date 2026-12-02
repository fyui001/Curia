# Curia — Multi-Project Development Platform

## Overview

Curia is a multi-project development platform powered by Claude Code.
Applications are placed under `src/` and operated with shared processes, agents, and plugins.

## Directory Structure

```
Curia/
├── .claude/
│   ├── settings.json          # Shared settings (permissions + plugins + hooks)
│   ├── settings.local.json    # Local overrides (gitignored)
│   ├── agents/                # Custom agent definitions
│   │   ├── implementer.md     # Builds one approved task
│   │   ├── pdm.md             # PdM (user value, acceptance of real screens)
│   │   └── tech-lead.md       # Tech Lead (review against the requirements)
│   └── skills/                # Process definitions
│       ├── requirements/SKILL.md
│       ├── develop/           # SKILL.md, walk-the-screen.md
│       ├── acceptance/SKILL.md
│       └── qa/SKILL.md        # Ad-hoc execution (outside main process)
├── docs/
│   ├── templates/             # Document templates (committed)
│   └── generated/             # Generated documents (gitignored)
│       └── {project}/         # Per-project
├── src/                       # Applications (gitignored)
│   └── {project}/
│       └── CLAUDE.md          # Project-specific settings
└── README.md
```

## Project Placement Convention

Projects can be placed at any depth under `src/`.

```
src/
├── ProjectA/                  # Direct placement
├── ProjectB/                  # Direct placement
└── group/
    └── ProjectC/              # Subdirectory placement
```

### Document Linking

Project documents are referenced via symlinks from `docs/generated/{project}`.
Skills access documents through the `docs/generated/{project}/` path.

```bash
# Example: Link ProjectC documents
ln -s ../../src/group/ProjectC/docs docs/generated/ProjectC
```

### Project Configuration Convention

Each project declares its specifics in `CLAUDE.md`.
Curia's skills and agents read this CLAUDE.md and dynamically adapt their behavior.

A project may also carry a `CLAUDE.local.md` alongside it, mirroring this repository's own
`CLAUDE.md` / `CLAUDE.local.md` split:

| File | Committed | Content |
|---|---|---|
| `CLAUDE.md` | Yes | Only what makes sense to a standalone clone of that repository |
| `CLAUDE.local.md` | **No** — listed in the project's `.gitignore` | Local-only settings: host paths, reference projects, anything that must leave no trace in the repository's Git history |

Skills and agents read both, and `CLAUDE.local.md` wins where the two overlap.
Never move content from `CLAUDE.local.md` into `CLAUDE.md`. Ignore rules have no effect on a file
that is already tracked — if `CLAUDE.local.md` ever shows up in `git status` as anything other
than untracked, stop and untrack it before committing.

### Registered Projects

| Project | Path | Status |
|---|---|---|
| (none registered) | | |

### Required Sections in Project CLAUDE.md

| Section | Content |
|---|---|
| **Overview** | Project purpose and background |
| **Tech Stack** | Languages, frameworks, databases |
| **Architecture** | Layer structure, directory layout, naming conventions |
| **Reference Projects** | Pattern sources (paths and reference points) |
| **CI Commands** | Build, test, lint commands |
| **Docker Config** | Container names, execution methods |
| **UI Hostname** | Frontend access URL (direct localhost access blocked by hooks) |
| **Implementation Phases** | Domain order and phase plan |
| **Screen Verification** | How to log in, and which browser tool to use when checking screens |
| **Conventions** | Rules for code comments, and the language and shape of commit messages and pull requests |
| **Findings** | Where review and QA findings are recorded (GitHub issues or local documents) |
| **Design System and Manuals** | Where the design system, specs and business manuals live |

## How Work Is Divided

The main session talks with the user, settles requirements and design, reviews diffs and checks
the running application. It writes a change itself when the change sits in one repository and
builds and tests in a few minutes.

Work whose build and tests run long, that spans several pull requests, or that runs alongside
other work goes to the `implementer` agent. Handing work to an agent keeps long output out of the
conversation and lets tasks run side by side; it does not make the result better, and it costs
tokens and a briefing, so small changes stay in the main session.

### Agents

| Agent | Does | Started from |
|---|---|---|
| `implementer` | Builds one approved task: tests first, code, the project's CI commands, a pull request | `/develop` |
| `tech-lead` | Reviews against the requirements: authorization and business rules, the API as it really responds, tests of the business rules | `/requirements`, `/develop`, `/qa` |
| `pdm` | Judges from the user's side: value and scope in requirements, hands-on acceptance of real screens | `/requirements`, `/acceptance`, `/qa` |

Wide searches of a codebase go to the built-in Explore agent.

### Review and Plugins

| Tool | Kind | Role |
|---|---|---|
| `/code-review` | Built-in skill | Reviews a diff or pull request from a fresh context for bugs and breaches of `CLAUDE.md`; effort is chosen to fit the change |
| `security-guidance` | Plugin (hooks) | Pattern warnings on edit, a diff review at the end of a turn, a review on commit and push. It reports and does not block |
| `frontend-design:frontend-design` | Plugin skill | Design direction for a new UI that has no design system or spec to follow |

## Development Process

```
/requirements → /develop → /acceptance
```

Each phase produces what the next one works from, so a domain goes through all three in order.

- The user approves the requirements before development starts
- Tests are written before the code they cover
- CI stays green; a red run is fixed before other work continues
- One feature per commit and per pull request, always on a branch
- Commands run the way the project's `CLAUDE.md` says, usually inside its containers
- A pull request merges when CI is green and the review findings are settled; a change the user
  can see is shown to the user on the running application before it merges
- A domain is finished when acceptance passes, and the next domain starts after that

## Docs Operation

- `docs/templates/` — Templates for requirements, task lists, acceptance tests, etc. Committed to git
- `docs/generated/{project}/` — Documents generated by skills. Gitignored
  - Each skill outputs documents under `docs/generated/{project}/`
  - Project name is auto-detected from skill arguments or current directory

### Screenshot Save Convention

Screenshots are never saved to the repository root, where they end up committed by accident. Save them to the following paths:

| Phase | Path |
|---|---|
| Development visual check | `docs/generated/{project}/screenshots/develop/{domain}/` |
| Acceptance testing | `docs/generated/{project}/screenshots/acceptance/{domain}/` |
| Cross-cutting QA | `docs/generated/{project}/screenshots/qa/{portal}/` |

Filename format: `{screen}-{state}.png` (e.g., `billing-list-dark.png`, `user-form-validation-error.png`)
