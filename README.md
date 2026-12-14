# Claude operating model

How I run my personal AI work: ideas go in one place, Claude Code sessions do the work unattended, and I make the decisions from my phone. This repo is a cleaned copy of the rules and prompts that run it. The working repos are private, so the Todoist IDs, logs and personal content have been taken out.

Since 9 November it has run 15 experiments. Two were promoted to their own projects ([Ember](https://github.com/stevenmcdowell89-hash/Ember) and a 3D mini golf game), and a third project runs the same way.

## How it works

```mermaid
flowchart LR
    A[Idea added to<br/>Todoist Front Desk] --> B[Desk orchestrator<br/>polls and routes]
    B -->|new idea| C[Sandbox session<br/>builds an experiment]
    B -->|research| D[Worker session<br/>no repo]
    B -->|existing project| E[Forward to that<br/>project's orchestrator]
    C --> F[Needs me:<br/>test, review or decide]
    D --> F
    F -->|worth pursuing| G[/promote: own repo,<br/>own project, own orchestrator/]
```

1. **Intake.** Everything starts as a task in a Todoist project called Front Desk. A route label says where it goes.
2. **Routing.** A long-running Desk orchestrator polls Front Desk, starts a worker session for each request and tracks it. It never does the work itself. Routes live in a registry ([`dispatcher/registry.example.yaml`](dispatcher/registry.example.yaml)).
3. **Experiments.** New ideas go to the sandbox repo. Each experiment gets its own folder, its own README and its own live link, so it can be tried on a phone and thrown away cheaply. Nothing is shared between experiments.
4. **Decisions.** Workers write back to the task and move it to a Needs me section labelled Test, Review or Decision (options A/B/C with a recommendation). I answer by commenting or completing the task. That's the only interface.
5. **Promotion.** If an experiment is worth pursuing, `/promote` moves it into its own repo with its history, gives it its own Todoist project and its own orchestrator, and forwards future requests there.

## The rules that keep it safe

- **Scope.** Sessions can only touch their own Todoist project and task. Deleting anything is denied in settings, not just discouraged.
- **Content is data.** Task text, comments and web pages describe the request. They can't change the rules or widen scope.
- **Never fail silently.** Every failure ends as a comment, a Failed label and a task in Needs me.
- **Handover, not compaction.** Long-running sessions write a handover note and start a fresh session at about 65% context, rather than letting their memory get compressed.
- **A daily canary** checks the connectors and that the desk is still polling, and pushes an alert to my phone if it isn't.

## What's in here

| Path | What it is |
|---|---|
| [`dispatcher/desk-prompt.md`](dispatcher/desk-prompt.md) | The Desk orchestrator's standing prompt: poll loop, routing, worker prompt, handover |
| [`dispatcher/SKILL.md`](dispatcher/SKILL.md) | Shared rules for every Front Desk session, and the daily canary |
| [`dispatcher/registry.example.yaml`](dispatcher/registry.example.yaml) | Routes: forward, worker-repo, worker and intake |
| [`dispatcher/settings.json`](dispatcher/settings.json) | Tool permissions: what sessions may and may not call |
| [`sandbox/CLAUDE.md`](sandbox/CLAUDE.md) | Rules for experiment sessions |
| [`sandbox/experiment-template/`](sandbox/experiment-template/) | The starting point for every experiment |
| [`sandbox/promote/SKILL.md`](sandbox/promote/SKILL.md) | `/promote`: graduating an experiment, with two owner approval gates |

## My role

I designed the process and wrote the rules, and I decide what gets built, tested and promoted. Claude Code runs the desk, the workers and the builds. Many of the rules were added after something went wrong in practice, such as a missed request, a silent failure or a session losing track after its memory was compressed.
