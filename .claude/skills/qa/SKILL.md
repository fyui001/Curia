---
name: qa
description: Ad-hoc QA across a whole portal, outside the /requirements → /develop → /acceptance process — the PdM agent checks every screen while the code is reviewed, then the findings are merged, prioritized and recorded. Invoke with /qa <project> <portal>.
argument-hint: <project> <portal>
---

# QA

A sweep across one portal: every screen used by hand, and the code behind it reviewed. Run it when
wanted; it is not a phase of the development process.

```
/qa MyProject admin
/qa MyProject owner
```

## Before starting

- Read `src/{project}/CLAUDE.md`, and `CLAUDE.local.md` beside it if it exists. Where they overlap,
  follow `CLAUDE.local.md`. They also say where findings are recorded: some projects use GitHub
  issues, others keep findings in local documents and must not have issues opened.
- List the portal's screens from the project's routes.
- Check that the application is running.

## Two reviews, side by side

Run these at the same time; neither depends on the other.

**Screens.** Start the `pdm` agent on the full list of screens. Ask it to use each one as its user
would — the functions, the data shown, the flows between screens, validation, permissions, every
form control operated by hand — and to review consistency across screens. Screenshots go to
`docs/generated/{project}/screenshots/qa/{portal}/`. It writes
`docs/generated/{project}/qa/{portal}/pdm-review.md` from `docs/templates/qa-pdm-review.md`.

**Code.** Run `/code-review` on the portal's code paths, and start the `tech-lead` agent on the
same scope for what needs the requirements: authorization and data rules, the API as it really
responds, business logic, and tests of the business rules. Write
`docs/generated/{project}/qa/{portal}/engineer-review.md` from
`docs/templates/qa-engineer-review.md`.

## Combine

- Merge findings that describe the same problem from two sides.
- Set each finding's priority by its effect on users: Critical, High, Medium, Low.
- Note which fixes depend on others.
- Record the findings where the project keeps them. When that is GitHub, open one issue per
  finding under an epic, labelled by kind and priority.

## Fix

Fix the findings through `/develop`, highest priority first. Critical and High are fixed before
the portal is judged ready for release.
