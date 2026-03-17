# vault skills

Reusable [Claude Code skills](https://docs.anthropic.com/en/docs/claude-code/skills) for managing an Obsidian vault with AI. Drop them into your vault's `skills/` folder, point to them from your `CLAUDE.md`, and Claude Code can scaffold notes, summarize your week, prep meetings, and execute tasks — all from natural language.

## Available Skills

| Skill                             | Description                                                                                                             |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| [daily-notes](daily-notes/)       | Manage an Obsidian daily notes vault. Scaffold a new vault, generate weekly summaries, or summarize individual meetings |
| [meeting-prep](meeting-prep/)     | Fetch Google Calendar events and create daily notes pre-filled with meeting headers for note-taking                     |
| [tasks](tasks/)                   | Set up and run a markdown-based task system. Write tasks in any editor, tell Claude "do my tasks", and review results   |
| [writing](writing/)               | Research and write one-pagers, technical documents, and reports with optional docx export                               |
| [skill-creator](skill-creator/)   | Guide for creating effective Claude Code skills with proper structure, progressive disclosure, and packaging             |
| [influence](influence/)           | Improve emails, Slack messages, and other written communications using Dale Carnegie's principles                       |

## Example: Using the tasks skill

<img src="demo.gif" alt="Demo" width="600">

## Installation

### Option A: Install in your vault (recommended)

This makes it easy to browse and edit skills directly from Obsidian.

1. **Open new vault in Obsidian**
   - Open Obsidian → **Create new vault** → select your vault folder
   - Optionally install the [Tasks](https://obsidian-tasks-group.github.io/obsidian-tasks/) and [Dataview](https://blacksmithgu.github.io/obsidian-dataview/) community plugins for enhanced rendering

1. **Clone this repo into /skills in your vault**
   ```
   cd /path/to/your/vault
   git clone git@github.com:guenp/vault-skills.git skills
   ```

1. **Scaffold your vault**

   Open Claude Code in your vault and ask it to set everything up:
   ```
   claude
   > install all skills in the /skills folder.
   > set up daily notes.
   ```
   Claude will create the folder structure, Obsidian settings, and task templates. It will confirm each location before writing.

### Option B: Install in your ~/.claude folder

If you want the skills available across all your projects (not just one vault), you can install them in your user-level Claude Code directory:

1. **Clone the repo into ~/.claude/skills**
   ```
   git clone git@github.com:guenp/vault-skills.git ~/.claude/skills
   ```

   Claude Code automatically discovers `SKILL.md` files under `~/.claude/`, so the skills will be available in all your projects.

## Quick Start

Once installed, open Claude Code in your vault and use natural language:

```
update weekly summary           # summarize your daily notes into weekly-overview.md
prep my meetings                # fetch today's calendar and create meeting headers
do my tasks                     # work through all task files in tasks/
```

## License

Apache 2.0 — see [LICENSE](LICENSE).
