---
name: acceptance
description: Run the acceptance phase for a domain — the PdM agent uses the real screens to check the acceptance criteria and the UI/UX, findings are fixed and re-tested, and the domain is approved. Invoke with /acceptance <project> <domain>.
argument-hint: <project> <domain>
---

# Acceptance

Confirm, on the running application, that the domain does what the requirements promised and that
a user can work with it. This is the last check of a domain: the next domain's requirements start
after it passes.

```
/acceptance MyProject user
/acceptance MyProject property
```

## Before starting

- Read `src/{project}/CLAUDE.md`, and `CLAUDE.local.md` beside it if it exists. Where they overlap,
  follow `CLAUDE.local.md`.
- Check `docs/generated/{project}/requirements/{domain}/tasks.md`. If tasks are still open, tell
  the user which ones and stop.
- Read the acceptance criteria in `requirements.md`.

## Test on real screens

Start the `pdm` agent with the domain, the acceptance criteria, and how to reach and log in to the
running application. Ask it to:

- check every acceptance criterion by doing the errand it describes, start to finish
- cover what the domain's screens actually offer: creating, viewing, editing and deleting where
  they exist, searching and filtering, validation of bad input, and what each role may and may
  not do
- look at the edges: no data, a lot of data, very long text
- review the UI/UX against the project's design system
- when the project replaces an existing system, compare the two and classify each difference as
  an intended improvement, a defect, or a decision to raise

Acceptance needs the real application with a real login. A component catalogue or direct API
calls can support a finding but do not pass a criterion. A criterion counts as passed only if it
was operated in this run.

Screenshots go to `docs/generated/{project}/screenshots/acceptance/{domain}/`.

## Report and fix

Write the result to `docs/generated/{project}/requirements/{domain}/acceptance-test.md`, from the
template `docs/templates/acceptance-test.md`.

Fix Critical and High findings through `/develop` as they are found, then have the PdM agent
re-test what was fixed. Record Medium and Low findings; they do not block approval.

## Approval

When no Critical or High finding remains:

- set the overall verdict in the report to PASS
- append to `develop-log.md`: the date, the verdict, the findings by severity, the number of
  re-test rounds
- tell the user the domain is accepted and what was left recorded
