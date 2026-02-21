---
name: daily-notes
description: Manage an Obsidian daily notes vault — scaffold a new vault, generate weekly summaries, or summarize individual meetings. Triggers on "set up daily notes", "scaffold a notes system", "update weekly summary", "summarize meeting", or "extract action items".
---

# Daily Notes

## Routing

Match the user's request to one of these workflows:

- **"set up daily notes"** / **"scaffold"** / **"create a vault"** → Setup Workflow
- **"update weekly summary"** / **"update weekly summary for [date range]"** → Weekly Summary Workflow
- **"summarize meeting"** / **"extract action items"** / **"summarize the meeting on..."** → Ad-hoc Summary Workflow

## Setup Workflow

Scaffold an Obsidian vault with daily notes, weekly summaries, and ad-hoc meeting summaries.

### What Gets Created

```
<vault-name>/
├── CLAUDE.md                              # Claude Code project instructions
├── .obsidian/                             # Obsidian settings
│   ├── app.json                           # Editor config (attachments path, open-on-daily)
│   ├── daily-notes.json                   # Daily notes plugin config (folder, date format)
│   └── core-plugins.json                  # Core plugin toggles
├── attachments/                            # File attachments (images, PDFs, etc.)
├── daily/                                 # Daily notes (user-created, never modified by Claude)
│   └── YYYY/MM/YYYY-MM-DD.md
└── summaries/                             # Claude-generated summaries
    ├── README.md                          # Usage guide and example prompts
    ├── weekly-overview.md                 # Living cumulative weekly highlights
    └── YYYY-MM-DD.md                      # Ad-hoc meeting summaries
```

### Steps

**Before creating any files**, confirm the target location with the user:

1. If the user specifies a path (e.g., "set up daily notes in ~/my-vault"), confirm it before proceeding
2. If no path is given, ask: "Where should I create the vault? Please provide the full path (e.g., ~/Documents/my-notes)"
3. If the current directory looks like it could be the vault (e.g., it already has a `.obsidian/` or `daily/` folder), ask: "It looks like the current directory might already be a vault — should I set up here, or create a new one elsewhere?"
4. **Do not create any files until the user has confirmed the location**

Once the location is confirmed:

5. Create the directory structure above
6. Copy `CLAUDE.md` and `summaries/` template files into the vault
7. **Obsidian settings** — check if `.obsidian/` already exists in the vault:
   - If any of `app.json`, `daily-notes.json`, or `core-plugins.json` already exist, show the user what would change and ask before overwriting each file
   - If `.obsidian/` doesn't exist yet, copy all config files and let the user know what was set
8. Tell the user to open the folder in Obsidian and show the available commands

### Daily Note Format

Users write daily notes as markdown with H1 or H2 headers per meeting/topic:

```markdown
# Team standup

Discussion points, decisions, action items...

# 1:1 with Alice

Feedback, project updates...
```

Notes are stored at `daily/YYYY/MM/YYYY-MM-DD.md`.

---
## Safety Rules

These rules apply to **all workflows**:

- **NEVER modify existing daily notes** in the `daily/` folder unless explicitly asked
- **ONLY create or modify files** in `summaries/` for generated content
- **ONLY read notes** in the `daily/` folder — don't read any other notes
- **NEVER remove existing content** from `weekly-overview.md` — only add new entries
- **Always confirm file paths** before writing
- **Preserve all existing** markdown formatting and links

## Obsidian Settings

The `assets/.obsidian/` folder contains starter config files:

- **`app.json`** — Attachments folder set to `attachments/`, opens to daily note on launch
- **`daily-notes.json`** — Daily notes stored at `daily/YYYY/MM/YYYY-MM-DD.md`
- **`core-plugins.json`** — Enables daily-notes, templates, outline, backlinks, graph, and other useful core plugins

### Recommended Community Plugins

After opening the vault in Obsidian, install these from Settings > Community Plugins:

- **[Tasks](https://obsidian-tasks-group.github.io/obsidian-tasks/)** — Task management with due dates, creation/completion tracking
- **[Dataview](https://blacksmithgu.github.io/obsidian-dataview/)** — Query and display data from notes

## Customization Notes

- The CLAUDE.md template is minimal — users should add project-specific sections as needed
- The weekly summary instructions omit a calendar reference file by default; users can add one for accurate week number lookups (see the `calendar` skill)
- The `summaries/` folder is in `.obsidian/` ignore list by default in CLAUDE.md to avoid Claude reading its own output
- Users can customize behavior by editing the skill's `SKILL.md` directly

---

## Weekly Summary Workflow

Read daily notes and update the living summary document with concise per-week highlights.

### Paths

- **Daily notes:** `daily/YYYY/MM/YYYY-MM-DD.md`
- **Living summary document:** `summaries/weekly-overview.md`

### Instructions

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

### Quick Prompts

- `update weekly summary` — last 7 days
- `update weekly summary for Jan 13-19` — specific week

### Preferences

- Keep it brief — no fluff
- One sentence per week max

---

## Ad-hoc Summary Workflow

Summarize a particular meeting or extract action items from daily notes.

### Paths

- **Daily notes:** `daily/YYYY/MM/YYYY-MM-DD.md`
- **Ad-hoc summaries:** `summaries/YYYY-MM-DD.md`

### Instructions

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

---

# Calendars

Look up dates in the tables below. Columns are Mon–Sun. Week numbers (W01–W53) are ISO weeks.

Calendars by [Ellane W](https://ellanew.com):
- [2025 Markdown Calendars](https://ellanew.com/2024/11/13/markdown-calendars-2025)
- [2026 Markdown Calendars](https://ellanew.com/2025/12/30/markdown-calendars-2026)

## 2025

```
|         |     M |     T |     W |     T |     F |     S |     S |           |
| ------: | ----: | ----: | ----: | ----: | ----: | ----: | ----: | --------: |
| **JAN** |       |       |     1 |     2 |     3 |     4 |     5 | ***W01*** |
|         |     6 |     7 |     8 |     9 |    10 |    11 |    12 | ***W02*** |
|         |    13 |    14 |    15 |    16 |    17 |    18 |    19 | ***W03*** |
|         |    20 |    21 |    22 |    23 |    24 |    25 |    26 | ***W04*** |
|         |    27 |    28 |    29 |    30 |    31 |     1 |     2 | ***W05*** |
| **FEB** |     3 |     4 |     5 |     6 |     7 |     8 |     9 | ***W06*** |
|         |    10 |    11 |    12 |    13 |    14 |    15 |    16 | ***W07*** |
|         |    17 |    18 |    19 |    20 |    21 |    22 |    23 | ***W08*** |
|         |    24 |    25 |    26 |    27 |    28 |     1 |     2 | ***W09*** |
| **MAR** |     3 |     4 |     5 |     6 |     7 |     8 |     9 | ***W10*** |
|         |    10 |    11 |    12 |    13 |    14 |    15 |    16 | ***W11*** |
|         |    17 |    18 |    19 |    20 |    21 |    22 |    23 | ***W12*** |
|         |    24 |    25 |    26 |    27 |    28 |    29 |    30 | ***W13*** |
|         |     M |     T |     W |     T |     F |     S |     S |           |
| **APR** |    31 |     1 |     2 |     3 |     4 |     5 |     6 | ***W14*** |
|         |     7 |     8 |     9 |    10 |    11 |    12 |    13 | ***W15*** |
|         |    14 |    15 |    16 |    17 |    18 |    19 |    20 | ***W16*** |
|         |    21 |    22 |    23 |    24 |    25 |    26 |    27 | ***W17*** |
|         |    28 |    29 |    30 |     1 |     2 |     3 |     4 | ***W18*** |
| **MAY** |     5 |     6 |     7 |     8 |     9 |    10 |    11 | ***W19*** |
|         |    12 |    13 |    14 |    15 |    16 |    17 |    18 | ***W20*** |
|         |    19 |    20 |    21 |    22 |    23 |    24 |    25 | ***W21*** |
|         |    26 |    27 |    28 |    29 |    30 |    31 |     1 | ***W22*** |
| **JUN** |     2 |     3 |     4 |     5 |     6 |     7 |     8 | ***W23*** |
|         |     9 |    10 |    11 |    12 |    13 |    14 |    15 | ***W24*** |
|         |    16 |    17 |    18 |    19 |    20 |    21 |    22 | ***W25*** |
|         |    23 |    24 |    25 |    26 |    27 |    28 |    29 | ***W26*** |
|         |     M |     T |     W |     T |     F |     S |     S |           |
| **JUL** |    30 |     1 |     2 |     3 |     4 |     5 |     6 | ***W27*** |
|         |     7 |     8 |     9 |    10 |    11 |    12 |    13 | ***W28*** |
|         |    14 |    15 |    16 |    17 |    18 |    19 |    20 | ***W29*** |
|         |    21 |    22 |    23 |    24 |    25 |    26 |    27 | ***W30*** |
|         |    28 |    29 |    30 |    31 |     1 |     2 |     3 | ***W31*** |
| **AUG** |     4 |     5 |     6 |     7 |     8 |     9 |    10 | ***W32*** |
|         |    11 |    12 |    13 |    14 |    15 |    16 |    17 | ***W33*** |
|         |    18 |    19 |    20 |    21 |    22 |    23 |    24 | ***W34*** |
|         |    25 |    26 |    27 |    28 |    29 |    30 |    31 | ***W35*** |
| **SEP** |     1 |     2 |     3 |     4 |     5 |     6 |     7 | ***W36*** |
|         |     8 |     9 |    10 |    11 |    12 |    13 |    14 | ***W37*** |
|         |    15 |    16 |    17 |    18 |    19 |    20 |    21 | ***W38*** |
|         |    22 |    23 |    24 |    25 |    26 |    27 |    28 | ***W39*** |
|         |     M |     T |     W |     T |     F |     S |     S |           |
| **OCT** |    29 |    30 |     1 |     2 |     3 |     4 |     5 | ***W40*** |
|         |     6 |     7 |     8 |     9 |    10 |    11 |    12 | ***W41*** |
|         |    13 |    14 |    15 |    16 |    17 |    18 |    19 | ***W42*** |
|         |    20 |    21 |    22 |    23 |    24 |    25 |    26 | ***W43*** |
|         |    27 |    28 |    29 |    30 |    31 |     1 |     2 | ***W44*** |
| **NOV** |     3 |     4 |     5 |     6 |     7 |     8 |     9 | ***W45*** |
|         |    10 |    11 |    12 |    13 |    14 |    15 |    16 | ***W46*** |
|         |    17 |    18 |    19 |    20 |    21 |    22 |    23 | ***W47*** |
|         |    24 |    25 |    26 |    27 |    28 |    29 |    30 | ***W48*** |
| **DEC** |     1 |     2 |     3 |     4 |     5 |     6 |     7 | ***W49*** |
|         |     8 |     9 |    10 |    11 |    12 |    13 |    14 | ***W50*** |
|         |    15 |    16 |    17 |    18 |    19 |    20 |    21 | ***W51*** |
|         |    22 |    23 |    24 |    25 |    26 |    27 |    28 | ***W52*** |
|         |    29 |    30 |    31 |       |       |       |       |           |
```

## 2026

```
|         |     M |     T |     W |     T |     F |     S |     S |           |
| ------: | ----: | ----: | ----: | ----: | ----: | ----: | ----: | --------: |
| **JAN** |       |       |       |     1 |     2 |     3 |     4 | ***W01*** |
|         |     5 |     6 |     7 |     8 |     9 |    10 |    11 | ***W02*** |
|         |    12 |    13 |    14 |    15 |    16 |    17 |    18 | ***W03*** |
|         |    19 |    20 |    21 |    22 |    23 |    24 |    25 | ***W04*** |
|         |    26 |    27 |    28 |    29 |    30 |    31 |     1 | ***W05*** |
| **FEB** |     2 |     3 |     4 |     5 |     6 |     7 |     8 | ***W06*** |
|         |     9 |    10 |    11 |    12 |    13 |    14 |    15 | ***W07*** |
|         |    16 |    17 |    18 |    19 |    20 |    21 |    22 | ***W08*** |
|         |    23 |    24 |    25 |    26 |    27 |    28 |     1 | ***W09*** |
| **MAR** |     2 |     3 |     4 |     5 |     6 |     7 |     8 | ***W10*** |
|         |     9 |    10 |    11 |    12 |    13 |    14 |    15 | ***W11*** |
|         |    16 |    17 |    18 |    19 |    20 |    21 |    22 | ***W12*** |
|         |    23 |    24 |    25 |    26 |    27 |    28 |    29 | ***W13*** |
|         |     M |     T |     W |     T |     F |     S |     S |           |
| **APR** |    30 |    31 |     1 |     2 |     3 |     4 |     5 | ***W14*** |
|         |     6 |     7 |     8 |     9 |    10 |    11 |    12 | ***W15*** |
|         |    13 |    14 |    15 |    16 |    17 |    18 |    19 | ***W16*** |
|         |    20 |    21 |    22 |    23 |    24 |    25 |    26 | ***W17*** |
|         |    27 |    28 |    29 |    30 |     1 |     2 |     3 | ***W18*** |
| **MAY** |     4 |     5 |     6 |     7 |     8 |     9 |    10 | ***W19*** |
|         |    11 |    12 |    13 |    14 |    15 |    16 |    17 | ***W20*** |
|         |    18 |    19 |    20 |    21 |    22 |    23 |    24 | ***W21*** |
|         |    25 |    26 |    27 |    28 |    29 |    30 |    31 | ***W22*** |
| **JUN** |     1 |     2 |     3 |     4 |     5 |     6 |     7 | ***W23*** |
|         |     8 |     9 |    10 |    11 |    12 |    13 |    14 | ***W24*** |
|         |    15 |    16 |    17 |    18 |    19 |    20 |    21 | ***W25*** |
|         |    22 |    23 |    24 |    25 |    26 |    27 |    28 | ***W26*** |
|         |     M |     T |     W |     T |     F |     S |     S |           |
| **JUL** |    29 |    30 |     1 |     2 |     3 |     4 |     5 | ***W27*** |
|         |     6 |     7 |     8 |     9 |    10 |    11 |    12 | ***W28*** |
|         |    13 |    14 |    15 |    16 |    17 |    18 |    19 | ***W29*** |
|         |    20 |    21 |    22 |    23 |    24 |    25 |    26 | ***W30*** |
|         |    27 |    28 |    29 |    30 |    31 |     1 |     2 | ***W31*** |
| **AUG** |     3 |     4 |     5 |     6 |     7 |     8 |     9 | ***W32*** |
|         |    10 |    11 |    12 |    13 |    14 |    15 |    16 | ***W33*** |
|         |    17 |    18 |    19 |    20 |    21 |    22 |    23 | ***W34*** |
|         |    24 |    25 |    26 |    27 |    28 |    29 |    30 | ***W35*** |
| **SEP** |    31 |     1 |     2 |     3 |     4 |     5 |     6 | ***W36*** |
|         |     7 |     8 |     9 |    10 |    11 |    12 |    13 | ***W37*** |
|         |    14 |    15 |    16 |    17 |    18 |    19 |    20 | ***W38*** |
|         |    21 |    22 |    23 |    24 |    25 |    26 |    27 | ***W39*** |
|         |     M |     T |     W |     T |     F |     S |     S |           |
| **OCT** |    28 |    29 |    30 |     1 |     2 |     3 |     4 | ***W40*** |
|         |     5 |     6 |     7 |     8 |     9 |    10 |    11 | ***W41*** |
|         |    12 |    13 |    14 |    15 |    16 |    17 |    18 | ***W42*** |
|         |    19 |    20 |    21 |    22 |    23 |    24 |    25 | ***W43*** |
|         |    26 |    27 |    28 |    29 |    30 |    31 |     1 | ***W44*** |
| **NOV** |     2 |     3 |     4 |     5 |     6 |     7 |     8 | ***W45*** |
|         |     9 |    10 |    11 |    12 |    13 |    14 |    15 | ***W46*** |
|         |    16 |    17 |    18 |    19 |    20 |    21 |    22 | ***W47*** |
|         |    23 |    24 |    25 |    26 |    27 |    28 |    29 | ***W48*** |
| **DEC** |    30 |     1 |     2 |     3 |     4 |     5 |     6 | ***W49*** |
|         |     7 |     8 |     9 |    10 |    11 |    12 |    13 | ***W50*** |
|         |    14 |    15 |    16 |    17 |    18 |    19 |    20 | ***W51*** |
|         |    21 |    22 |    23 |    24 |    25 |    26 |    27 | ***W52*** |
|         |    28 |    29 |    30 |    31 |       |       |       | ***W53*** |
```
