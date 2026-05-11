# Paste 2: Workspace CLAUDE.md

This is the file that turns a regular folder on your computer (or in Google Drive) into a workspace your AI knows how to navigate. One instruction file, one memory file, four content buckets.

## How to use this file

1. Pick where your workspace will live. Common options: a folder on your Desktop, a synced Google Drive folder, a Dropbox folder. If you use Claude Cowork, it's the folder you've connected to Cowork.
2. Create four subfolders inside it: `Projects/`, `Areas/`, `Resources/`, `Archive/`. That's the PARA method, see the note at the bottom for the source.
3. Copy the template below into a new file called `CLAUDE.md` at the root of your workspace.
4. Edit the "Quick Context" section so Claude knows who you are and what you do.
5. Edit the knowledge routing table to match your actual folders.
6. Create an empty `MEMORY.md` file next to `CLAUDE.md`. Leave it empty for now.

That's it. Your workspace is live.

## Why this works

The rule that matters most: keep your *instruction layer* flat. One `CLAUDE.md` at the root, one `MEMORY.md`, no scattered config files in every subfolder. That's what the AI reads to know who you are and where to look.

Your *content layer* can nest as deep as your work demands. A `Projects/big-launch/` folder with `research/`, `drafts/`, and `assets/` subfolders inside is fine. A `Projects/big-launch/research/competitive-analysis/2026-q2/` four levels deep is also fine if that's how the work actually organizes. Folder depth follows the shape of the work.

The trap is building a parallel instruction hierarchy: a `CLAUDE.md` per project, an `INSTRUCTIONS.md` in every subfolder, configs telling the AI new rules at every level. That's Architecture Cosplay. That's the version that buries information and makes Claude worse the deeper you go.

I learned this the hard way. My first version had 15 config files spread across folders, with rules syncing docs across multiple locations. I deleted it all and started over with the version below. Claude got better immediately.

---

## Template (copy everything between the lines below)

---

````markdown
# [Your Name]'s AI Workspace

One instruction file. One memory file. One index that points your AI at what it needs.

## How This Works

This file is the single entry point for your AI assistant. Instead of scattering config files through every subfolder, everything routes through here. Your AI reads this file, knows where to look in the content folders, and gets to work.

## Workspace Structure

```
CLAUDE.md          <- You are here. The single instruction file.
MEMORY.md          <- Session-level working memory (what your AI remembers between sessions)
Projects/          <- Active efforts with a clear end state
Areas/             <- Ongoing responsibilities, no end date
Resources/         <- Reference material, research, templates
Archive/           <- Completed, inactive, or superseded
```

Four content buckets. Based on the PARA method (Tiago Forte's Building a Second Brain). Inside each bucket, your folders can nest as deep as the work actually needs. The flat rule applies to the *instruction layer* (this file + MEMORY.md), not to your content.

**Optional layer:** If you use Obsidian or want a persistent knowledge vault, add one more root-level folder (e.g., `vault/` or `second-brain/`) with subfolders like `context/`, `daily/`, `intelligence/`, and `inbox/`. The PARA folders handle your work. The vault handles what you know. Read `04-when-you-need-a-vault.md` in the starter kit before you add this.

## Quick Context

[Replace this section with a short paragraph about you. Two or three sentences max. Examples of what to include: name, role, where you live, what this workspace is for, anything important about how you think or work. Claude reads this first so it can match your context without you re-explaining.]

## Knowledge Routing

Instead of burying context in subfolders, tell your AI where to look based on what the task needs.

| If you need to know... | Go here |
|---|---|
| Who I am and how I work | `Resources/about-me.md` |
| Current projects and status | `Projects/` folder |
| Reference material or research | `Resources/` |
| Unprocessed thoughts | `Resources/brain-dump.md` |

Add rows for whatever matters to you. Every path in your routing table should map to an actual folder or file in your workspace.

## Memory System

**MEMORY.md** is your AI's working memory. One file at the root, not scattered across folders.

- At session start, your AI reads it. No fanfare, just informed.
- Write to it only when you explicitly ask ("remember this," "don't forget," "make a note").
- Entries stay until you say otherwise.

That's the whole system.

## Session Triggers (optional, but useful)

Phrases you can use to make Claude do specific things without re-explaining each time. Add your own as patterns emerge.

| Phrase | What Claude does |
|---|---|
| "save this session" | Logs a session summary to a daily note |
| "remember this" | Adds an entry to MEMORY.md |
| "let's check in on everything" | Surfaces what's overdue or slipping across all projects |
````

---

## End of template

## Make it yours

1. Replace the `[Your Name]` header.
2. Fill in the "Quick Context" section with two or three real sentences about you.
3. Edit the knowledge routing table. Remove what doesn't apply. Add what does.
4. Resist the urge to add *instruction files* in every subfolder. Your content can nest however the work demands. The AI only needs one `CLAUDE.md` and one `MEMORY.md` at the root. Configs in every subfolder is the Architecture Cosplay trap.
5. The one exception: if you have a complex, long-running effort that genuinely needs its own context (an active codebase, a content pipeline with its own voice rules), drop a single `CLAUDE.md` inside that subfolder. When Claude works in that folder, it reads that one in addition to the root. Use sparingly.

## After you save it

You're now set up at the workspace level. Open a Claude Cowork session pointed at this folder and Claude will read `CLAUDE.md` and `MEMORY.md` automatically.

Next move: [Paste 3 - The RPI prompts](./03-rpi-prompts/) for any project that's bigger than a quick task.
