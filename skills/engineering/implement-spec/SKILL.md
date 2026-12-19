---
name: implement-spec
description: "Implement the result of /to-spec and /to-tickets in code."
disable-model-invocation: true
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

The goal is the entire spec implemented on a single **integration branch**, with every ticket resolved the way the issue tracker closes work.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Delegate all hands-on work, including debugging, to subagents, each started with a fresh context window.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

## Steps

1. Read the spec and tickets to understand the task graph.

2. (optional) Use an **exploration subagent** to conduct any exploration required by the tickets - relevant codebase files or external documentation. Ensure the exploration subagent can save files - it should save its markdown notes in a directory outside the repo, accessible by all future subagents. This lets **implementer subagents** focus on implementation rather than exploration.

3. Create the integration branch. If the issue tracker closes work through PRs, or the user asks for one, open a draft PR after the first merge in step 5 (a branch with no commits ahead of main can't open one), marked as closing the spec and tickets.

4. Use a fresh **implementer subagent** for each ticket, each in its own worktree on its own branch. Each implementer subagent:
   - confirms its worktree is based on the integration branch before starting, and resets onto it if not;
   - calls the Skill tool with `tdd` to build the ticket;
   - merges the integration branch tip into its own branch;
   - when the ticket changed anything other than Markdown, calls the Skill tool with `sol-loop` on the ticket's own diff: the base is `git merge-base HEAD <integration branch>`, in place of the default-branch base;
   - merges the integration branch tip again if it moved during the review, and re-runs the checks;
   - writes its sol-loop ledger, with both sides of any dispute, to a file in the notes directory outside the repo (step 2's, or a new one);
   - reports in one line: **done** once Sol approves, with its `Reviewed with sol-loop:` line, or **stuck** when the sol-loop ends stuck or Sol cannot run; either way with the ledger's path.

5. Once an **implementer subagent** reports **done**, merge its work to the integration branch with a **merger subagent**. A **stuck** ticket stays unmerged: hold it and the tickets it blocks, keep working the rest of the frontier, and bring the dispute from its ledger to the user to decide.

6. If this changes the **frontier** of available tickets, kick off more **implementer subagents** to work on the new tickets. This allows for maximum concurrency.

7. Once all tickets are complete, call the Skill tool with `mattpocock-skills:code-review` on the integration branch. Fix all issues raised by the code review in a single fresh **implementer subagent**.

8. When the spec changed anything other than Markdown, hand the council to a fresh **council subagent**. It calls the Skill tool with `council` on the integration branch's diff against the default branch, pastes the spec and every ticket into the briefs, makes the fixes the judge rules for itself, and reports in one line whether the council approved, with the run folder. This step is complete when the council subagent reports that a ruling approved and the run is recorded.

9. If a draft PR exists, rewrite its body (keeping the closing references) with one `Reviewed with sol-loop:` line per ticket, comment the code review's reports on it and mark it ready for review. Otherwise, resolve each ticket the way the issue tracker closes work, and report the integration branch with each ticket's sol-loop result.

10. Clean up all **implementer subagent** worktrees.
