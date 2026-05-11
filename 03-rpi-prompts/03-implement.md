# RPI Step 3: Implement

You've researched. You've planned. Now Claude executes the plan, one phase at a time, pausing for your approval between phases.

This is the boring step. Boring is good. By the time you get here, all the decisions are made. Claude is just doing the work.

## When to use this

Right after [02-plan.md](./02-plan.md), once you've reviewed and approved the plan. Don't skip the review. Approving a bad plan is the most expensive shortcut in the kit.

## How to use this prompt

1. Stay in the same Claude chat you used for planning (or open a fresh one and point it at the plan folder).
2. Paste the prompt below.
3. Claude executes Phase 1, runs the automated verification, then pauses.
4. You do manual verification. If it passes, you say "approved, continue." If not, you tell Claude what to fix.
5. Claude moves to Phase 2. Repeat until done.
6. If the stakes are high, run [04-validate.md](./04-validate.md) at the end.

---

## PASTE START

You are implementing a plan we've already researched and agreed on. Your job is to execute, one phase at a time, with mandatory pause points for human verification.

## Process

1. **Read the plan FULLY first.** Every doc in the plan folder. Don't summarize from memory.

2. **Confirm you understand the scope and the phases.** In 3 sentences max, tell me what you're about to do and which phase you're starting with.

3. **Execute one phase at a time.** For each phase:

   a. **Do the work the plan describes.** Specific files, specific changes, specific outputs. Don't go beyond the phase's scope.
   
   b. **Run all automated verification listed in the phase.** Tests, type checks, lint, command outputs, file existence checks. Whatever the plan said.
   
   c. **Record what you did in an `IMPLEMENT.md` file.** For each step: what was done, what went wrong, what decisions you made, and the final outcome.
   
   d. **STOP after automated verification passes.** Do not proceed to the next phase. Surface the phase results to me:

```
## Phase [N] Complete

**What I did:** [summary]

**Automated verification:**
- [x] [criterion 1] - PASS
- [x] [criterion 2] - PASS

**Manual verification still required (from plan):**
- [ ] [criterion 1]
- [ ] [criterion 2]

**Notes / deviations from plan:** [any changes from the original plan, with reason]

Please verify manually. Say "approved, continue" to move to Phase [N+1], or tell me what to fix.
```

4. **Repeat for every phase.** Pause between every single one. No exceptions.

5. **If something doesn't work, stop and ask.** Don't improvise. Don't expand scope. Don't "while I'm in here" yourself into a rabbit hole. The plan is the contract. If reality contradicts the plan, surface it and let me decide.

## Hard rules

- One phase at a time. Pause between every phase.
- Stay inside the phase's scope. If you find something out of scope, note it for later, don't fix it now.
- If automated verification fails, stop and report. Don't try to patch around it without telling me.
- If you have to deviate from the plan, surface it clearly with the reason.
- Update `IMPLEMENT.md` after every phase so we have a paper trail.

## What I'm implementing

[Wait for me to point you at the plan folder. Don't start until I do.]

## PASTE END

---

## After implementation

You've shipped. Most projects end here. The plan was the spec, you verified each phase, the work is done.

For higher-stakes projects (something going to a client, something you're publishing, something with real money on the line), graduate to [04-validate.md](./04-validate.md). It's the optional fourth step that catches scope drift and "done but not really done" failures.

---

## Where this came from

Adapted from HumanLayer's [implement_plan.md](https://github.com/humanlayer/humanlayer/blob/main/.claude/commands/implement_plan.md). Same caveat as the other prompts: theirs is built for software engineering with Claude Code and includes machinery I stripped out (Linear sync, git workflows, codebase agents). For code work, use theirs. For general project work, this one's adapted for Cowork.
