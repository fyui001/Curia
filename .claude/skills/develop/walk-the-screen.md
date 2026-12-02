# Walk the screen as a person

Measuring that a change works is not the same as using it. Most defects users report were visible
on the screen and went unseen because the check stopped at "the request returned 200". Before a
change that touches the UI is called done, open the real screen and use it the way a person would.
A report without this walk is not accepted, from an agent or from the main session.

Use the running application, logged in as a user would be, through the hostname and browser tool
the project's `CLAUDE.md` and `CLAUDE.local.md` name.

- Open the screen in its first state: nothing selected, no data, an empty list. Then with data.
- Arrive the way a user arrives and leave the way a user leaves: follow the link in, press Back,
  press Back again, reload, open the URL directly.
- Press every control that changed, and the keys the control implies.
- Do the whole errand end to end, not only the changed step: list, open, act, back to the list.
- Take screenshots, open them, and look. Does this look like a real product of its kind? Check
  both light and dark themes, the neighbouring columns and rows, and the narrowest supported width.
- Report anything odd you see on the way, even when it is outside the task. Do not fix it
  silently and do not leave it unsaid.

Save screenshots under `docs/generated/{project}/screenshots/` as the root `CLAUDE.md` describes.
