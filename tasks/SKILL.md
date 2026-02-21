---
name: tasks
description: Set up and run a markdown-based task system for Claude Code. Write tasks in any editor or in daily notes, tell Claude "do my tasks" or "work on my X task", and review results. Triggers on "set up tasks", "create a task", "new task", "do my tasks", "check tasks", "read tasks", "work on my ... task", or "read my feedback".
---

# Tasks

## Routing

Match the user's request to one of these workflows:

- **"set up tasks"** / **"scaffold tasks"** → Setup Workflow
- **"create a task"** / **"new task"** / **"create a task about X"** → Create Task Workflow
- **"do my tasks"** / **"check tasks"** / **"read tasks"** → Execute Tasks Workflow
- **"work on my X task"** / **"please do the X task"** → Pick Up Task Workflow
- **"read my feedback"** / **"continue"** → Feedback Workflow

## Setup Workflow

Scaffold a markdown-based task system in the current project.

### What Gets Created

```
<project>/
├── daily/                    # Logs live alongside daily notes
│   └── YYYY/MM/tasks/
│       └── YYYY-MM-DD.md    # Progress logs (Claude writes)
├── tasks/
│   ├── README.md            # Usage guide and conventions
│   ├── queue.md             # Task overview (Claude creates and updates)
│   ├── *.md                 # Task files (any name — user writes, Claude reads)
│   └── output/              # Artifacts (generated docs, scripts, etc.)
```

### Steps

**Before creating any files**, confirm the target location with the user:

1. If the user specifies a path, confirm it before proceeding
2. If no path is given, propose the current directory
3. If the current directory already has a `tasks/` folder, ask: "It looks like there's already a tasks/ folder here — should I set up inside it, or create a new one elsewhere?"
4. **Do not create any files until the user has confirmed the location**

Once the location is confirmed:

5. Create the directory structure above
6. Copy template files from `assets/` into the project
7. Create the empty-state queue at `tasks/queue.md` (see Queue section under Execute Tasks)
8. Show the available commands:
   - `create a task` — create a new task file from a template
   - `do my tasks` — read task files in tasks/ and work through them
   - `read my feedback` — check the latest log for feedback and act on it

---

## Create Task Workflow

Create a new task file from a template.

### Steps

1. **Determine the task name.** If the user provides a description (e.g., "create a task about fixing the login bug"), derive a short slug from it (e.g., `fix-login-bug.md`). If no description is given, ask the user what the task is about.
2. **Check for conflicts.** If `tasks/<slug>.md` already exists, ask the user for a different name or confirm overwriting.
3. **Create the task file.** Write `tasks/<slug>.md` using this template:

```markdown
# <Task title>

## Tasks
1.

## Context


## Rules
- Don't push code
```

4. **Pre-fill from user input.** If the user described the task, fill in the title and first task item from their description. Leave the rest for the user to fill in.
5. **Update the queue.** Rebuild `tasks/queue.md` to include the new task (status: ⬚ Pending).
6. **Confirm.** Tell the user the file was created and remind them they can edit it in their editor, then run `do my tasks` when ready.

---

## Execute Tasks Workflow

Read task files, work through each task, and log progress.

### Steps

1. **Find task files.** Read all `.md` files in `tasks/` (except `README.md` and `queue.md`). Each file is a task file.
2. **Update the queue.** Create or update `tasks/queue.md` (see Queue below). If no task files were found, write the empty-state queue and tell the user "No tasks found — create a task file in tasks/ or say 'create a task'." Then stop.
3. **Skip already-started tasks.** If a file already has a `status` frontmatter field (e.g., `In Progress`, `Done`, `Blocked`), skip it — only pick up files with no frontmatter or no `status` field.
4. **Parse tasks.** Extract tasks, context, and constraints from each new file. Skip any tasks that are commented out (HTML `<!-- -->` comments or Obsidian `%%` comments).
5. **Add a status header to each task file (if missing).** If the file does not already have a YAML frontmatter block (`---` delimiters at the top), insert the status header (see Task File Header below). If a frontmatter block already exists, update the existing fields instead of adding a duplicate header.
6. **Create or update a log file.** Write to `daily/YYYY/MM/tasks/YYYY-MM-DD.md` (using today's date). If one already exists for today, append to it. Copy the task file contents into the log under a `## Task Prompts` section so the original prompt is preserved with the log.
7. **Work through each remaining task.** Update the log file, the task file header, and the queue as you go.
8. **Follow the constraints.** Respect any rules in the task file (e.g., "don't push", branch naming, order of operations).
9. **When all tasks in a file are done:**
   - Update the task file header status to `Done`
   - Update the queue to reflect the change
   - Keep checking for new tasks — re-read `tasks/` to see if the user has added more

### Task File Header

When Claude picks up a task file, add or update this header at the very top:

```markdown
---
status: In Progress
log: "[[daily/YYYY/MM/tasks/YYYY-MM-DD]]"
started: YYYY-MM-DD HH:MM
completed:
tasks: X/Y done
links:
  - "[PR #123](https://github.com/org/repo/pull/123)"
  - "[[daily/2026/02/2026-02-21]]"
---
```

| Field | Description |
|-------|-------------|
| `status` | `In Progress`, `Done`, or `Blocked` |
| `log` | Relative path to today's log file |
| `started` | Timestamp when Claude first picked up the file |
| `completed` | Timestamp when all tasks finished (blank until done) |
| `tasks` | Progress counter, e.g. `3/5 done` |
| `links` | Relevant links extracted from the task — PRs, issues, daily notes, URLs, file paths, etc. |

Update the header as work progresses (increment task count, change status, fill in completed timestamp). The rest of the user's task content stays untouched below the frontmatter.

### Queue

The queue is `tasks/queue.md`. It provides a single-page overview of all task files. Create or update it whenever tasks change (starting work, completing tasks, creating new task files).

**Queue with tasks:**

```markdown
# Tasks Queue

> [!summary] Overview
> **X of Y task files complete**
> `[■■■■■■■░░░] XX%`

| # | Task | Status | Progress | Started | Log |
|---|------|--------|----------|---------|-----|
| 1 | [[task-slug]] | 🔵 In Progress | 1/3 done | YYYY-MM-DD HH:MM | [[daily/YYYY/MM/tasks/YYYY-MM-DD]] |
| 2 | [[task-slug]] | ✅ Done | 3/3 done | YYYY-MM-DD HH:MM | [[daily/YYYY/MM/tasks/YYYY-MM-DD]] |

### Status key
- ✅ Done — work complete
- 🔵 In Progress — actively working
- ⏳ Blocked — waiting on something
- ⬚ Pending — not started
```

**Empty queue (no task files found):**

```markdown
# Tasks Queue

> [!info] No tasks found
> Create a task file in `tasks/` or say **"create a task"** to get started.
```

Build the queue by reading the frontmatter of every task file in `tasks/` (except `README.md` and `queue.md`). Use the `status`, `tasks`, `started`, and `log` fields to populate the table rows. Rebuild the progress bar and summary line from the totals.

---

## Pick Up Task Workflow

Users can define tasks inline in their daily notes and ask Claude to work on a specific one (e.g., "work on my signup validation task"). Claude extracts the task from the daily note, creates a task file, and starts working.

### Steps

1. **Find the task in daily notes.** Search recent files in `daily/` for content matching the user's description. Look for headings, task lists, or paragraphs that match.
2. **Create a task file.** Create `tasks/<slug>.md` using a short slug derived from the task name (e.g., "signup validation" → `signup-validation.md`). Copy the relevant content from the daily note into the new file — include any context, sub-tasks, or constraints found near the task.
3. **Proceed with Execute Tasks Workflow.** Add the status header and start working on the task as usual.

### Example

A user writes this in their daily note (`daily/2026/02/2026-02-21.md`):

```markdown
# Team standup

## Tasks for Claude
1. Add input validation to the signup form — needs email format + password strength
2. Fix the broken CSV export in the reports page

## Notes
The signup form is in src/components/SignupForm.tsx
```

Then tells Claude: **"work on my signup validation task"**

Claude will:
1. Find the matching content in the daily note
2. Create `tasks/signup-validation.md` with the task details and context
3. Add the status header and start working

---

## Feedback Workflow

Read user feedback from the most recent log and act on it.

### Steps

1. Read the most recent log file in `daily/` (look in `daily/YYYY/MM/tasks/` for the latest date)
2. Look for a `## Feedback` section or inline comments
3. Act on the feedback and update the log file

---

## Log File Format

The log file is a structured markdown document. It renders nicely in any markdown editor — Obsidian users with Dataview get enhanced rendering, but it works without it.

```markdown
# Log — YYYY-MM-DD

## Overview

> [!summary] Progress
> **X of Y tasks complete**
> `[■■■■■■■■░░] XX%`

| # | Task | Status | Notes |
|---|------|--------|-------|
| 1 | Short description | ✅ Done | Brief note |
| 2 | Short description | 🔵 In Progress | What's happening |
| 3 | Short description | ⏳ Blocked | Why blocked |
| 4 | Short description | ⬚ Pending | — |

### Status key
- ✅ Done — work complete
- 🔵 In Progress — actively working
- ⏳ Blocked — waiting on something
- ⬚ Pending — not started

## Progress Log
### Phase 1: Description
- What was done
- Key decisions made
- Any issues encountered
```

### Progress bar format

Build the progress bar using block characters. Use `■` for filled and `░` for empty, 10 characters total. Example for 7/10 = 70%:

```
> **7 of 10 tasks complete**
> `[■■■■■■■░░░] 70%`
```

### Optional columns

When working with git repos, you can add these columns to the status table:

| Column | Purpose |
|--------|---------|
| Reviewed | `- [ ]` checkbox for user to tick after reviewing |
| Review Link | Link to PR, file, or diff |
| Branch | Branch name |

---

## Safety Rules

These rules apply to **all workflows**:

- **Never push code** unless explicitly asked
- **Never comment on PRs/issues** unless explicitly asked
- **Commit locally** — create new branches, don't amend existing ones
- **Follow constraints** specified in the task file

---

## Default Conventions

- **Branch naming:** `<username>/<feature-or-fix>`
- **Task files:** any `.md` file in `tasks/` (except README)
- **Log files:** `daily/YYYY/MM/tasks/YYYY-MM-DD.md`
- **Output artifacts:** `tasks/output/`
