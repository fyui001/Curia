# Curia

Multi-project development platform powered by Claude Code.

## Concept

- Place applications under `src/` and operate them with shared processes, agents, and plugins
- `src/` is gitignored — anyone can clone and place their own applications
- Generated documents are also gitignored (`docs/generated/`). Only templates are committed

## Setup

```bash
git clone <repository-url>
cd Curia

# Place your application
cp -r /path/to/my-project src/MyProject

# Create a project-specific CLAUDE.md
# Describe tech stack, architecture, etc. in src/MyProject/CLAUDE.md

# Link generated docs (optional)
ln -s ../../src/MyProject/docs docs/generated/MyProject
```

## Directory Structure

```
Curia/
├── .claude/
│   ├── settings.json          # Shared settings (permissions + plugins + hooks)
│   ├── settings.local.json    # Local overrides (gitignored)
│   ├── agents/                # Custom agent definitions
│   │   ├── implementer.md     # Builds one approved task
│   │   ├── pdm.md             # PdM (Product Manager)
│   │   └── tech-lead.md       # Tech Lead
│   └── skills/                # Process definitions (slash commands)
│       ├── requirements/      # /requirements — Requirements definition
│       ├── develop/           # /develop — Development
│       ├── acceptance/        # /acceptance — Acceptance testing
│       └── qa/                # /qa — Cross-cutting QA (ad-hoc)
├── docs/
│   ├── templates/             # Document templates (committed)
│   └── generated/             # Generated documents (gitignored)
├── src/                       # Applications (gitignored)
├── CLAUDE.md                  # Platform design philosophy & process definitions
└── README.md
```

## How Work Is Divided

The main session talks with the user, settles requirements and design, reviews diffs and checks
the running application. It writes small changes itself. Work whose build and tests run long, that
spans several pull requests, or that runs alongside other work goes to the `implementer` agent.

### Agents

| Agent | Does |
|---|---|
| `implementer` | Builds one approved task: tests first, code, the project's CI commands, a pull request |
| `tech-lead` | Reviews against the requirements: authorization and business rules, the API as it really responds, tests of the business rules |
| `pdm` | Judges from the user's side: value and scope in requirements, hands-on acceptance of real screens |

### Review and Plugins

| Tool | Kind | Role |
|---|---|---|
| `/code-review` | Built-in skill | Reviews a diff or pull request from a fresh context for bugs and breaches of `CLAUDE.md` |
| `security-guidance` | Plugin (hooks) | Pattern warnings on edit, a diff review at the end of a turn, a review on commit and push |
| `frontend-design:frontend-design` | Plugin skill | Design direction for a new UI that has no design system or spec to follow |

## Development Process

Every domain goes through three phases in order:

```
/requirements <project> <domain>  →  Requirements, approved by the user
/develop <project> <domain>       →  Implementation, verification, review, merge
/acceptance <project> <domain>    →  Acceptance on real screens by PdM
```

Ad-hoc QA (outside the main process):

```
/qa <project> <portal>            →  Every screen used by hand + code review
```

## Workflow

```
/requirements:
  ask the user how the feature will be used → read the existing code
  → PdM (value, scope, acceptance criteria) and Tech Lead (edge cases), where they add something
  → documents → user approval

/develop:
  small change: the main session writes it
  long or parallel work: the implementer agent writes it in its own worktree
  → CI commands → walk the screen (UI changes)
  → /code-review, and Tech Lead when endpoints, permissions or business rules are touched
  → merge

/acceptance:
  PdM (acceptance criteria and UI/UX on the running application) → fix → re-test → approval

/qa (ad-hoc):
  PdM (every screen) alongside /code-review and Tech Lead → combined, prioritized findings
```

## Project CLAUDE.md

Each project declares its specifics in `src/{project}/CLAUDE.md`:

| Section | Content |
|---|---|
| **Overview** | Project purpose and background |
| **Tech Stack** | Languages, frameworks, databases |
| **Architecture** | Layer structure, directory layout, naming conventions |
| **Reference Projects** | Pattern sources (paths and reference points) |
| **CI Commands** | Build, test, lint commands |
| **Docker Config** | Container names, execution methods |
| **UI Hostname** | Frontend access URL (direct localhost access is blocked by hooks) |
| **Implementation Phases** | Domain order and phase plan |
| **Screen Verification** | How to log in, and which browser tool to use when checking screens |
| **Conventions** | Rules for code comments, and the language and shape of commit messages and pull requests |
| **Findings** | Where review and QA findings are recorded (GitHub issues or local documents) |
| **Design System and Manuals** | Where the design system, specs and business manuals live |

## Hooks

| Hook | Matcher | Behavior |
|---|---|---|
| localhost block | `Bash`, `Playwright navigate` | Block direct `localhost:<port>` access. Use project CLAUDE.md UI hostname |
| Secret file guard | `Bash` (git add) | Block staging of `.env`, `credentials`, `secrets` files |
| Force push block | `Bash` (git push) | Block `git push --force` / `-f` |
| Main branch guard | `Bash` (git push) | Block direct push to `main` / `master` |
| Screenshot path guard | `Playwright screenshot` | Block saving screenshots outside `docs/generated/` |
| Security review | `Edit`, `Write`, turn end, commit, push | Pattern warnings and diff reviews (via `security-guidance` plugin); reports, does not block |
