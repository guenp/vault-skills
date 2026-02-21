---
name: meeting-prep
description: Fetch Google Calendar events via gcalcli and create daily notes pre-filled with meeting headers. Triggers on "prep my meetings", "prep tomorrow", "prep next week", or "create meeting notes for [date]".
---

# Meeting Prep

## Routing

- **"prep my meetings"** → today
- **"prep tomorrow"** / **"prep Monday"** / **"prep meetings for [date]"** → that day
- **"prep next week"** → Mon–Fri of next week (run the steps below for each weekday)
- If ambiguous, confirm the date with the user

---

## Steps

1. **Fetch calendar events** using gcalcli:
   ```bash
   gcalcli agenda "YYYY-MM-DD 00:00" "YYYY-MM-DD 23:59" --details all --tsv
   ```
2. **Filter out Reclaim buffer events** — skip titles containing "Commute time", "Decompress", or "Focus time". Skip all-day events unless they look like actual meetings.
3. **Extract from each event:**
   - **Time:** `start_time` (HH:MM)
   - **Title:** `title` (strip leading emojis)
   - **Link:** prefer `conference_uri`, fall back to `hangout_link`, then check `location`/`description` for URLs
   - **Event link:** `html_link` (Google Calendar link to the event — useful for finding attached meeting notes)
4. **Sort by start time.**
5. **Check for existing daily note** at `daily/YYYY/MM/YYYY-MM-DD.md`:
   - Has content → ask before overwriting
   - Empty or missing → write it
6. **Write the daily note:**

```markdown
> Short summary of your day — e.g. "mostly 1:1s today", "a few large meetings", what to prepare, prereads. Add links where available.

# HH:MM — Meeting Title
[Google Meet](https://meet.google.com/xxx-xxxx-xxx) · [Event](https://www.google.com/calendar/event?eid=...)

# HH:MM — Meeting Title
[Microsoft Teams](https://teams.microsoft.com/...) · [Event](https://www.google.com/calendar/event?eid=...)

# HH:MM — Meeting Title (no meeting link)
[Event](https://www.google.com/calendar/event?eid=...)

```

- One H1 per meeting, time in 24h format with em dash
- Meeting link on next line (label = platform name), omit if none
- Always include the Google Calendar event link (labeled "Event") — this is where meeting notes and attachments live
- Blank line after each section for note-taking
