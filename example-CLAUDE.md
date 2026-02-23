# Claude Code Configuration - Obsidian Vault

## Project Overview
**Name:** Obsidian Vault
**Purpose:** Personal knowledge base with automated weekly summary generation

## General Instructions
This is an Obsidian vault containing personal notes and knowledge management.

- **"update weekly summary"** or **"update weekly summary for [date range]"** — follow `skills/daily-notes/SKILL.md`
- **Ad-hoc summaries** (e.g., meeting notes) — follow `skills/daily-notes/SKILL.md`
- **"prep my meetings"** or **"prep tomorrow"** — follow `skills/meeting-prep/SKILL.md`
- **"do my tasks"** — follow `skills/tasks/SKILL.md`

## Safety Rules (Critical)
- **NEVER modify existing daily notes** unless explicitly asked
- **ONLY create new files** in the Summaries/ folder for generated content
- **Always confirm file paths** before writing
- **Preserve all existing** markdown formatting and links

## Workflow
1. Read daily notes from the specified date range
2. Extract key conversations, accomplishments, and highlights
3. Add one-liner per week to the living summary document (`summaries/weekly-overview.md`)
4. See `summaries/README.md` for usage details and example prompts

## Style Preferences
- **Tone:** Concise and practical
- **Format:** Brief summaries - one sentence per item max
- **Skip** empty days
- **Combine** duplicate todos
- **No fluff** or unnecessary elaboration

## Calendar Access

Use `gcalcli` to fetch calendar events. First check if it's installed:

```bash
which gcalcli
```

**If installed**, fetch events with:

```bash
gcalcli agenda "YYYY-MM-DD" "YYYY-MM-DD+1" --tsv
```

Output is tab-separated: `start_date`, `start_time`, `end_date`, `end_time`, `title`.

**"prepare my meetings"** workflow:
1. Run `gcalcli agenda` for the requested date (default: today)
2. Create (or update) the daily note at `daily/YYYY/MM/YYYY-MM-DD.md`
3. Add an `## H2 header` for each meeting, with the time and title
4. If the daily note already exists, only add headers for meetings not already present

**If not installed**, tell the user:

> `gcalcli` is not installed. Install it to enable calendar integration:
>
> - **macOS:** `brew install gcalcli`
> - **Debian/Ubuntu:** `sudo apt install gcalcli`
> - **pip:** `pip install gcalcli` (or `pipx install gcalcli`)
>
> See full instructions: https://github.com/insanum/gcalcli?tab=readme-ov-file#installation

## Task Execution
- **Run independent tasks in parallel** using subagents — don't work through them sequentially

## Folder Structure
- **Daily notes:** `daily/`
- **Summaries:** `summaries/`
- **Tasks:** `tasks/` (task files, logs, output)
- **Skills:** `skills/` (use and add new skills here)
- **Ignore:** `.obsidian/`, `.git/`, `attachments/`, `summaries/`
