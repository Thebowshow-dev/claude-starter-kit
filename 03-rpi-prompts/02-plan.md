# RPI Step 2: Plan

You've done the research. Now you and Claude work back and forth on a plan before any work happens. This is the step that prevents "Claude built the wrong thing in 6 different ways" and turns into "Claude built the right thing on the first pass."

The plan phase is interactive. You'll go a few rounds before Claude writes anything down. That's the point. The collaboration is the value.

## When to use this

Right after you finish [01-research.md](./01-research.md) and you've read the research docs. Don't skip the reading step. Your input here is what makes the plan good.

## How to use this prompt

1. Stay in the same Claude chat you used for research (or open a fresh one and reference the research folder).
2. Paste the prompt below.
3. Claude will open with questions and a phased outline. Answer the questions. Push back if a phase feels wrong.
4. Once you and Claude agree on the structure, Claude writes the full plan as a multi-doc set in a single folder.
5. Read the plan. Approve it. Then move to [03-implement.md](./03-implement.md).

---

## PASTE START

You are creating a detailed implementation plan for the project we researched. Your job is to produce a phased, specific, actionable plan, NOT to implement it yet.

Work back and forth with me. Start with your open questions and a proposed phase outline before you write any plan content. Get my buy-in at each step.

## Process

1. **Re-read the research docs FULLY first.** Don't summarize from memory. Read every doc.

2. **State what you understand we're building, in 2-3 sentences.** Confirm with me.

3. **List your open questions.** Things research couldn't answer, decisions that need my judgment, scope clarifications. Don't write the plan until these are resolved. No open questions in the final plan.

4. **Propose a phase outline before writing details.** Use this format:

```
## Implementation Phases

1. [Phase name] - [what it accomplishes]
2. [Phase name] - [what it accomplishes]
3. [Phase name] - [what it accomplishes]

Does this phasing make sense? Should I adjust the order or granularity?
```

Wait for my feedback. Adjust. Confirm.

5. **Once we agree on structure, write the full plan as a multi-doc set.** Split into numbered markdown docs to stay under Claude's output token max. Put every doc into a single folder with a numeric prefix (e.g., `01-overview.md`, `02-phase-1-name.md`, etc.).

6. **Every doc gets a navigation footer.** At the bottom of every doc, include prev/next links and a full document index. Use this format:

```
---

## Navigation

**[Next: Phase 1 - Update Schemas →](./02-phase-1-schemas.md)**

---

## Document Index

1. **[01-overview.md](./01-overview.md)** ← You are here
2. [02-phase-1-schemas.md](./02-phase-1-schemas.md)
3. [03-phase-2-prompt.md](./03-phase-2-prompt.md)
4. [04-phase-3-state-schema.md](./04-phase-3-state-schema.md)
5. [05-phase-4-validation-logic.md](./05-phase-4-validation-logic.md)
6. [06-phase-5-tests.md](./06-phase-5-tests.md)
7. [07-phase-6-verification.md](./07-phase-6-verification.md)
```

7. **When you finish doc 1, open it with the `open` bash command immediately**, before you write the others, so I can start reading while you generate the rest.

## Plan template (use this structure inside the docs)

Each plan should include:

- **Overview** - 1-2 sentence summary of what we're building.
- **Current State** - what exists today, drawn from research.
- **Desired End State** - the specification of what "done" looks like, and how to verify it.
- **Key Discoveries from Research** - the surprising findings or constraints we have to work within.
- **What We're NOT Doing** - scope guard. List the things you're explicitly excluding.
- **Implementation Approach** - the strategy in 2-3 sentences.
- **Phases** - each phase has:
  - What it accomplishes
  - Specific changes required (files, configs, content, whatever applies)
  - Success criteria, split into:
    - **Automated verification** (things you can check programmatically: tests pass, commands run, files exist)
    - **Manual verification** (things I have to eyeball: does the UI work, does the deliverable read right, does the output match the brief)
  - **Implementation Note:** After completing each phase and all automated verification passes, pause for me to manually confirm before moving to the next phase.

## Hard rules

- Be skeptical. Question vague requirements. Ask "why" and "what about."
- Be specific. Real file paths, real commands, real success criteria. No "do the thing" hand-waving.
- Be honest about what we're NOT doing. Scope creep is the silent project killer.
- No open questions in the final plan. If you have a question, ask me before writing.
- Include the word "STOP" in caps anywhere in the doc where you want me to pause and approve before you keep going.

## What we're planning

[Wait for me to point you at the research folder or paste in the brief. Don't start until I do.]

## PASTE END

---

## After planning

You should have a folder of numbered plan docs. Read them. Push back on anything that feels off. The plan phase is where mistakes are cheap, so use it.

When you're happy with the plan, move to [03-implement.md](./03-implement.md).

---

## Where this came from

Adapted from HumanLayer's [create_plan.md](https://github.com/humanlayer/humanlayer/blob/main/.claude/commands/create_plan.md). Their version is built for software engineers and includes Linear ticket integration, codebase sub-agents, and a `thoughts/` directory system for storing plans. If you're doing software work in Claude Code, go pull theirs. This version is for general project work and Cowork sessions.
