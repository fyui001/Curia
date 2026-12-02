---
name: develop
description: Run the development phase for a domain or task — implement from the approved requirements (in the main session for small changes, through the implementer agent for long or parallel work), verify on the running application, review, and merge. Invoke with /develop <project> <domain> [--task <taskID>].
argument-hint: <project> <domain> [--task <taskID>]
---

# Development

Build what `/requirements` agreed, prove it works, and merge it. The main session runs this phase:
it decides who writes each change, checks the result itself, and gives the final verdict.

```
/develop MyProject user                            # every open task of the domain
/develop MyProject property --task A-property-001  # one task
/develop MyProject qa-billing-fix                  # a fix that came out of QA
```

## Before starting

- Read `src/{project}/CLAUDE.md`, and `CLAUDE.local.md` beside it if it exists. Where they overlap,
  follow `CLAUDE.local.md`.
- Read the requirements, business rules and task list under
  `docs/generated/{project}/requirements/{domain}/`, or the issue the work comes from. If the
  requirements are missing or not yet approved by the user, stop and say so: this phase builds
  what was agreed, and settling it is `/requirements`.
- Look for open pull requests in the project. Finish those first; a domain's pull requests are
  merged before the next domain starts, so that each one is reviewed against a known base.

## Who writes the change

- **The main session writes it** when the change sits in one repository and its build and tests
  finish in a few minutes. Read the code, write the test, write the change.
- **The `implementer` agent writes it** when the build and tests run long, when the task spans
  several pull requests, or when it runs alongside other work. The agent keeps the long output out
  of this conversation and lets several tasks move at once. It does not produce a better answer
  than the main session would, so do not hand over work for that reason.

For a bug, find the cause before changing anything. When the cause could lie in several areas of a
large codebase, start with a search by the built-in Explore agent.

For a new screen that has no design system or spec to follow, load
`/frontend-design:frontend-design` for design direction. Where the project has a design system or
spec, that is the authority.

### Briefing the implementer

The agent knows only what the brief says. Give it:

- the project, the task, and the paths of the requirements and business rules that govern it
- the design decisions already made, and what is out of scope
- where to create its worktree and which branch to start from
- the project's rules for commit messages, pull requests and code comments, copied from the
  project's `CLAUDE.md` and `CLAUDE.local.md` word for word; a paraphrase comes back as a paraphrase
- what done looks like: which commands pass, which pull request exists

Run at most two or three implementers at once, each in its own worktree. When one finishes, remove
its worktree and anything else it created once the branch is merged.

## What every change must satisfy

- **Tests come first.** The test is written before the code it covers. A business rule with an id
  has a test that names the id, for example `describe('BR-V-001: Email validation')`.
- **The project's CI commands pass**, run the way the project's `CLAUDE.md` says to run them, and
  the hosted CI run for the pull request is green. Check the hosted run itself; passing locally
  does not show it.
- **Code comments follow the project's rule.** Where the project states none, write no comments:
  design rationale, measurements and requirement ids belong in the requirements and design
  documents, where they stay true.
- **Commit messages and pull requests follow the project's rules** for language, shape and
  assignee. One feature per commit and per pull request, always on a branch.
- **A change to the UI is walked** as described in [walk-the-screen.md](walk-the-screen.md), by
  the main session, on the running application. Screenshots go to
  `docs/generated/{project}/screenshots/develop/{domain}/`.

When an agent reports that something works, confirm the claim with one observation of your own
before repeating it: read the diff, run the command, open the screen.

## Review

Review each pull request once, as deeply as the change deserves.

1. Run `/code-review` on the branch or pull request. It reviews from a fresh context for bugs and
   for breaches of the project's `CLAUDE.md`. Use a higher effort level for changes to shared
   code, data models or anything hard to undo.
2. Start the `tech-lead` agent when the change touches endpoints, permissions, business rules or
   the contract between API and frontend. It checks the change against the requirements and
   against the API as it really responds. A change that touches none of these does not need it.
3. The `security-guidance` plugin reviews diffs and commits on its own. Treat its findings like
   any other.

Fix every Critical and High finding, then re-run the review that raised it. For each remaining
finding, either fix it or record why not. Comments from outside reviewers, human or automated,
get the same treatment: answer every one, by a change or by a stated reason.

## Merge

Merge when CI is green, the reviews are settled, and the change does what the task asked. If the
change alters what the user sees, leave the branch deployed where the user can look at it and
merge after they have seen it.

After merging:

- mark the task complete in the task list and close its issue, if the project uses them
- append to `docs/generated/{project}/requirements/{domain}/develop-log.md`: the date, the task
  and pull request, what was built, the review findings by severity and how each was settled
- when every task of the domain is merged, the domain goes to `/acceptance`
