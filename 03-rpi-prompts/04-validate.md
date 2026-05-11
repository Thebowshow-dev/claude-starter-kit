# RPI Step 4: Validate (Optional, Graduate to This)

The honest pitch: I haven't fully used this step in my own work yet. It comes from the Claude Code community, where teams have built validation gates into their workflows for high-stakes coding projects. I'm including it because the pattern is real, it's documented, and it's the kind of thing you'd want before shipping something that matters.

If your project is low-stakes (personal blog post, internal doc, side-project tinkering), skip this step. The Implement phase is enough.

If your project is high-stakes (something you're publishing, something going to a client, anything where "done but actually not done" would cost you), graduate to this step.

## What Validate actually does

Validate is a quality gate that runs after Implement. It checks:

- Did we actually do everything the plan said we would?
- Are the success criteria from each phase real and verified, not just claimed?
- Did scope drift quietly during implementation?
- Are there gaps between "the plan said X" and "the output does X"?
- Anything missing that should have been there?

The output is a PASS / FAIL report with blocking issues called out, so you don't ship something that's 90% done with a hole in the middle.

For software, this means running tests, checking proof artifacts, verifying coverage. For non-code work, it means comparing the deliverable to the plan and listing what's done, what's partial, what's missing, and what changed scope without anyone discussing it.

## When to use this

- The deliverable is going to a customer, audience, or stakeholder.
- The cost of a missed detail is higher than the cost of an extra 15 minutes.
- You sense that scope drifted during Implement and you want a clean read on what actually got done.

If none of those apply, skip it. This is the "fancy chef's knife" of the kit, not the everyday spatula.

## How to use this prompt

1. Stay in the same Claude chat you used for Implement.
2. Paste the prompt below.
3. Claude produces a validation report comparing the plan to the final output.
4. If the report says PASS, ship it. If FAIL, fix the blocking issues and re-run.

---

## PASTE START

You are validating that the implementation we just completed matches the plan. Your job is to be a strict, honest reviewer. Don't grade on a curve. Don't excuse partial work. The point of this step is to catch what got missed.

## Process

1. **Read the plan FULLY.** Every doc in the plan folder.

2. **Read `IMPLEMENT.md`.** This is the record of what was actually done during implementation.

3. **Read the actual deliverable.** Whatever files, outputs, or artifacts were produced.

4. **Compare plan to reality.** For each phase in the plan:

   - List every success criterion (automated and manual).
   - For each criterion, mark it: PASS, PARTIAL, MISSING, or DEVIATED.
   - Cite specific evidence. "Phase 2 said the email draft would include a Calendly link. The draft includes the link. PASS."
   - Don't accept claims. Check.

5. **Look for scope drift.** Did anything get done that wasn't in the plan? Did anything get skipped silently? List both.

6. **Produce a validation report with this structure:**

```
# Validation Report: [Project Name]

**Date:** [date]
**Status:** PASS / FAIL / PASS WITH NOTES

## Summary

[2-3 sentence overall assessment]

## Phase-by-Phase Results

### Phase 1: [name]
- [ ] Criterion 1: PASS / PARTIAL / MISSING / DEVIATED - evidence
- [ ] Criterion 2: PASS / PARTIAL / MISSING / DEVIATED - evidence

### Phase 2: [name]
...

## Scope Drift

**Added (not in plan):**
- [thing] - [is this fine, or should it be removed?]

**Skipped (in plan but not done):**
- [thing] - [is this fine, or does it block ship?]

## Blocking Issues

[List anything that MUST be fixed before shipping. Be specific. Include the file or location.]

## Non-Blocking Notes

[Things that are imperfect but don't block ship.]

## Recommendation

SHIP / FIX BLOCKERS THEN SHIP / DO NOT SHIP

[1 sentence explaining the call]
```

## Hard rules

- Don't grade on effort. Grade on whether the output matches the plan.
- Cite specific evidence for every PASS or FAIL.
- If you can't verify something, mark it UNVERIFIABLE and explain why.
- Be willing to call FAIL on things that look done but aren't. That's the entire point of this step.

## What I'm validating

[Wait for me to point you at the plan folder and the deliverable. Don't start until I do.]

## PASTE END

---

## After validation

If the report says SHIP, you're done. If it says FIX BLOCKERS THEN SHIP, you have a clean punch list of what's left. If it says DO NOT SHIP, you have a decision to make.

The pattern is documented across the Claude Code community as the fourth step in "RPI with validation gates." See sources below.

---

## Where this came from

- [RPI Workflow: Research, Plan, Implement with validation gates](https://claude-codex.fr/en/advanced/rpi-workflow/) - Claude Codex
- [cw-validate plugin skill](https://www.claudepluginhub.com/skills/sighup-claude-workflow/cw-validate) - the formal validation skill in the Claude plugin ecosystem
- [The Claude Code Framework That Changed How I Ship Code](https://www.alexkurkin.com/guides/claude-code-framework) - Alex Kurkin's writeup of the four-phase pattern
- [Beyond Vibe-Coding: A Disciplined Workflow](https://blog.innogames.com/beyond-vibe-coding-a-disciplined-workflow-for-ai-assisted-software-development-with-claude-code/) - InnoGames blog
