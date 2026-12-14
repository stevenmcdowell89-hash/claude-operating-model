---
name: promote
description: Promote a sandbox experiment (experiments/<slug>) to its own GitHub repo and its own Todoist project. Use only when the owner runs "/promote <slug>", or approves a promotion. Never promote on your own initiative.
argument-hint: <slug>
---

# /promote <slug>

This graduates `experiments/<slug>` (label `CX_<Name>`) into its own repo and
its own Todoist project. It has **two gates** that need the owner, and you do
nothing past a gate until the owner clears it.

## Step 1: Plan, then wait (gate 1)

Read `experiments/<slug>/README.md`, its git history
(`git log --oneline -- experiments/<slug>`) and every task labelled
`CX_<Name>`. Then create a task in Front Desk **Needs me**
(`<needs-me-section-id>`) labelled `@C_Decision`. If a parent task started the
promotion, make it a subtask of that task. It should cover:

- **Proposed repo name**, with options if there's more than one sensible name,
  plus your recommendation.
- **Proposed route label** `CR_<Name>` and project name `<Name>`.
- **What moves:** the folder, how many commits, and the list of `CX_<Name>`
  tasks.
- **What's left behind:** a pointer README and the tag `sandbox/<slug>-final`.
- **Owner actions:** create the empty GitHub repo and reply with its name. Add
  the route to the dispatcher registry later.

**Stop here.** Go on only when the owner **completes** that task. A comment
with the completion is their answer, and may change the plan. Completing with
no comment means go with your recommendation. A comment without completing
is discussion: reply and keep waiting.

## Step 2: The owner creates the repo (gate 2)

The owner creates an **empty** GitHub repo and gives you `owner/name`. Attach
it with `add_repo` (access `push`). Don't create repos yourself.

## Step 3: Copy the folder with its history

Use a **subtree split**, not a plain copy, so the history comes with it:

```bash
git subtree split --prefix=experiments/<slug> -b promote/<slug>
git push https://github.com/<owner>/<name>.git promote/<slug>:main
```

Check it with `git log` on the new repo's `main`. It should show the
experiment's commits, with the files at the repo root.

## Step 4: Scaffolding in the new repo

Clone the new repo, add these files, commit and push:

- `CLAUDE.md`: this sandbox's conventions, adapted for a focus project. Use the
  new project's IDs and the `CR_<Name>` route. Drop the "sandbox / experiment
  folder" rules. Keep the Todoist write-back, sections, labels, no due dates,
  no GitHub links, and no secrets.
- `.claude/settings.json`: allow `mcp__Todoist__*` and deny
  `mcp__Todoist__delete-object`, the same as here.
- `docs/PLAN.md`: the goal, current state and phased next steps (a phase
  becomes a section if a Plan sub-project is added later).
- `docs/HANDOVER.md`: what exists, how to run and deploy it, the live links,
  known issues, the decisions made so far, and where history lives (the tag
  `sandbox/<slug>-final` in the sandbox repo).

## Step 5: Todoist project

1. Create the project `<Name>` under Claude (`parentId: <claude-project-id>`).
2. Add the sections in this order: **Requests**, **In progress**,
   **Needs me**, **Decided – awaiting results**, **Parked**.
3. Add a **Status** task labelled `@C_Status`. Its description holds the stage,
   latest build, what's running, blockers, what needs the owner, budget and
   next steps. You update it in place from then on.
4. Create the label `CR_<Name>`.
5. Move **every** task labelled `CX_<Name>` into the new project with
   `update-tasks` (projectId, and sectionId to match its current state).
   Moving keeps comments and history. Never re-create tasks.
6. On each moved task, replace `CX_<Name>` with `CR_<Name>`.
7. The `CX_<Name>` label now has no tasks. **You can't delete it**:
   `delete-object` is denied. Ask the owner to delete it as part of the
   final review (step 8).

## Step 6: Dispatcher registry (the owner does this)

Raise a Needs me `@C_Review` task saying: "Add route `CR_<Name>` → repo
`<owner>/<name>` to the dispatcher registry." **Don't edit the dispatcher
repo yourself.**

## Step 7: Close out the sandbox copy

```bash
git tag sandbox/<slug>-final        # the sandbox's last state, before removal
git push origin sandbox/<slug>-final
```

Then replace the contents of `experiments/<slug>/` with a single `README.md`
built from the template. Set **Status: promoted**, give the new repo name and
the Todoist project, the tag `sandbox/<slug>-final`, and the promotion date.
Commit and push to the session branch. Then redeploy the landing page
(`cd landing && npm run deploy`, as described in CLAUDE.md) so the experiment
moves to "Promoted & retired". Point its Preview link at the new project's
live link, if it has one.

Leave the `sandbox-<slug>` Worker alone. The new repo decides whether to keep
it, rename it or redeploy it.

## Step 8: Final review

Raise a Needs me `@C_Review`: **"<Name> promoted, check the repo and the
project."** Include the repo name, project name, how many tasks moved, the
tag, and the request to delete the `CX_<Name>` label.
