# Ad-hoc Summary Workflow

Summarize a particular meeting or extract action items from daily notes.

## Paths

- **Daily notes:** `daily/YYYY/MM/YYYY-MM-DD.md`
- **Ad-hoc summaries:** `summaries/YYYY-MM-DD.md`

## Instructions

Daily notes contain level 1 or level 2 headers with notes — each represents a meeting. The user will ask something like "for the meeting on Jan 23rd, with Patrick and Coleman, can you please extract action items?"

If asked to generally summarize a meeting without specific requests, extract:

- Key conversations (who/what)
- Todos as checkboxes
- Only create new (suggested) tasks for extracted todos if they don't exist yet
- Add Tasks plugin creation dates (➕ YYYY-MM-DD) and completion dates (✅ YYYY-MM-DD) to extracted todos
- Notable highlights

**Format:**

```markdown
# Ad-hoc summary for: <YYYY-MM-DD>, meeting <meeting header>

[summary content]
```

**Style:** Short and sweet. One-liners. Skip days with no entries.

If the file for ad-hoc summaries of that day already exists, append content to the file. Do not delete or overwrite existing content.
