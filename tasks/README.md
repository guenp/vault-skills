# tasks

A Claude skill that sets up and runs a markdown-based task system. Write tasks in any markdown editor (VS Code, Obsidian, Vim, etc.), tell Claude "do my tasks", and review results — all in plain markdown.

## What it does

The skill handles five workflows:

- **Setup** — scaffold a `tasks/` folder with the right structure and templates
- **Create** — create a new task file from a template
- **Execute** — read task files in `tasks/`, work through them, and write progress logs
- **Pick up** — grab a task defined in your daily notes, create a task file, and start working
- **Feedback** — read user feedback from logs and act on it

## Quick start

### 1. Scaffold the task system

Open a terminal in your project and run Claude Code:

```
claude
```

Then:

```
set up tasks
```

Claude will create the folder structure and template files. It will confirm the location with you before writing anything.

### 2. Write tasks

**Option A — Task file:** Create any `.md` file in `tasks/` (e.g., `tasks/my-cool-task.md`):

```markdown
## Tasks
1. Add input validation to the signup form
2. Write tests for the validation logic
3. Update the API error responses

## Context
The signup form currently accepts any input. We need email format
validation and password strength checks.

## Rules
- Don't push code
- Use branches named yourname/...
```

**Option B — Daily note:** Write a task inline in your daily note:

```markdown
# Team standup

## Tasks for Claude
1. Add input validation to the signup form
2. Fix the broken CSV export
```

### 3. Run Claude

```
create a task about X    # creates a new task file from a template
do my tasks              # works through all files in tasks/
work on my signup task   # picks up a specific task from daily notes
```

Claude will:
- Find all `.md` files in `tasks/` (except README)
- Work through each task
- Write a progress log to `daily/YYYY/MM/tasks/YYYY-MM-DD.md`
- Add a log link at the bottom of the task file

### 4. Review results

Open the log file in your editor. It has:
- A progress bar and status table at the top
- A detailed progress log with what was done
- Notes on anything that needs your input

### 5. Give feedback

Add a `## Feedback` section to the log file:

```markdown
## Feedback
- Task 2: looks good, please push to remote
- Task 3: I changed my mind, skip this one
```

Then tell Claude:

```
read my feedback
```

## What gets created

```
your-project/
├── daily/                    # Logs live alongside daily notes
│   └── YYYY/MM/tasks/
│       └── YYYY-MM-DD.md    # Progress logs
├── tasks/
│   ├── README.md            # Usage guide
│   ├── *.md                 # Task files (any name you want)
```

## Customizing

Edit `SKILL.md` directly to customize behavior — branch naming, safety constraints, log format columns, etc.

## Optional: Obsidian enhancements

If you use [Obsidian](https://obsidian.md/) as your editor, the log format is designed to render nicely with these community plugins:

- **[Dataview](https://blacksmithgu.github.io/obsidian-dataview/)** — Enhanced rendering of status tables and progress bars
- **[Tasks](https://obsidian-tasks-group.github.io/obsidian-tasks/)** — Task management with checkboxes, due dates, and completion tracking

The task system works without these plugins — they just add visual polish.

## Tips

- **Be specific about constraints.** "Don't push code" or "don't modify CI" — Claude follows these literally.
- **Check progress mid-run.** The log file gets updated as Claude works, so you can open it anytime.
- **Feedback loops work.** Write feedback, tell Claude to continue, review again — iterate as needed.
