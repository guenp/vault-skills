# Weekly Summary Workflow

Read daily notes and update the living summary document with concise per-week highlights.

**Before writing any summaries**, read [references/calendars.md](calendars.md) to look up the correct ISO week numbers for the dates you're summarizing.

## Paths

- **Daily notes:** `daily/YYYY/MM/YYYY-MM-DD.md`
- **Living summary document:** `summaries/weekly-overview.md`

## Instructions

The `weekly-overview.md` file is a single, cumulative document. New months are added at the top, so the latest content is always first. Never overwrite existing content — only prepend new months or append new weeks to an existing month section.

**Extract:**

- Key conversations (who/what)
- Major accomplishments and milestones
- Notable highlights
- Keep it to one line per week

**Format:**

```markdown
# Overview - Feb 2026
- **W07**: [one-liner highlight of the week]
- **W06**: [one-liner highlight of the week]

# Overview - Jan 2026
- **W03**: Dev Tools mini-offsite. Started hiring process, created team charter draft, and kicked off SDK work.
- **W02**: First week at IonQ! Onboarding, met with key stakeholders across platform, applications, compiler, and operations teams.
```

- Each month gets its own `# Overview - Mon YYYY` heading
- Weeks within a month are listed newest first
- New months are added **above** older months so the latest is always at the top
- Use `WXX` format for week numbers (e.g., W02, W07)

**Style:** Short and sweet. One-liners. Skip weeks with no entries.

## Quick Prompts

- `update weekly summary` — last 7 days
- `update weekly summary for Jan 13-19` — specific week

## Preferences

- Keep it brief — no fluff
- One sentence per week max
