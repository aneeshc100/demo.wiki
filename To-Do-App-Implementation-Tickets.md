> The spec ([[To-Do App Spec|To-Do-App-Spec]], issue [#1](https://github.com/aneeshc100/demo/issues/1)) is split into tracer-bullet vertical slices. Each one runs through the schema, the Task List module, the UI and the tests, and can be demoed on its own. The blocking links between them are set as GitHub's native "blocked by" relationships on the issues.
>
> Status as of 2026-12-21. The [issue list](https://github.com/aneeshc100/demo/issues) is the live source.

## Tickets

| # | Ticket | Blocked by | Status |
|---|---|---|---|
| [#2](https://github.com/aneeshc100/demo/issues/2) | Tracer bullet: quick-add a Task and see it in the Task List | none | ✅ Done |
| [#3](https://github.com/aneeshc100/demo/issues/3) | Complete a Task and make it Active again | #2 | Open |
| [#4](https://github.com/aneeshc100/demo/issues/4) | Delete a Task and Clear Completed | #3 | Open |
| [#5](https://github.com/aneeshc100/demo/issues/5) | Edit a Task's title, notes, Due Date and Priority, with Overdue | #3 | Open |
| [#6](https://github.com/aneeshc100/demo/issues/6) | Tags on Tasks | #4, #5 | Open |
| [#7](https://github.com/aneeshc100/demo/issues/7) | Filter the Task List by state (All / Active / Completed), kept in the URL | #3 | Open |
| [#8](https://github.com/aneeshc100/demo/issues/8) | Filter the Task List by one Tag, combined with the state filter | #6, #7 | Open |

All tickets are labelled `ready-for-agent`. Each brings its own tests, written first: Vitest on the Task List module, plus a Playwright test for the browser wiring.

## Dependency graph

```mermaid
graph LR
  T2["#2 Tracer bullet ✅"] --> T3["#3 Complete / make Active"]
  T3 --> T4["#4 Delete & Clear Completed"]
  T3 --> T5["#5 Edit fields + Overdue"]
  T3 --> T7["#7 State filter"]
  T4 --> T6["#6 Tags"]
  T5 --> T6
  T6 --> T8["#8 Tag filter"]
  T7 --> T8
```

Next up: **#3**. Once it's done, #4, #5 and #7 can be worked in parallel.

## What each ticket delivers

- **#2 Tracer bullet** sets up the project (Next.js, Tailwind, shadcn/ui, Drizzle over better-sqlite3) and the `tasks` table with automatic migrations. It adds the Task List module with `create` and `list`, title validation, and quick-add that survives restarts. It also sets up both test harnesses.
- **#3 Complete** adds `setCompleted`, a checkbox per Task, strike-through, and Active-before-Completed ordering.
- **#4 Delete** adds `delete` and `clearCompleted`, a Delete button per Task, and a Clear Completed action that's unavailable when there's nothing to clear.
- **#5 Edit** adds `update` and the edit dialog for title, notes, Due Date and Priority, with per-field errors. It brings in the full sort order and the Overdue highlight.
- **#6 Tags** adds the `tags` and `task_tags` tables and a Tag input with suggestions. Tags ignore letter case, appear as chips in the Task List, and stop existing once no Task carries them.
- **#7 State filter** adds All / Active / Completed tabs that work through `?state=` in the URL, plus empty states.
- **#8 Tag filter** adds a single-Tag filter (`?tag=`) that combines with the state filter, can be cleared, and handles unknown Tags.
