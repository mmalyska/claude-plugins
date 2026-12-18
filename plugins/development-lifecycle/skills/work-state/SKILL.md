---
name: work-state
description: "Keep the branch's state file current, committed and pushed, so a fresh agent (after a usage limit, a lost pod or a move to another machine) can continue from git instead of the old chat. Use at each milestone of multi-step work on a branch, before stopping, and when starting on a branch someone else began."
---

# Work state on the branch

## Execution boundary

This skill keeps state for work already in scope; it is not another lifecycle and it authorizes nothing new. It uses
the [handoff](../../resources/workflow/handoff.md) resource for structure and follows
[the workflow contract](../../rules/common/workflow.md). Mandatory project gates, worktree-first and the
repository's own rules come first. Never write secrets, tokens, private hostnames or transcript excerpts into a
state file.

## Why

A session can end at any time: a subscription usage limit, a pod restart, a lost volume, or the owner moving to a
laptop. After the prompt-cache hour, resuming the old chat rereads the whole transcript at full price, so the next
agent starts fresh from files. When a limit stops you, no quota is left to write anything. The state file must
therefore already be current and pushed.

## Find the state file

1. Read the repository's `AGENTS.md`. It says where a branch's state lives, for example "a branch `<type>/<slug>`
   working on a plan keeps its state in `.plans/<slug>/`" or "the state is in `docs/handoff.md`".
2. If the repository has no such line, use its existing handoff convention (a `handoff.md` beside the active plan, a
   `docs/handoff.md`). Tell the owner once that the line is missing, so the next agent finds it without guessing.
3. If there is no convention at all, keep the state in `handoff.md` in the active plan folder, or in
   `.plans/<slug>/handoff.md` named after the branch, and tell the owner.

When you start on a branch that someone else began, read its state file before anything else and continue from its
next step.

## What the state file holds

Keep it short: a cold reader with no chat history needs to act on it in a minute.

- **Where it stands:** branch, base, what is done (task IDs or commits) and what is in progress.
- **Decisions:** what was decided and by whom, with links to the documents that record them. Keep proposals
  separate from accepted decisions.
- **Waiting on the owner:** questions, approvals, steps only the owner can take.
- **Checks:** each as PASS, FAIL or NOT RUN, with the command and the reason.
- **Next step:** one exact, bounded action.

Replace stale text instead of appending a diary; git keeps the history.

## When to update it

At each milestone, update the file, commit it with the work, and push the branch:

- a task is done or a check result changed;
- a decision was made or a question came up;
- before a long-running command, a large change or a step that waits on someone;
- before you stop, hand over or run out of budget.

## Pushing

The owner allows agents to push **their own work branch** to keep its state safe: never the default branch, never a
force push. PRs may be opened without asking only for work in a plan the owner approved; merges and other delivery need
the owner's word. A repository's own rules still win. Where
they require the owner's word for every push, commit the state, say in your reply that it is committed but not
pushed, and ask once. An unpushed state file is lost with the machine's volume and never reaches another machine.

## Done when

- The state file names the next step and matches the branch's actual state (`git status` clean or explained).
- It is committed, and pushed where the rules allow.
