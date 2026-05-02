# Work Second Brain

> An AI Chief of Staff for work — captures, organizes, and helps you plan, all locally on your machine.

A local Obsidian vault powered by Claude Code. Natural language in, organized markdown out. Nothing leaves your machine. No git, no GitHub, no autonomous agents, no background jobs — built for work environments where those things are off the table.

If you've seen the personal "second brain" templates that auto-commit to GitHub and run scheduled cloud farmers, this is the **stripped-down work cousin**: same capture-and-plan ergonomics, none of the network or autonomy.

---

## What it does

- **Captures naturally** — "draft Q2 brief by Friday for Sarah and team" creates a task, links it to a project, and files Sarah under `people/` if she's not already there
- **Plans your day** — `/today` aggregates due tasks, overdue items, and active projects into a daily plan
- **Plans your week** — `/sunday-plan` writes a weekly commitment; `/weekly-review` scores it Friday
- **Tracks meetings** — meeting notes go in `meetings/` with attendees, decisions, and action items
- **Stays local** — every file is a markdown file in this folder; no cloud, no remotes, no background processes

---

## What it does NOT do (intentionally)

| Removed | Why |
|---------|-----|
| Auto-commit to GitHub | Most work environments don't want personal vaults pushed to public/personal git |
| `git push` / `git pull` | No git anywhere in this template |
| Autonomous "context farmers" (Slack/Fireflies/Gmail) | No external connectors; nothing reads from work systems on a schedule |
| `/delegate` (background terminal forks) | No agents running unattended |
| Scheduled or recurring jobs | Nothing fires when you're not at the keyboard |
| Privacy/repo init checks | No repo to validate |

If your team eventually wants any of these, they should be added consciously and reviewed with whoever owns IT/security at your company.

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Claude Pro/Max** | [claude.ai](https://claude.ai) — subscription for Claude Code access |
| **VS Code** | Free editor — [code.visualstudio.com](https://code.visualstudio.com/) |
| **Claude Code extension for VS Code** | Installed from the VS Code Marketplace (see below) |
| **Obsidian** | Free markdown editor — [obsidian.md/download](https://obsidian.md/download) |

You won't need to use a terminal. Everything happens inside VS Code and Obsidian.

---

## Installation

### 1. Install VS Code and the Claude Code extension

1. Install VS Code from [code.visualstudio.com](https://code.visualstudio.com/) if you don't already have it.
2. In VS Code, open the **Extensions** panel (the four-squares icon in the left sidebar, or `Cmd+Shift+X`).
3. Search for **"Claude Code"** and click **Install** on the official Anthropic extension.
4. Once installed, you'll see a Claude icon in the left sidebar. Click it. The first time, it'll prompt you to sign in to your Anthropic account.

### 2. Get this folder onto your machine

Copy this folder to wherever you want your vault to live. Common choices:

- `~/Documents/Work Second Brain` — local-only, simplest
- Inside an IT-approved cloud sync folder (OneDrive, iCloud Drive, etc.) — see [Optional sync](#optional-sync) below

### 3. Open the vault in VS Code

In VS Code: **File → Open Folder...** → select this folder. (Or drag the folder onto the VS Code app icon.)

When VS Code asks "Do you trust the authors of the files in this folder?" — click **Yes, I trust the authors**. Claude needs that to read and write your vault files.

### 4. Open the vault in Obsidian (optional but recommended)

Obsidian gives you a nicer reading/editing experience for the markdown files than VS Code does.

In Obsidian: **"Open folder as vault"** → select this folder. You can keep both VS Code and Obsidian open at the same time on the same folder; edits made in one show up in the other.

### 5. Personalize

Open `START-HERE.md` (either in VS Code or Obsidian — VS Code is fine for this step), fill in the sections, save, and follow the instructions at the bottom of that file. You'll paste a short prompt into the Claude panel inside VS Code.

---

## Commands

Type these into the Claude panel inside VS Code (the chat input at the bottom of the Claude sidebar). Each one starts with a forward slash; VS Code will autocomplete them as you type.

| Command | Purpose |
|---------|---------|
| `/new <text>` | Quick capture — classify and file natural language input |
| `/today` | Generate today's daily plan |
| `/daily-review` | End of day — planned vs actual |
| `/sunday-plan` | Sunday-evening weekly planning |
| `/weekly-review` | Friday weekly review (appends to the Sunday plan) |
| `/history` | Recently modified files (last 7 days) |

When you use `/new`, the system decomposes your input into entities (tasks, projects, people, ideas, meetings), extracts dates and tags, links them via `[[wikilinks]]`, and writes files to the appropriate folders. If classification confidence is below 0.5, it asks for clarification.

---

## Folder structure

The template ships with **only the entity folders** (the ones the skills know about). Domain folders are something you create as you need them.

```
Work Second Brain/
├── tasks/           Items with due dates
├── projects/        Ongoing work
├── people/          Coworkers, stakeholders, customers
├── ideas/           Captured thoughts
├── meetings/        Meeting notes (YYYY-MM-DD-<topic>.md)
├── daily/           Daily plans
├── weekly/          Weekly plans + reviews
├── outputs/         Deliverables you produce
├── context/         LLM context — about you, your role, your team
└── .claude/
    ├── settings.json    Permissions only (no hooks, no automation)
    ├── skills/          Slash command definitions
    └── reference/       File format templates
```

**Add domain folders as you need them.** Common ones: `company/` (employer docs, OKRs, playbook), `reading/` (articles, books), `journal/` (decision logs, post-mortems), `reference/` (runbooks, process docs), or anything specific to your work (`customers/`, `vendors/`, `incidents/`). The skills don't depend on any specific domain folder existing.

---

## File formats

All files use YAML frontmatter. Five entity types:

| Type | Key Fields | Folder |
|------|------------|--------|
| **Task** | `type: task`, `due: YYYY-MM-DD`, `status: pending\|in-progress\|complete\|cancelled` | `tasks/` |
| **Project** | `type: project`, `status: active\|paused\|complete\|archived` | `projects/` |
| **Person** | `type: person`, `last-contact: YYYY-MM-DD` | `people/` |
| **Idea** | `type: idea` | `ideas/` |
| **Meeting** | `type: meeting`, `date: YYYY-MM-DD`, `attendees: [...]` | `meetings/` |

Full templates: [`.claude/reference/file-formats.md`](.claude/reference/file-formats.md)

---

## Optional sync

This template is **local-only by default**. If you want sync across devices, you have a few choices — pick whichever your IT department is OK with:

| Option | Notes |
|--------|-------|
| **Don't sync** | Simplest. Vault lives on one machine. |
| **OneDrive / iCloud Drive / Dropbox** | Put the vault folder inside the synced directory. Whatever your employer already approves. |
| **Obsidian Sync** | Obsidian's paid sync service (end-to-end encrypted). Requires no IT-managed cloud account. |
| **A self-hosted git remote** | If you want versioning and your employer is OK with it, run `git init` and push to an internal/enterprise GitHub. This template ships *without* git on purpose; adding it back is a deliberate choice. |

**Do not** push this vault to a public repo or to a personal GitHub account from a work machine without checking your company's policies first.

---

## Backup

**Sync is not backup.** OneDrive, iCloud, and Obsidian Sync all keep multiple devices in lockstep — which means if you delete a file on your laptop, it gets deleted everywhere. They keep some version history (typically 30 days for OneDrive, 1 year for paid Obsidian Sync), but they're not designed as a safety net.

For a real backup, pick one:

| Option | What it gives you |
|--------|-------------------|
| **macOS Time Machine** (recommended on Mac) | Hourly local snapshots to an external drive or Time Capsule. Restore any file to any point in time. No IT approval needed. |
| **Your IT-approved cloud backup** | Backblaze, Carbonite, or whatever your company already uses. Continuous, off-site. |
| **Manual periodic zip** | Once a month: zip the vault and drop it on an external drive. Crude but works. |

If you're using OneDrive/Obsidian Sync as both your sync and your "backup," at least confirm you know how to restore a deleted file from version history before you need to.

---

## Obsidian Daily Notes plugin

Obsidian's built-in Daily Notes plugin (enabled by default) is compatible with this vault, but only if you align two settings:

- **New file location:** `daily/`
- **Date format:** `YYYY-MM-DD`

That way the daily file Obsidian creates when you press its keyboard shortcut is the same file `/today` reads and writes. If you change either setting, Obsidian and the `/today` skill will write to different places and you'll have a confusing split.

If you don't use Obsidian's daily-notes hotkey, ignore this — `/today` works fine on its own.

---

## Customize for your work

The vault ships intentionally minimal. To make it yours:

- **Create a `company/` folder** and drop a few markdown files describing your employer: org chart, current quarter's OKRs, the team's playbook, anything stable
- **Add `context/<area>.md`** — for each major work area (a product, an account, an initiative), create a context file Claude can load when relevant
- **Add domain folders that fit your work** — `customers/`, `vendors/`, `incidents/`, `decisions/`, whatever has natural categories. The skills don't care about specific folder names beyond the entity ones (`tasks/`, `projects/`, `people/`, `ideas/`, `meetings/`, `daily/`, `weekly/`)

---

## Troubleshooting

**Slash commands aren't autocompleting in VS Code** — Make sure the folder you opened in VS Code is the vault folder itself (the one containing `CLAUDE.md`), not its parent. Slash commands are loaded from `.claude/skills/` relative to the open folder.

**Claude says "I don't have permission to run X"** — The first time Claude tries a new command (e.g. running the helper script), VS Code may show a permission prompt. Click **Allow** and the request retries. Permanent permissions live in `.claude/settings.json`.

**Tasks not appearing in `/today`** — Ensure `due: YYYY-MM-DD` is in the frontmatter with exact ISO format. File must be in `tasks/`.

**Classification asking too many questions** — Be more specific: `"task: draft Q2 brief by Friday"` instead of `"Q2 brief Friday"`.

**Claude tries to use git or push something** — That should not happen with this template. If it does, tell it: "this is a local-only work vault, do not use git." Worth checking that `.git/` doesn't exist in this folder.

**Want to roll back changes Claude made** — Without git, you'll need OS-level versioning. macOS Finder's "Browse All Versions" works on individual files. For larger reverts, restore from your IT-approved backup tool.

---

## Design philosophy

1. **Local-first, always** — the vault is just markdown files in a folder
2. **Natural language in, structured markdown out** — `/new` does the classification work
3. **Nothing happens you didn't trigger** — no hooks, no schedules, no background work
4. **Plain markdown forever** — your data is portable to any other tool the moment you outgrow this one

---

## License

MIT. Originally derived from a personal "second brain" template; stripped of git automation and autonomous-agent features for use in work environments.
