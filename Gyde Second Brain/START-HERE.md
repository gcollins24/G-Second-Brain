# Start Here — Personalize Your Work Second Brain

Welcome. This doc turns this empty vault into *your* vault for work.

**Three steps:**

1. Open this file in VS Code or Obsidian. Fill out the sections below by replacing each `<!-- placeholder: ... -->` line with your own words. Skip anything you don't care about — Claude will work with what you give it.
2. Save the file.
3. Open the Claude panel in VS Code (Claude icon in the left sidebar), copy the prompt at the very bottom of this file, and paste it as your first message. Claude will read what you wrote and personalize the vault for you.

> **First time?** Install VS Code and the **Claude Code** extension from the VS Code Marketplace. Then **File → Open Folder...** and select this folder. Click the Claude icon in the left sidebar to start a session. (See `README.md` for the full walk-through.)

> **Don't worry about format.** Bullet points, full sentences, half-sentences — all fine. Claude will reshape it.

> **This template is local-only.** No git, no GitHub, no cloud agents, no background work. Everything stays in this folder on your machine. Personalization writes to `context/` and a few starter files — that's it.

---

## 1. About you

**Name:**
<!-- placeholder: your full name -->

**What you do:**
<!-- placeholder: role + company + one sentence on what that actually means day-to-day -->

**Team / department:**
<!-- placeholder: team name, who you report to, who reports to you -->

**Background — one paragraph:**
<!-- placeholder: prior roles, how you ended up in this seat. ~80 words. Optional. -->

---

## 2. Your work

**Current scope (1–5 bullets):**
<!-- placeholder: the buckets of work you actually own — products, accounts, areas, functions -->
- 
- 
- 

**Goals for this quarter (1–5 bullets):**
<!-- placeholder: what success looks like by end of quarter -->
- 
- 
- 

**12-month focus — one sentence:**
<!-- placeholder: if you nailed one thing this year, what would it be? -->

---

## 3. Working style

**How you like info delivered:**
<!-- placeholder: e.g. "terse bullets, no preamble" / "explain your reasoning" / "ask before doing big things" -->

**Async vs synchronous preference:**
<!-- placeholder: e.g. "async, plan-then-execute" / "back and forth is fine" -->

**What frustrates you:**
<!-- placeholder: e.g. "vague language, walls of text, sycophancy, repeating myself" -->

---

## 4. Brand voice (for things you write at work)

**Tone words (3–5):**
<!-- placeholder: e.g. "direct, dry, action-oriented, plain-spoken" -->

**Phrases or words you use a lot:**
<!-- placeholder: e.g. "let's go", "ship it", "y'all", "candidly" -->

**Phrases or words to avoid:**
<!-- placeholder: e.g. no exclamation points, no "delve", no "I hope this finds you well" -->

**Example of writing that sounds like you (paste a few sentences):**
<!-- placeholder: any work email/Slack/doc you wrote recently that feels like you -->

---

## 5. Your company

**Company:**
<!-- placeholder: name, industry, stage (startup / scaleup / enterprise / agency / etc.) -->

**Product / service in one sentence:**
<!-- placeholder: what your company actually does for whom -->

**Top 3–5 stakeholders you work with most:**
<!-- placeholder: e.g.
- VP of Sales (Jane) — weekly 1:1
- Lead engineer on platform team (Marco) — daily Slack
- CEO (Aisha) — biweekly review
-->
- 
- 
- 

**Tools you live in day-to-day:**
<!-- placeholder: e.g. Slack, Jira, Notion, GitHub, Salesforce, Gmail, Zoom -->

---

## 6. Key people you want to actively track

5–10 people. Format: **Name** — role / how you know them — why they matter.

<!-- placeholder: e.g.
- **Sarah Chen** — head of product — biggest cross-functional partner
- **Marcus Pereira** — top customer at Acme Co — quarterly check-ins
- **Dr. Mehta** — exec sponsor — monthly review
-->

- 
- 
- 
- 
- 

---

## 7. Active projects

3–5 things on your plate right now. Format: **Name** — one sentence on what it is — current status.

<!-- placeholder: e.g.
- **Q2 launch** — ship the v3 dashboard to all enterprise customers — active, targeting end of next month
- **Sales enablement refresh** — rebuild the deck library and battle cards — active, week 2 of 6
- **Acme renewal** — close the renewal at $400k+ — active, exec review next week
-->

- 
- 
- 
- 

---

## ✅ Done filling out? Run this prompt in Claude.

Open the Claude panel in VS Code (Claude icon in the left sidebar). Copy everything in the code block below and paste it as your first message.

```
You are the Chief of Staff for this work Second Brain vault. The user has filled out START-HERE.md in this directory with their context.

Do the following, in order:

1. Read START-HERE.md end-to-end. Read CLAUDE.md and .claude/reference/file-formats.md for system conventions and YAML frontmatter templates.

2. Generate context/about-me.md from sections 1 (About you) and 2 (Your work). Role + scope + goals + any working background worth keeping.

3. Generate context/working-style.md from section 3. How they want info delivered, async preferences, frustrations.

4. Generate context/brand-voice.md from section 4. Tone words, phrases used/avoided, example writing.

5. Generate context/company.md from section 5. Company, product/service, stakeholders, tools they live in.

6. For each person in section 6, create people/<slug>.md using the Person frontmatter from .claude/reference/file-formats.md. Slug = lowercase-hyphenated firstname-lastname (or firstname-team if no last name given).

7. For each project in section 7, create projects/<slug>.md using the Project frontmatter. Set status from what the user described (active/paused/etc).

8. Update context/_index.md to list every context file you created.

9. Confirm what was created (count of context files, people files, project files) and tell the user to try `/today` or `/new "..."` to capture their first item.

10. Ask the user if they're ready to delete START-HERE.md and WHAT-IS-THIS.md (the data lives in the generated files now). Only delete with their confirmation.

Skip any section the user left blank — don't make stuff up. If any section is ambiguous, ask one clarifying question before generating. Be terse in your confirmations; the user can read the diff.

Important: this vault is local-only. Do NOT run any git commands. Do NOT push anything anywhere. Do NOT connect to external services. Do NOT spin up background work.
```
