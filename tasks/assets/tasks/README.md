# Task System

A simple workflow for writing coding tasks in markdown and having Claude execute them.

## How it works

```
Write tasks in your editor  →  Tell Claude "do my tasks"  →  Review results
```

### 1. Write a task file

Create any `.md` file in this folder (e.g., `my-cool-task.md`), or tell Claude `"create a task about X"`. Use the template below, or just write freeform — Claude will figure it out.

**Template:**

```markdown
# Task title or batch name

## Tasks
1. First thing to do
2. Second thing to do
3. ...

## Context
Any background info, links, conversations, etc.

## Rules
- Don't push code
- Use branches named yourname/...
- (whatever constraints you want)
```

### 2. Run Claude

```bash
claude
# Then type: "do my tasks"
```

Or as a one-liner:

```bash
claude -p "do my tasks"
```

Claude will:
- Find all `.md` files in this folder (except README)
- Mark items in progress (`- [/]`), do the work, mark done (`- [x] ✅ YYYY-MM-DD`)
- Write a log to `daily/YYYY/MM/tasks/YYYY-MM-DD.md`
- Add a log link at the bottom of the task file

### 3. Review results

Open the log file in your editor. It has:
- A progress bar and status table at the top
- A detailed progress log with what was done
- Notes on anything that needs your input

### 4. Give feedback

Add a `## Feedback` section to the log file:

```markdown
## Feedback
- Task 2: looks good, please push to remote
- Task 5: I changed my mind, skip this one
```

Then tell Claude: `"read my feedback"`

## Folder structure

| Path | Purpose |
|------|---------|
| `*.md` | Task files — any name, one per batch (you write, Claude reads) |
| `../daily/YYYY/MM/tasks/` | Progress logs (Claude writes) |

## Tips

- **Be specific about constraints.** Claude follows rules literally.
- **Check progress mid-run.** The log gets updated as Claude works.
- **Feedback loops work.** Write feedback, tell Claude to continue, review again.
