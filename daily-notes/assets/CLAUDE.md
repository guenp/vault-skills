# Claude Code Configuration - Obsidian Vault

## Project Overview
**Name:** Obsidian Vault
**Purpose:** Personal knowledge base with automated weekly summary generation

## General Instructions
This is an Obsidian vault containing personal notes and knowledge management.

- **"update weekly summary"** or **"update weekly summary for [date range]"** — uses daily-notes skill
- **Ad-hoc summaries** (e.g., meeting notes) — uses daily-notes skill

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

## Folder Structure
- **Daily notes:** `daily/`
- **Summaries:** `summaries/`
- **Ignore:** `.obsidian/`, `.git/`, `attachments/`, `summaries/`
