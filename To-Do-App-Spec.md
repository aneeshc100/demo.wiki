> **Source:** this page mirrors spec issue [#1](https://github.com/aneeshc100/demo/issues/1), which is the canonical copy. If the two disagree, the issue wins.
> **Related:** [[Implementation Tickets|To-Do-App-Implementation-Tickets]] · [Glossary (CONTEXT.md)](https://github.com/aneeshc100/demo/blob/main/CONTEXT.md) · [ADR-0001](https://github.com/aneeshc100/demo/blob/main/docs/adr/0001-local-sqlite-with-nextjs.md)

## Problem Statement

I want one place to keep track of the things I intend to do. Right now they're scattered, which makes it hard to see what's next, what's overdue and what's already Completed. I don't want accounts, a cloud service or anything to set up beyond running an app on my own machine. And the list should still be there when I close the browser and come back.

## Solution

A small web app that runs locally and holds a single **Task List**. I can quickly add a **Task** by typing its title. Later I can give it notes, a **Due Date**, a **Priority** and **Tags**. Tasks are always shown in a sensible fixed order: the most pressing **Active** work at the top, **Overdue** Tasks highlighted, and **Completed** Tasks below, struck through. I can mark Tasks Completed (and make them Active again), **Delete** Tasks, **Clear Completed** in one go, and filter the Task List by state and by Tag. Everything is saved to a local SQLite database, so it survives restarts.

Vocabulary follows [`CONTEXT.md`](https://github.com/aneeshc100/demo/blob/main/CONTEXT.md). Architecture follows [ADR-0001](https://github.com/aneeshc100/demo/blob/main/docs/adr/0001-local-sqlite-with-nextjs.md) (Next.js with a local SQLite file, local-only by design).

## User Stories

### Adding Tasks
1. As the person, I want to type a title into a quick-add box at the top of the Task List and press Enter, so that I can capture a Task in seconds.
2. As the person, I want a quick-added Task to get Medium Priority with no notes, Due Date or Tags, so that I don't have to make decisions while capturing it.
3. As the person, I want the quick-add box to clear and keep focus after adding, so that I can add several Tasks in a row.
4. As the person, I want a title that is blank or only spaces to be rejected, so that I don't end up with empty Tasks.
5. As the person, I want spaces at the start and end of a title trimmed, so that titles look tidy.
6. As the person, I want a title longer than 200 characters to be rejected with a clear message, so that Tasks stay readable.

### Viewing the Task List
7. As the person, I want to see every Task in one Task List, so that I have a single overview.
8. As the person, I want Active Tasks shown before Completed Tasks, so that what still needs doing is at the top.
9. As the person, I want Tasks with a Due Date ordered by Due Date (earliest first), with undated Tasks after them, so that the most urgent work comes first.
10. As the person, I want Tasks with the same Due Date ordered by Priority (High, then Medium, then Low), so that importance breaks ties.
11. As the person, I want remaining ties ordered oldest-first, so that the order is stable and predictable.
12. As the person, I want Completed Tasks ordered by the same rules, so that there is only one ordering to understand.
13. As the person, I want each Task to show its title, Priority, Due Date (if any) and Tags (if any), so that I can judge it at a glance.
14. As the person, I want Overdue Tasks (Active, with a Due Date before today) highlighted, so that I notice what I've let slip.
15. As the person, I want a Completed Task never shown as Overdue, even if its Due Date has passed, so that finished work doesn't nag me.
16. As the person, I want a Task due today *not* to count as Overdue, so that I still have the day to do it.
17. As the person, I want Completed Tasks struck through, so that they're clearly distinct from Active ones.
18. As the person, I want a helpful empty state when there are no Tasks (or none match the filters), so that a blank screen isn't confusing.

### Completing Tasks
19. As the person, I want a checkbox on each Task that marks it Completed, so that I can record progress with one click.
20. As the person, I want to untick a Completed Task to make it Active again, so that I can undo a mistaken completion.
21. As the person, I want a Task to move to its new position as soon as it changes state, so that the Task List always reflects the sort order.

### Editing Tasks
22. As the person, I want to click a Task to open an edit dialog, so that I can change its details without leaving the Task List.
23. As the person, I want to edit the title in the dialog, under the same rules as quick-add (trimmed, not blank, at most 200 characters).
24. As the person, I want to write plain-text notes of up to 5,000 characters with line breaks kept, so that I can record extra context.
25. As the person, I want to pick a Due Date from a date picker (a day, no time of day), or clear it, so that I can set or remove a deadline.
26. As the person, I want to choose Low, Medium or High Priority, so that I can say how important the Task is.
27. As the person, I want to add free-text Tags to a Task, so that I can group related Tasks.
28. As the person, I want the Tag input to suggest Tags already in use, so that I reuse existing Tags instead of making near-duplicates.
29. As the person, I want Tags that differ only in letter case ("Work" and "work") treated as the same Tag, so that I don't accidentally split a group.
30. As the person, I want spaces at the start and end of a Tag trimmed, blank Tags ignored, and Tags longer than 30 characters rejected, so that Tags stay clean.
31. As the person, I want adding the same Tag twice to one Task to have no effect, so that a Task never shows duplicate Tags.
32. As the person, I want to remove a Tag from a Task, so that I can fix mistakes.
33. As the person, I want a Tag that no Task carries any more to disappear entirely, so that there's nothing to manage or clean up.
34. As the person, I want to save my changes or cancel and discard them, so that I'm in control of edits.
35. As the person, I want validation errors shown next to the field in question, without losing what I typed, so that I can correct and retry.

### Removing Tasks
36. As the person, I want a Delete button on each Task that removes it permanently, so that I can drop things I'll never do.
37. As the person, I want to Delete a Task whether it is Active or Completed.
38. As the person, I want a Clear Completed action that Deletes every Completed Task at once, so that I can tidy up after a productive day.
39. As the person, I want Clear Completed to be unavailable (or do nothing) when there are no Completed Tasks, so that it's clear there's nothing to clear.

### Filtering
40. As the person, I want to filter the Task List to All, Active or Completed, so that I can focus on what matters right now.
41. As the person, I want to filter the Task List by a single Tag, so that I can see one group of Tasks.
42. As the person, I want the state filter and the Tag filter to combine (for example Active + "work"), so that I can narrow things down precisely.
43. As the person, I want to clear the Tag filter, so that I can get back to the full Task List.
44. As the person, I want the filters kept in the URL, so that refreshing or bookmarking the page keeps my view.
45. As the person, I want an unknown or no-longer-existing Tag in the URL to show an empty, clearly explained view rather than an error.
46. As the person, I want adding a Task while a filter is active to still work, with the new Task appearing if it matches the filter.

### Persistence and running
47. As the person, I want my Tasks saved in a local SQLite database, so that they survive closing the browser and restarting the app.
48. As the person, I want to start the app with a single npm command, so that running it is trivial.
49. As the person, I want the database file excluded from git, so that my personal Tasks never get committed.
50. As the person, I want the database schema created or migrated automatically on first run, so that there's no manual setup.

## Implementation Decisions

- **Stack** (see [ADR-0001](https://github.com/aneeshc100/demo/blob/main/docs/adr/0001-local-sqlite-with-nextjs.md)): Next.js App Router, TypeScript, Tailwind CSS, shadcn/ui (dialog, date picker, Tag input, checkbox), Drizzle ORM over `better-sqlite3`. The app runs locally only. Package manager: npm.
- **Task List module (the deep module).** One server-side module owns every rule about Tasks. Everything else (Server Actions, pages) is a thin caller. Its interface:
  - `list({ state: 'all' | 'active' | 'completed', tag?: string }, today)` returns the matching Tasks in the agreed sort order, each with a computed Overdue flag, plus the list of Tags currently in use.
  - `create(title)` creates an Active, Medium-Priority Task.
  - `update(id, { title, notes, dueDate, priority, tags })` replaces the editable fields.
  - `setCompleted(id, completed)` changes the Task's state.
  - `delete(id)` removes one Task.
  - `clearCompleted()` Deletes all Completed Tasks.
  - The module is built with a database handle passed in, so tests can supply an in-memory database. "Today" is a parameter (a calendar day), never read from the clock inside the module.
  - Validation failures come back as structured, per-field errors (not thrown strings), so the UI can show them next to the right field.
- **Rules owned by the module**: the sort order (Active before Completed; Due Date ascending with undated last; Priority High > Medium > Low; creation time ascending), Overdue (Active and Due Date < today), title trimming and limits, notes limit, Tag normalisation (trim, case-insensitive identity, no duplicates per Task, 30-character limit), and removing Tags no Task carries any more after an update or Delete.
- **Schema**:
  - `tasks`: id, title, notes (nullable), due date (nullable, stored as an ISO calendar date with no time zone), priority (`low` | `medium` | `high`), completed (boolean), created-at timestamp.
  - `tags`: id, name, kept in a case-insensitively unique way. The display form is the casing first used.
  - `task_tags`: a link table (task id, tag id) with a composite primary key, cascading deletes from tasks.
  - Migrations are generated by Drizzle and applied automatically at startup.
- **Sorting happens in the database query** where it can be. The rule set is the module's contract either way.
- **Server Actions**: one per user action (create, update, toggle completed, delete, clear completed). Each calls the Task List module, then revalidates the page. They hold no business logic.
- **Page**: one route. It reads `state` and `tag` from the URL search params, calls `list` with the server's local "today", and renders. Changing a filter navigates by updating search params.
- **UI**: quick-add form at the top; filter controls (state tabs + Tag selector or clickable Tag chips); the Task List with checkbox, title, Priority badge, Due Date, Tag chips, Delete button and Overdue highlight; Clear Completed action; an edit dialog that opens when a Task is clicked.
- **Configuration**: the database file location is configurable through an environment variable, defaulting to a file in the project's data folder (ignored by git). End-to-end tests point it at a throwaway file.

## Testing Decisions

- **What makes a good test here**: it exercises external behaviour through a public interface and asserts on what the person would observe (which Tasks come back, in what order, with what flags and errors). It never asserts on internal helpers, SQL or component structure. Refactoring internals must not break tests.
- **Workflow**: test-first (red, green, refactor) for each behaviour.
- **Seam 1 (primary): the Task List module, with Vitest.** Each test builds the module on a fresh in-memory SQLite database with the real schema and migrations (no mocks), and passes a fixed "today". This covers the sort order (including every tie-breaker), Overdue boundaries (yesterday, today, tomorrow, Completed, no Due Date), state and Tag filtering and their combination, title/notes/Tag validation and normalisation, case-insensitive Tags, unused Tags disappearing after update and Delete, setCompleted both ways, Delete, and Clear Completed.
- **Seam 2 (thin): Playwright end-to-end** against the running app with a throwaway database file. These are a handful of tests that only cover wiring: quick-add shows the Task; edit dialog round trip persists every field; ticking the checkbox moves and strikes through the Task; Delete removes it; filters survive a page reload because they're in the URL.
- **Not tested directly**: React components, Server Actions and Drizzle queries in isolation.
- **Prior art**: none. This is the first code in the repo, so these tests set the patterns.

## Out of Scope

- More than one person, accounts, sign-in or sharing.
- More than one Task List.
- Deployment to any host. Serverless hosts are incompatible as it stands ([ADR-0001](https://github.com/aneeshc100/demo/blob/main/docs/adr/0001-local-sqlite-with-nextjs.md)).
- Times of day on Due Dates, reminders and notifications.
- Recurring Tasks and subtasks.
- Manual (drag-and-drop) ordering, or sort orders the person can change.
- Filtering by Priority, text search, and filtering by several Tags at once.
- Managing Tags separately (renaming, merging, a fixed set of Tags).
- Undo for Delete or Clear Completed, and an archive or trash.
- Markdown or rich text in notes.
- Offline or PWA support, and syncing between devices.

## Further Notes

- The glossary in [`CONTEXT.md`](https://github.com/aneeshc100/demo/blob/main/CONTEXT.md) (Task, Task List, Priority, Due Date, Tag, Active, Completed, Overdue, Delete, Clear Completed) is the vocabulary for code, tests and UI copy. Avoid the synonyms it lists.
- "Today" means the server machine's local calendar day. Because the app is local-only, that is the person's own day.
- Suggested build order (vertical slices): scaffold and schema, then the Task List with quick-add and sort order, then completing, Delete, Clear Completed and Overdue, then the edit dialog with Tags, then the filters.

