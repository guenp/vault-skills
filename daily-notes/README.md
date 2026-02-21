# daily-notes

A Claude skill that manages an [Obsidian](https://obsidian.md/) daily notes vault — scaffolding, weekly summaries, and ad-hoc meeting summaries.

## What it does

The skill handles three workflows:

- **Setup** — scaffold a new vault with the right folder structure, Obsidian settings, and Claude config
- **Weekly summaries** — read daily notes and update a cumulative `weekly-overview.md`
- **Ad-hoc summaries** — summarize a specific meeting or extract action items

All three are built into the skill. Edit `SKILL.md` directly to customize behavior.

## Quick start: setting up from scratch

### 1. Install prerequisites

- Download and install [Obsidian](https://obsidian.md/download) (free, macOS/Windows/Linux/mobile)
- Install [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (Anthropic's CLI for Claude)

### 2. Add the skill to Claude Code

Copy the `daily-notes/` folder into your Claude Code skills directory, or install it as a `.skill` file.

### 3. Create your vault

Open a terminal and run Claude Code:

```
claude
```

Then tell Claude where to set up your vault:

```
set up a daily notes system in ~/Documents/my-notes
```

Claude will create the folder structure, Obsidian settings, instruction files, and a `CLAUDE.md` project config. It will confirm the location with you before writing anything.

### 4. Open in Obsidian

1. Open Obsidian
2. Click **Open folder as vault**
3. Select the folder Claude just created (e.g., `~/Documents/my-notes`)
4. Obsidian will load with daily notes enabled — press Cmd/Ctrl+N or click the daily note icon to create today's note

### 5. Install recommended plugins

In Obsidian, go to **Settings > Community Plugins > Browse** and install:

- **[Tasks](https://obsidian-tasks-group.github.io/obsidian-tasks/)** — Task management with creation/completion date tracking
- **[Dataview](https://blacksmithgu.github.io/obsidian-dataview/)** — Query and aggregate data across notes

### 6. Start writing daily notes

Each day, create a new daily note in Obsidian (it auto-creates at `daily/YYYY/MM/YYYY-MM-DD.md`). Use H1 or H2 headers for each meeting or topic:

```markdown
# Team standup

Discussed deployment timeline, Alice taking point on API changes...

# 1:1 with Bob

Feedback on Q1 goals, agreed to revisit roadmap next week...
```

### 7. Use Claude to summarize

Open your vault folder in Claude Code and try:

```
update weekly summary
```

Claude reads your daily notes and adds a one-liner for the week to `summaries/weekly-overview.md`. You can also ask for specific meetings:

```
summarize the meeting on Jan 23rd with Patrick
extract action items from today's standup
update weekly summary for Jan 13-19
```

## What gets created

```
my-vault/
├── CLAUDE.md                    # Claude Code project instructions
├── .obsidian/                   # Obsidian editor settings
├── attachments/                 # File attachments (images, PDFs, etc.)
├── daily/                       # Your daily notes go here
└── summaries/                   # Claude-generated summaries
    ├── README.md
    ├── weekly-overview.md
    └── (ad-hoc summaries)
```

## Customizing

Edit `SKILL.md` directly to customize behavior — what gets extracted, summary format, style preferences, etc.
