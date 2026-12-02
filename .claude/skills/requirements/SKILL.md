---
name: requirements
description: Run the requirements phase for a domain — learn how the feature will be used from the user, read the existing code, and produce requirements, business rules and a task list for the user to approve. Invoke with /requirements <project> <domain>.
argument-hint: <project> <domain>
---

# Requirements

Settle what will be built before anyone builds it. The output is a set of documents the user has
approved; `/develop` builds from them and `/acceptance` checks against them.

```
/requirements MyProject user
/requirements MyProject billing
```

## Before starting

- Read `src/{project}/CLAUDE.md`, and `CLAUDE.local.md` beside it if it exists. Where they overlap,
  follow `CLAUDE.local.md`.
- Find the domain in the project's "Implementation Phases" and check that the domains it depends
  on already have requirements under `docs/generated/{project}/requirements/`.

## Ask the user first

For a new feature, ask the user how it will be used before designing anything: who uses it, in
which situation, what they do today, what is out of scope. An agent can read code and manuals, but
it can only guess at use, and a guess written into a requirements document gets built. Ask the
questions whose answers change the design, in one round, in plain words.

Skip this only when the domain reproduces an existing system whose behavior is the specification.

## Learn the ground

Read the existing code the domain touches: the data it uses, the flows around it, the patterns
similar features follow, the permissions involved. Read it in the main session when the area is
small. When the domain spans several areas of a large codebase, run the built-in Explore agent on
each area in parallel and read the files it points to.

Then, where they add something:

- Start the `pdm` agent to read the business manuals and report the purpose of each feature, a
  proposed scope and priority, and acceptance criteria that can be checked on a screen.
- Start the `tech-lead` agent to report what the draft leaves undecided: edge cases in the
  business rules, dependencies on other domains, constraints of the existing system.

A small domain with no manuals and no existing system needs neither.

## Write the documents

Write from what was read and what the user said. Mark anything inferred as an open question
instead of stating it as a requirement. Use the templates in `docs/templates/`:

- `docs/generated/{project}/requirements/{domain}/requirements.md`
- `docs/generated/{project}/requirements/{domain}/tasks.md` — tasks small enough for one pull
  request each, in dependency order
- `docs/generated/{project}/requirements/{domain}/business-rules.md` — only when the domain has
  rules worth their own ids (calculations, state machines, permission matrices); otherwise the
  rules live in `requirements.md`

Include the design decisions `/develop` will need: the data model, the endpoints and their
shapes, the files and layers involved, the patterns to follow. Deciding these here, with the user
present, is cheaper than a review round later.

## Approval

Present the documents to the user, with the open questions first. Revise until the user approves.
The phase is complete at approval, and `/develop` does not start before it.
