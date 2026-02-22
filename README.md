# vault skills

Reusable [Claude Code skills](https://docs.anthropic.com/en/docs/claude-code/skills) for managing an Obsidian vault with AI. Drop them into your vault's `skills/` folder, point to them from your `CLAUDE.md`, and Claude Code can scaffold notes, summarize your week, prep meetings, and execute tasks — all from natural language.

## Available Skills

| Skill                         | Description                                                                                                             |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| [daily-notes](daily-notes/)   | Manage an Obsidian daily notes vault. Scaffold a new vault, generate weekly summaries, or summarize individual meetings |
| [meeting-prep](meeting-prep/) | Fetch Google Calendar events and create daily notes pre-filled with meeting headers for note-taking                     |
| [tasks](tasks/)               | Set up and run a markdown-based task system. Write tasks in any editor, tell Claude "do my tasks", and review results   |

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- [Obsidian](https://obsidian.md/) vault
- [gcalcli](https://github.com/insanum/gcalcli) (meeting-prep skill only) — [authenticated with your Google account](https://github.com/insanum/gcalcli/blob/HEAD/docs/api-auth.md#part-1-setting-up-your-google-project)

## Quick Start

1. Copy this `skills/` folder into your Obsidian vault.
2. Copy [`example-CLAUDE.md`](example-CLAUDE.md) to the root of your vault as `CLAUDE.md` and customize it, or reference the skills from an existing `CLAUDE.md`:
   ```markdown
   - **"update weekly summary"** — follow `skills/daily-notes/SKILL.md`
   - **"prep my meetings"** — follow `skills/meeting-prep/SKILL.md`
   - **"do my tasks"** — follow `skills/tasks/SKILL.md`
   ```
3. Open Claude Code in your vault and use the trigger phrases (e.g. "update weekly summary", "prep tomorrow", "do my tasks").

## License

Apache 2.0 — see [LICENSE](LICENSE).
