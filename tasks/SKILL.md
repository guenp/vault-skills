---
name: tasks
description: Markdown-based task system. Write tasks as checkboxes, tell Claude "do my tasks", and review results. Triggers on "set up tasks", "create a task", "do my tasks", "do today's tasks", "work on my X task", or "read my feedback".
---

# Tasks

## Routing

- **"set up tasks"** → Set up the task system:
  1. Create `tasks/` folder with `README.md` and `overview.md` (copy from `assets/`)
  2. **Ask the user** if they want to install the **Tasks** community plugin (`obsidian-tasks-plugin`). If yes: download `main.js`, `manifest.json`, and `styles.css` from the latest GitHub release into `.obsidian/plugins/obsidian-tasks-plugin/`, add `"obsidian-tasks-plugin"` to `.obsidian/community-plugins.json` if missing. If no: skip.
  3. Show available commands
- **"create a task"** → Create `tasks/<slug>.md` with `- [ ]` items pre-filled from user description.
- **"do my tasks"** → Execute Tasks (see below)
- **"do today's tasks"** → Do Today's Tasks (see below)
- **"work on my X task"** → Search daily notes for matching task, create a task file, then Execute.
- **"read my feedback"** → Read latest log in `daily/YYYY/MM/tasks/`, find `## Feedback`, act on it.

---

## Execute Tasks

1. **Read all `.md` files** in `tasks/` (skip `README.md` and `overview.md`)
2. **Skip done tasks** — done = no unchecked items (`- [ ]` or `- [/]`). If nothing to do, say so and stop.
3. **For each unchecked item:**
   a. Mark in progress: `- [ ]` → `- [/]`
   b. Do the work. Follow any rules in the task file.
   c. Mark done: `- [/]` → `- [x] task ✅ YYYY-MM-DD`
   d. Append to log at `daily/YYYY/MM/tasks/YYYY-MM-DD.md` with what was done
4. **After all items**, add a log link at the bottom of the tasks file: `Log: [[daily/YYYY/MM/tasks/YYYY-MM-DD]]`

### Log format

```markdown
# Log — YYYY-MM-DD

## Task Prompts
[copy of original task file contents]

## Progress Log
- What was done
- Key decisions
```

---

## Do Today's Tasks

1. **Read today's daily note** at `daily/YYYY/MM/YYYY-MM-DD.md`
2. **Find checkbox items** (`- [ ]`) in the note (e.g. under a `## Tasks` section)
3. **Copy them** into a new task file at `tasks/YYYY-MM-DD-tasks.md`
4. **Show the user** what was found and **ask to confirm** before executing
5. If confirmed, **Execute Tasks** on that file (follow the Execute Tasks workflow above)

---

## Rules

- **Never push code** unless explicitly asked
- **Follow constraints** in the task file
- **Task files:** any `.md` in `tasks/` except `README.md` and `overview.md`
- **Log files:** `daily/YYYY/MM/tasks/YYYY-MM-DD.md`
