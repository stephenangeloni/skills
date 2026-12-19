---
name: implement-next-pr
description: "Pick the next PR-sized bundle of ready tickets, propose it in one line, and on confirmation build it like /implement-spec."
disable-model-invocation: true
---

The goal is one draft PR that closes a coherent **bundle** of tickets, built in order on one **integration branch**.

If the user names tickets, they are the bundle: go to step 4.

## Steps

1. Read the issue tracker the way `/setup-matt-pocock-skills` configured it; if it isn't configured, tell the user to run that skill. Collect the open tickets that are ready for an agent, with their bodies and blocking edges. Drop any ticket that an open PR or branch already covers.

2. Offer triage first. Collect the **near-ready** tickets: open tickets that are unlabeled, `needs-triage`, `needs-info` with reporter activity since the last triage notes, or ready but waiting on a human decision. Keep those that block a ready ticket, or share its files or area. If none remain, go to step 3. Otherwise list them, one line each on what it is and which ready ticket it would join or unblock, and ask whether to triage them first.
   - On yes, triage each one in turn with "Triage a specific issue or PR" in [`triage`](../triage/SKILL.md), then repeat step 1 so newly ready tickets join the pool.
   - On no, go to step 3 with the pool as it stands.

   This step is done when the user has declined, or every listed ticket has a new triage state.

3. Choose the bundle: the tickets that most belong together in the next PR.
   - **Rank** by how many other tickets each unblocks, then by severity (data, security, moderation and legal before polish), then by how recently it was decided.
   - **Bundle** tickets that form a blocking chain, tickets where one is a subset of another, and tickets that touch the same files or area.
   - **Exclude** any ticket that still waits on a human decision (a "To decide" section, an open question, "ask first"), or on a blocker outside the bundle.
   - **Size**: keep the bundle reviewable as one PR. When in doubt, split it.

   This step is done when every ready ticket is either in the bundle or ruled out.

4. Propose the bundle in exactly this form:

   `/implement #A, #B and #C in one draft PR, in that order, on a branch off main`

   Under it, write one short line per ticket on why it belongs. Add at most one alternative bundle in the same form. Then wait for the user to confirm.

5. On confirmation, run every step of [`implement-spec`](../implement-spec/SKILL.md) from step 2 to the end with the bundle as the task graph. Blocking edges from step 3 above decide the order; tickets with no edge between them run in parallel. The PR closes every ticket in the bundle.

   Where the repository's `AGENTS.md` sets rules for branches, commits, PRs or marking a PR ready, its rules replace those of `implement-spec`.
