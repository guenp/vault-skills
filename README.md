# vault skills

Reusable [Claude Code skills](https://docs.anthropic.com/en/docs/claude-code/skills) for managing an Obsidian vault with AI. Drop them into your vault's `skills/` folder, point to them from your `CLAUDE.md`, and Claude Code can scaffold notes, summarize your week, prep meetings, and execute tasks — all from natural language.

![Demo](demo.gif)

## Available Skills

| Skill                         | Description                                                                                                             |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| [daily-notes](daily-notes/)   | Manage an Obsidian daily notes vault. Scaffold a new vault, generate weekly summaries, or summarize individual meetings |
| [meeting-prep](meeting-prep/) | Fetch Google Calendar events and create daily notes pre-filled with meeting headers for note-taking                     |
| [tasks](tasks/)               | Set up and run a markdown-based task system. Write tasks in any editor, tell Claude "do my tasks", and review results   |

## Installation

![Install](install.gif)

1. **Install prerequisites**
   - [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
   - [Obsidian](https://obsidian.md/download) (free, macOS/Windows/Linux/mobile)
   - [gcalcli](https://github.com/insanum/gcalcli) (meeting-prep skill only) — [authenticated with your Google account](https://github.com/insanum/gcalcli/blob/HEAD/docs/api-auth.md#part-1-setting-up-your-google-project)

2. **Copy the skills into your vault**

   Copy this `skills/` folder into your Obsidian vault root.

3. **Add a `CLAUDE.md`**

   Copy [`example-CLAUDE.md`](example-CLAUDE.md) to the root of your vault as `CLAUDE.md` and customize it, or reference the skills from an existing `CLAUDE.md`:
   ```markdown
   - **"update weekly summary"** — follow `skills/daily-notes/SKILL.md`
   - **"prep my meetings"** — follow `skills/meeting-prep/SKILL.md`
   - **"do my tasks"** — follow `skills/tasks/SKILL.md`
   ```

4. **Scaffold your vault**

   Run the install tape to set everything up automatically:
   ```bash
   vhs skills/install.tape
   ```
   This launches Claude Code and asks it to install all skills and set up daily notes. Claude will create the folder structure, Obsidian settings, and task templates — confirming each location before writing.

5. **Open in Obsidian**
   - Open Obsidian → **Open folder as vault** → select your vault folder
   - Optionally install the [Tasks](https://obsidian-tasks-group.github.io/obsidian-tasks/) and [Dataview](https://blacksmithgu.github.io/obsidian-dataview/) community plugins for enhanced rendering

## Quick Start

Once installed, open Claude Code in your vault and use natural language:

```
update weekly summary           # summarize your daily notes into weekly-overview.md
prep my meetings                # fetch today's calendar and create meeting headers
do my tasks                     # work through all task files in tasks/
```

## License

Apache 2.0 — see [LICENSE](LICENSE).
