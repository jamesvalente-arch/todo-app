# Napkin Runbook

## Curation Rules
- Re-prioritize on every read.
- Keep recurring, high-value notes only.
- Max 10 items per category.
- Each item includes date + "Do instead".
- This repo is public: no secrets, personal details or private notes here.

## Execution & Validation (Highest Priority)
1. **[2026-12-26] No build step, dependencies or tests**
   Do instead: open `index.html` in a browser and check add, complete, un-complete, delete and reload by hand.

## Domain Behavior Guardrails
1. **[2026-12-26] The page is the data store: `saveTasks()` rebuilds everything from `.task-item` elements**
   Do instead: when adding a task field, write it to the element in `renderTask()` and read it back in `saveTasks()`, or it is lost on save.
2. **[2026-12-26] Users' existing tasks live in `localStorage` under `tasks`**
   Do instead: keep that key, and give any new field a default in `loadTasks()` so older saved tasks still load.
3. **[2026-12-26] Task text goes into `innerHTML`**
   Do instead: pass user text through `escapeHtml()` or set it with `textContent`.
4. **[2026-12-26] Category names are tied to element ids (`short` -> `shortList`, `shortCount`)**
   Do instead: when changing categories, update the `<select>` and folder in `index.html`, plus `updateTaskCounts()` and `checkEmptyLists()`.
5. **[2026-12-26] Moving or removing a task does not refresh the lists by itself**
   Do instead: call both `updateTaskCounts()` and `checkEmptyLists()` afterwards.
6. **[2026-12-26] Task ids are numbers when created but strings after a reload**
   Do instead: convert with `String(id)` before comparing.
