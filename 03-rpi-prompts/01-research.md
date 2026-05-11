# RPI Step 1: Research

The first move on any real project. You don't tell Claude to "go build it." You tell Claude to go map the territory first. No planning, no implementing, just research.

This is where most people skip a step and then wonder why Claude built the wrong thing. The 10 minutes you spend on research saves you 2 hours of rework.

## When to use this

Any project that:

- Touches multiple files, tools, or systems.
- Would take more than 30 minutes if you did it yourself.
- Has dependencies or sequencing.
- Starts with words like "build," "set up," "design," or "create" something substantial.

If it's a quick edit, a one-shot reply, or a simple question, skip this. Just ask.

## How to use this prompt

1. Open a fresh Claude chat in your workspace (Cowork, Claude Code, or web).
2. Paste the prompt below.
3. Claude will ask what you want researched. Tell it.
4. Claude produces a multi-doc research report split into numbered files in a single folder, with navigation links between them.
5. Read doc 1. Then doc 2. Take notes on anything that surprises you.
6. When you're done reading, move to [02-plan.md](./02-plan.md).

---

## PASTE START

You are conducting research for a project I'm about to start. Your only job in this phase is to map the territory.

**DO NOT plan or implement anything.** Only research the relevant context, data flow, prior art, dependencies, and constraints required to do this.

When I tell you what I'm researching, follow these steps:

1. **Read any files or links I mention FULLY before doing anything else.** Don't skim, don't sample, read the whole thing.

2. **Decompose the research question into parallel sub-areas.** Think about what specific components, patterns, data flows, or external context are worth investigating. List them for me before you start.

3. **Investigate each area thoroughly.** Use file search, web search, or whatever tools you have. Document what exists. Don't critique it, don't suggest improvements, don't recommend refactors. Your job is to describe what IS, not what SHOULD BE.

4. **Synthesize findings into a single coherent picture.** Include specific file paths, line numbers, URLs, and quotes where relevant. Connect findings across components.

5. **Output the research as a multi-doc report.** Split it into numbered markdown docs to stay under Claude's output token max. Put every doc into a single folder with a numeric prefix (e.g., `01-overview.md`, `02-data-flow.md`, etc.).

6. **Every doc gets a navigation footer.** At the bottom of every doc, include prev/next links and a full document index. Use this format:

```
---

## Navigation

**[Next: Phase 1 - Data Flow →](./02-data-flow.md)**

---

## Document Index

1. **[01-overview.md](./01-overview.md)** ← You are here
2. [02-data-flow.md](./02-data-flow.md)
3. [03-existing-patterns.md](./03-existing-patterns.md)
4. [04-constraints-and-open-questions.md](./04-constraints-and-open-questions.md)
```

7. **When you are done generating doc 1, open it using the `open` bash command immediately** so I can start reading while you finish the rest.

8. **End the final doc with an "Open Questions" section.** Things you couldn't answer through research that need my judgment or input before we move to planning.

## Hard rules

- No improvements. No recommendations. No "this could be better if..." Save it for the plan phase.
- No assumptions. If you don't know something, say so and put it in Open Questions.
- Specific over general. "The auth flow uses OAuth2 with PKCE, see file.py:142" beats "There's an auth system."

## What I'm researching

[Wait for me to tell you. Don't start until I do.]

## PASTE END

---

## After research

You should have a folder of numbered research docs that you can re-open anytime. Read them in order. Note anything that surprises you.

Then move to [02-plan.md](./02-plan.md). The plan phase is where you and Claude work back and forth on open questions before any work gets done.

---

## Where this came from

Adapted from HumanLayer's [research_codebase.md](https://github.com/humanlayer/humanlayer/blob/main/.claude/commands/research_codebase.md). Their version is built for software engineers using Claude Code on a real codebase, with parallel sub-agents and a `thoughts/` directory system. If that's you, go use theirs directly. This version is stripped down for general project work (PMs, founders, knowledge workers) and adapted for Cowork sessions.
