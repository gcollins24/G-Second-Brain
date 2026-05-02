# What is this?

A **work Second Brain** — a local Obsidian vault paired with an AI Chief of Staff (Claude Code). You dump tasks, ideas, project notes, meeting notes, and people into it; Claude classifies and files them; everything lives as plain markdown so it's portable, inspectable, and yours.

This is the **work-environment variant**: no git, no GitHub, no cloud agents, no background work. Everything stays on this machine, in this folder, and only happens when you trigger it.

Read this once. Then open `START-HERE.md` to make it yours.

---

## Folders

The vault ships with **entity folders** — the action layer. These are the only folders the skills know about.

| Folder | What lives here |
|---|---|
| `tasks/` | Single actions with due dates |
| `projects/` | Multi-step work with status + next action |
| `people/` | Coworkers, stakeholders, customers |
| `ideas/` | Half-formed thoughts to revisit |
| `meetings/` | Meeting notes (`YYYY-MM-DD-<topic>.md`) — attendees, decisions, action items |
| `daily/` | Daily plans (`YYYY-MM-DD.md`) |
| `weekly/` | Weekly plans + reviews (`YYYY-WNN.md`) |
| `outputs/` | Deliverables you produce (drafts, exports, reports) |
| `context/` | LLM context — who you are, how you work, your team |

### Domain folders (add as needed)

For standing knowledge that isn't an action — playbooks, runbooks, reading lists, decision logs — create a folder when you have something to put in it. The template does **not** ship empty domain folders. Common choices:

- `company/` — org chart, playbook, OKRs, policies
- `reading/` — articles, books, PDFs
- `journal/` — decision logs, post-mortems
- `reference/` — runbooks, process docs, archives
- `customers/`, `vendors/`, `incidents/`, etc. — whatever your work has natural categories for

**Routing rule:** if it has a verb ("draft X", "decide Y", "ping Z") it's an entity. If it's something to know, study, or revisit, it belongs in a domain folder you create.

---

## The slash commands

Type these into the Claude panel inside VS Code (Claude icon in the left sidebar). VS Code will autocomplete them as you type.

| Command | What it does |
|---|---|
| `/new <text>` | Quick capture. Describe anything; Claude classifies and files it as a task, project, person, idea, or meeting. |
| `/today` | Generates a daily plan from due tasks, overdue items, and active projects. |
| `/daily-review` | End of day. Walk through what you planned vs. what happened; update statuses. |
| `/sunday-plan` | Sunday-evening planning ritual. Writes `weekly/YYYY-WNN.md` for the week ahead. |
| `/weekly-review` | Friday review. Score the week, capture wins/friction, set roll-forward. Appends to the Sunday plan. |
| `/history` | Recently modified files (last 7 days). |

---

## What this template does NOT do

Other "second brain" templates in the wild include git auto-commits, GitHub sync, scheduled cloud agents that read Slack/Gmail/calendar, and `/delegate` for spawning background terminals. **All of that is removed here, on purpose.** This template:

- Is local-only — no git, no GitHub, no cloud
- Does nothing in the background — every action is something you triggered
- Doesn't connect to Slack, email, calendars, or any work system
- Doesn't run scheduled jobs

If your team eventually wants any of those features, they should be added consciously and reviewed with whoever owns IT/security at your company.

---

## Sync (optional)

The vault is local-only by default. If you want it on multiple devices, the README has a list of options — pick whichever your IT department already allows (OneDrive, iCloud, Obsidian Sync, etc.).

---

## What to do next

Open **`START-HERE.md`** in this folder and follow the instructions there to personalize the vault.
