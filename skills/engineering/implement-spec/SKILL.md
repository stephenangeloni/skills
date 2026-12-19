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
   - reports **done** with the sol-loop ledger once Sol approves, or **stuck** with both sides of the dispute when the sol-loop ends stuck or Sol cannot run.

5. Once an **implementer subagent** reports **done**, merge its work to the integration branch with a **merger subagent**. A **stuck** ticket stays unmerged: hold it and the tickets it blocks, keep working the rest of the frontier, and bring the dispute to the user to decide.

6. If this changes the **frontier** of available tickets, kick off more **implementer subagents** to work on the new tickets. This allows for maximum concurrency.

7. Once all tickets are complete, call the Skill tool with `mattpocock-skills:code-review` on the integration branch. Fix all issues raised by the code review in a single fresh **implementer subagent**.

8. When the spec changed anything other than Markdown, call the Skill tool with `council` on the integration branch's diff against the default branch. Paste the spec and every ticket into the briefs. Run the council yourself; give each set of fixes the judge rules for to a fresh **implementer subagent**. This step is complete when a ruling says the council has approved and the run is recorded.

9. If a draft PR exists, rewrite its body (keeping the closing references) with one `Reviewed with sol-loop:` line per ticket, comment the code review's reports on it and mark it ready for review. Otherwise, resolve each ticket the way the issue tracker closes work, and report the integration branch with each ticket's sol-loop result.

10. Clean up all **implementer subagent** worktrees.
