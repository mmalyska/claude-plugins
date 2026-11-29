---
name: hermes-plan
description: "Shape a spec, plan and tasks.md so Hermes, the owner's home-lab agent, can run them: settled decisions, one-deliverable tasks with exact scope and checks, and separate human tasks. Use when the owner says Hermes will run the work, or asks whether a plan is ready for Hermes."
---

# Hermes-ready plans

## Execution boundary

This skill adds constraints to the existing Spec and Plan stages; it is not another lifecycle. Read
[the workflow contract](../../rules/common/workflow.md) and use [spec](../spec/SKILL.md) for requirements,
with the [plan](../../resources/workflow/plan.md) and [task record](../../resources/workflow/tasks.md)
resources for structure. Default STANDARD + SOLO; profile and topology are chosen as usual.

Writing a Hermes-ready plan does not start Hermes. The owner hands a merged plan to Hermes in Discord;
that message is the only dispatch. Never message Hermes, create its kanban cards or trigger its jobs
yourself, and never treat a plan, a merged PR or this skill as authority for another actor, delivery or
runtime change. Mandatory project gates and worktree-first still apply to writing the plan.

## What Hermes does with a plan

This describes the `run-plan` and `implement-task` skills (version 2.0.0) in
[`mmalyska/home-ops`](https://github.com/mmalyska/home-ops/tree/main/cluster/apps/ai/hermes-agent/skills).
They are the source of truth: if they change, update this skill.

- Hermes reads `.plans/<slug>/tasks.md` from the default branch, so the plan must be merged first. It
  creates one worker card per task, in file order, and the card links the task id instead of copying it.
- The worker has no memory. It reads the task, the spec and plan it links, and the repository's
  `AGENTS.md` files, then works in a fresh worktree of one repository.
- One card is one run of about 30 tool calls. The worker runs the repository's standard checks plus the
  checks the task names, records each as PASS, FAIL or NOT RUN, pushes the task branch and writes an
  `EVIDENCE` comment. It never opens a PR, merges, deploys or changes a cluster.
- The worker blocks only for a missing decision, missing access, a scope conflict, or `TOO LARGE` with a
  proposed split. A check it cannot run is NOT RUN, not a block.
- Hermes answers a first block only from the plan or the owner's messages. After a second block it
  stops and asks the owner. It never designs, never adds requirements and never edits a task: a wrong
  task is fixed by the owner in a merged change to `tasks.md`.
- When every task of a branch is done with no FAIL, Hermes opens one PR for that branch. The owner merges.

So every gap in the plan becomes a stopped card. Close the gaps while designing.

## Spec: settle everything first

Use the spec skill's template, and make sure that:

- every decision a task depends on is accepted by the owner; Open Questions is empty or names only
  questions no task depends on;
- the verification bar is explicit: the repository's standard checks, plus each extra check with its
  exact command. Run each extra check once during design to show it works in a worker's environment
  (below); a check you could not run there is not a task check;
- known tool limits are accepted up front, with what the owner will review instead at PR time;
- work only a person can do (runtime, secrets, external settings, consent-gated steps) is listed as
  human work, not hidden inside a task.

## Plan: map tasks to branches and PRs

In `plan.md`, besides the plan resource's fields, state:

- `Executor: Hermes (run-plan)`, and the repository or repositories involved;
- each PR as one branch with its tasks in order. Tasks on the same branch run one after another, and
  each continues the pushed branch. One branch belongs to one repository;
- the human tasks, with when each happens (before work, before merge, after merge) and what it blocks;
- what happens when a check is NOT RUN or a task blocks. Decide it now; do not plan an owner-decision
  card that only exists if something fails.

## Tasks: one deliverable each

Give every task in `tasks.md` this shape. Keep ids stable after the merge: Hermes uses them as card keys.

```md
## T3 - Add the exporter scrape config

- Repository: mmalyska/<repo>
- Base: main
- Branch: feat/<slug> (shared by T2-T4; T3 continues the pushed branch)
- Depends on: T2
- Files in scope: <exact paths>; nothing else
- Change: <the before and after, in a few sentences>
- Checks: the repository's standard checks; plus `<exact command>` (expect: <observable result>)
- Done: <at most five observable results>
- Not allowed: <exclusions that are easy to get wrong, or none>
```

A task is the right size when all of these hold:

- one repository, one branch, one deliverable;
- about 30 tool calls or fewer for a worker that starts from nothing;
- it builds no tool, harness, adapter or test framework unless that tool is the change itself;
- "Done" lists five results or fewer, each one the worker can see itself;
- every check names an existing command that runs in the worker's environment;
- an evidence-only task (no file change) runs commands that already exist, and its result fits in an
  evidence comment of about 40 lines.

Split anything bigger. A task that needs a tool first becomes two tasks: build the tool, then use it.
A task across repositories becomes one task per repository. A verification the tools cannot do moves
to the owner's review at PR time, or to a human task.

Human tasks use their own ids and say who acts:

```md
## H1 - Approve the DNS record (human)

- When: after the PR merges
- Do: <exact steps>
- Confirm: <how the owner checks it>
- Blocks: T5
```

## The worker's environment

Plan only checks that work under these limits:

- a Coder workspace over SSH, running as an unprivileged user, with `git`, `gh`, `mise`, `task`, `helm`,
  `kubectl`, `node`, `npm`, `python3`, `uv`, `jq` and `yq` (checked 2026-11-29). Anything else must be
  installable without root, for example through `mise`, `npx` or `uv`; check that during design. There is
  no `sudo` and no Linux namespaces (`unshare` fails);
- a GitHub token that can push branches but not merge, approve or delete; no cluster write access
  (`kubectl get`, `describe` and `logs` only); no secret values;
- a single command stops after about 7 minutes, so a wait polls inside commands of 6 minutes or less;
- no files from another workspace, the Hermes pod or a previous run, except what was pushed to a branch;
- no `apply_patch` command;
- Renovate cannot resolve `local>` presets with `--platform=local`.

## Readiness check

Before the plan PR is merged, go through `spec.md`, `plan.md` and `tasks.md` once and record the result in
`plan.md`:

- each task has every field above, and passes the size rules;
- each task check names an exact command that was run during design, or the task notes that it will be
  NOT RUN and why;
- each dependency points to an earlier task or a human task, and no task depends on a decision that is
  not recorded;
- each branch is in one repository, and the PR map in `plan.md` matches the task fields;
- human tasks name their timing, and runtime steps are human tasks only.

Record failures and fix them, or keep the plan in draft. This is your own pass, not independent review:
say so.

## After the merge

Tell the owner the plan is ready for Hermes and which slug to name. If a task has to change, change
`tasks.md` in a new PR and, once merged, the owner asks Hermes to run that task again. Do not ask Hermes to
edit a task, and do not edit a card.
