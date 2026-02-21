---
name: meeting-prep
description: Fetch Google Calendar events via gcalcli and create a daily note pre-filled with meeting headers for note-taking. Triggers on "prep my meetings", "set up meeting notes", "create meeting notes for Monday", "prep tomorrow", or "prep next week".
---

# Meeting Notes

## Routing

Match the user's request to one of these workflows:

- **"prep my meetings"** / **"set up meeting notes"** / **"prep tomorrow"** → Prep Single Day
- **"prep next week"** / **"prep meetings for next week"** → Prep Multiple Days
- **"prep meetings for [date]"** / **"create meeting notes for Monday"** → Prep Specific Day

---

## Prep Single Day

Fetch calendar events for a single day and create a daily note with meeting headers.

### Steps

1. **Determine the target date.** Parse the user's request:
   - "prep tomorrow" → next calendar day
   - "prep Monday" / "prep meetings for Monday" → the coming Monday
   - "prep my meetings" (no date) → today
   - If ambiguous, confirm with the user
2. **Fetch calendar events** using gcalcli:
   ```bash
   gcalcli agenda "YYYY-MM-DD 00:00" "YYYY-MM-DD 23:59" --details all --tsv
   ```
3. **Filter events.** Exclude Reclaim buffer events:
   - Commute time (title contains "Commute time")
   - Decompress (title contains "Decompress")
   - Focus time (title contains "Focus time")
   - Any event where the description mentions "Reclaim" and the title starts with an emoji followed by a generic label
4. **Extract meeting details** from each remaining event:
   - **Time:** `start_time` field (HH:MM format)
   - **Title:** `title` field (strip leading emojis if present)
   - **Meeting link:** prefer `conference_uri` (Google Meet/Zoom), fall back to `hangout_link`, then check `location` or `description` for URLs (e.g., Microsoft Teams links)
5. **Sort by start time.**
6. **Check for an existing daily note** at `daily/YYYY/MM/YYYY-MM-DD.md`:
   - If it exists and has content, **do not overwrite** — ask the user before appending or replacing
   - If it exists but is empty, overwrite it
   - If it doesn't exist, create it
7. **Add an inspirational quote** at the very top of the daily note — a short, attributed quote in a blockquote. Pick a different quote each time.
8. **Write the daily note** using the format below.

### Daily Note Format

```markdown
> "Quote here." — Author

# HH:MM — Meeting Title
[Google Meet](https://meet.google.com/xxx-xxxx-xxx)

# HH:MM — Meeting Title
[Microsoft Teams](https://teams.microsoft.com/...)

# HH:MM — Meeting Title (no link)

```

- One H1 header per meeting
- Time in 24h format, followed by an em dash and the meeting title
- Meeting link on the next line as a markdown link (label = platform name)
- If no meeting link is available, just the header with no link line
- Leave a blank line after each meeting section for note-taking space
- All-day events (no start_time) are skipped unless they look like actual meetings

---

## Prep Multiple Days

Create daily notes for multiple days (e.g., a full work week).

### Steps

1. **Determine the date range.** For "prep next week", use Mon–Fri of the next calendar week.
2. **Run the Prep Single Day workflow** for each weekday in the range.
3. **Summarize** what was created (e.g., "Created daily notes for Mon Feb 23 – Fri Feb 27 with X total meetings").

---

## Prep Specific Day

Same as Prep Single Day, but the user provides an explicit date or day name.

### Steps

1. Parse the date from the user's request.
2. Follow the Prep Single Day workflow.

---

## Safety Rules

- **Never modify existing daily notes** that have content unless the user confirms
- **Always confirm the target date** if ambiguous
- **Preserve existing content** — if a daily note already has notes, append or ask first
