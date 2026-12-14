# Sandbox: experiments and POCs

This repo is the sandbox. Work comes from the Todoist **Front Desk** through a
dispatcher. The dispatcher starts a session here and gives it a Todoist task ID.
The full conventions are in the Todoist cheat sheet task `<cheat-sheet-task-id>`. If
this file and the cheat sheet disagree, the cheat sheet wins.

## Todoist IDs

| What | ID |
|---|---|
| Claude (parent project) | `<claude-project-id>` |
| Front Desk (project) | `<front-desk-project-id>` |
| · Requests | `<requests-section-id>` |
| · In progress | `<in-progress-section-id>` |
| · Needs me | `<needs-me-section-id>` |
| · Decided – awaiting results | `<decided-section-id>` |
| · Parked | `<parked-section-id>` |
| Cheat sheet task | `<cheat-sheet-task-id>` |

The Todoist MCP server is named `Todoist`, so its tools are `mcp__Todoist__*`.
`.claude/settings.json` allows all of them except `delete-object`, which is denied.

## Scope (hard rules)

- Only touch **the task you were started with and its subtasks**, plus tasks
  that carry **that experiment's `CX_<Name>` label**.
- **Never read** the Work or Personal projects, or anything outside Claude.
- **Never delete** anything in Todoist: tasks, comments, labels, projects or
  sections. Complete or move things instead. `delete-object` is denied in
  settings, so when `/promote` retires a `CX_` label, the owner deletes it.
- **No secrets in this repo.** That covers tokens, keys, passwords and `.env`
  files. Credentials are network secrets on the cloud environment, and the
  proxy injects them. Where a tool insists on an env var, give it a placeholder
  such as `CLOUDFLARE_API_TOKEN=proxy-injected`.

## Repo layout

```
CLAUDE.md                     these rules
.claude/settings.json         Todoist MCP permissions (allow all, deny delete-object)
.claude/skills/promote/       /promote <slug>: graduate an experiment to its own repo
experiments/_template/        copy this to start an experiment
experiments/<slug>/           one folder per experiment
landing/                      the `sandbox` Worker: a landing page listing every experiment
```

- Every experiment is **fully self-contained**: its own `package.json`, its own
  config and its own `wrangler.jsonc`. Nothing is installed at the repo root.
- Experiments **never import from each other**, and never use `../` to reach a
  sibling. To reuse something, copy it.
- `landing/` is infrastructure, not an experiment. It is the only thing allowed
  to read across `experiments/`, and only their `README.md` files, when it builds.
- Slugs are kebab-case, short and descriptive, e.g. `hello-sandbox`. The label
  name is the PascalCase version: `CX_HelloSandbox`.

## Session flow

1. **Read.** Fetch the task you were started with, its comments and its
   subtasks. Move it to **In progress**.
2. **Find or create the experiment.**
   - If the task already has a `CX_` label, it's an existing experiment.
     Find the slug in the task description and work only in
     `experiments/<slug>/`.
   - Otherwise it's a new experiment:
     - Pick a slug and copy the template:
       `cp -r experiments/_template experiments/<slug>`.
     - Fill in the README: Goal, Status `active`, Started (today), the label
       and the task ID.
     - Create the label `CX_<Name>` with `add-labels` and put it on the task.
     - Add `Sandbox slug: <slug>` to the task description, keeping the
       existing text.
3. **Do the work** inside the experiment folder. Commit and push to the
   session's branch.
   - If the result needs a link, deploy it as **its own Cloudflare Worker
     named `sandbox-<slug>`** so it opens on a phone and is easy to delete.
     See "Deploying" below. **Never give GitHub links.**
   - Put the link in the README's Preview link section.
   - **Redeploy the landing page** whenever an experiment is created, gets a
     link, or changes Name, Goal or Status. See "Landing page" below.
4. **Write back on the task.** Add a short comment covering what you did, the
   link and what's next. Then do one of these:
   - If there's something to try, move it to **Needs me** with `@C_Test`.
   - If there's something to read or check, move it to **Needs me** with
     `@C_Review`.
   - If nothing needs the owner, **complete** it.
5. **Questions or choices.** Create a **subtask** labelled `@C_Decision`.
   Give options A/B/C and your recommendation. Move the parent to
   **Needs me**.
6. **Failures.** Comment with what failed and why, add `@C_Failed`, and move
   the task to **Needs me**.
7. **Conventions.**
   - Set no due dates, unless something has a genuine real-world date.
   - Use `p1` only when it blocks you right now.
   - Follow-ups become **subtasks** of the task that started them.
   - A parent sits in the **most urgent section** of anything under it.
     Needs me beats In progress, which beats Decided, Requests and Parked.
   - Leave `@C_Ready` alone; it belongs to the dispatcher.

### Reading the owner's response

These follow the cheat sheet:

- **Comment and complete:** that's the answer. Act on it.
- **Complete with no comment:** a test passed, or a decision goes with your
  recommendation.
- **A comment describing problems:** that becomes fix work, as subtasks.
- **A comment without completing:** that's discussion. Reply, and decide
  nothing final.
- Questions stay open in Needs me until the owner closes them. **Never close
  a Needs me item yourself while it still needs the owner.**

### Suggesting promotion

If an experiment has been active for **3+ weeks**, or has **10+ tasks**
labelled with its `CX_` label, raise a Needs me `@C_Review` that suggests
`/promote <slug>`. Do this **once per experiment**, and record it in the
README Notes so it isn't repeated. **Never promote on your own.**

## Deploying (Cloudflare Workers)

The Cloudflare API token is a network secret on the environment, and the
proxy injects it into calls to `api.cloudflare.com`. It is not in this repo.
Each experiment that deploys has its own `wrangler.jsonc` with
`"name": "sandbox-<slug>"` and `"workers_dev": true`.

```bash
cd experiments/<slug>
npm install
# Look up the account ID at deploy time. Don't commit it.
export CLOUDFLARE_ACCOUNT_ID=$(curl -sS https://api.cloudflare.com/client/v4/accounts | jq -r '.result[0].id')
CLOUDFLARE_API_TOKEN=proxy-injected npx wrangler deploy
```

- The URL is `https://sandbox-<slug>.<account-subdomain>.workers.dev`. Open it
  with `curl` and check the response before you report it.
- **Known problems on a first deploy:**
  - The upload can fail with `502 Bad Gateway` through the proxy. Retry it.
  - It can say `This Worker does not exist` (10007) right after uploading.
    Run `wrangler deploy` again; the script exists by then.
  - The URL can keep returning `error code: 1042` with a live deployment.
    Turn the workers.dev route off, then on again:
    `POST /accounts/$CLOUDFLARE_ACCOUNT_ID/workers/scripts/sandbox-<slug>/subdomain`
    with `{"enabled":false}`, then `{"enabled":true,"previews_enabled":true}`.
    It answers within seconds after that.
- To remove an experiment, set Status `dead` in its README, redeploy the
  landing page, and ask the owner to delete its Worker in the Cloudflare dashboard
  (Workers & Pages, `sandbox-<slug>`). Don't delete it yourself.

## Landing page

**https://sandbox.<account-subdomain>.workers.dev** is the one address the
owner bookmarks. It's the Worker `sandbox`, built from `landing/`, and it lists
every experiment from its README:

- **Name** comes from the `#` heading.
- **Goal**, **Status** and **Started** come from their fields.
- **The link** is the first `https://` URL under `## Preview link`.

Active and paused experiments appear under Live; promoted and dead ones appear
under "Promoted & retired". Each card links to that experiment's own Worker.

```bash
cd landing
npm install
export CLOUDFLARE_ACCOUNT_ID=$(curl -sS https://api.cloudflare.com/client/v4/accounts | jq -r '.result[0].id')
CLOUDFLARE_API_TOKEN=proxy-injected npm run deploy   # rebuilds src/experiments.json, then deploys
```

- Commit the regenerated `landing/src/experiments.json` along with the README
  change.
- Check that the new or changed card appears with `curl` before you report.
- The page never fetches anything at runtime and holds no token. A README is
  the only source; there's nothing to edit by hand.
