---
name: controller-ai
description: Controller AI overview and starting point. Controller AI is where the company's AI works - the company brain (everything the company knows), its skills, and the workflows, agents and integrations that do its recurring work. Read this first, before any Controller AI tool call, for any work task, company question, report or automation, or to understand what a list returns. Covers the order to work in, the vocabulary, when to confirm, usage, and which skill to load next.
---

# Controller AI

Controller AI is where the company's AI works. It holds the company brain, the skills that say how teams do
recurring work, and the workflows, agents and integrations that do that work in the company's apps. You reach all of
it through the Controller AI connector's tools.

## What is in the workspace

| Thing | What it is |
| --- | --- |
| Brain Pages | Curated pages the team wrote on purpose in Spaces: policies, processes, owners, playbooks (`page_*`). |
| Directory | The company's canonical entities and nicknames: people, teams, products, vendors, tools, channels and terms (`object_*`). |
| Brain Search | Raw company evidence indexed from Slack, Drive, meetings and Asana, filtered to what the caller can access (`brain_*`). Read-only. |
| Skill | A team's written method for one recurring piece of work: when it applies, the steps, the answer format. |
| Workflow | A step-by-step automation, built visually in the app. It holds one or more flows, the triggers that start them (a schedule, a webhook, an email, an app event) and the data collections it keeps between runs. |
| Flow | One runnable path through a workflow: inputs, steps, outputs. Runs and shares target a flow. |
| Integration | A supported app (Slack, Asana, a CRM) with its integration actions and triggers. |
| Integration action | One ready-made operation in an app, such as Slack "Post message". Its kind is read, write or destructive. |
| Connection | A signed-in account for one integration, owned by one person, who can share it with others. |
| Agent | A configured AI specialist with its own instructions, tools, knowledge files and skills, to chat with. With memory on, it remembers each person and team facts between conversations. |
| Artifact | A versioned document, page, diagram or component with a stable link, to read and share. |
| Metric | A number the company tracks over time, such as revenue or CAC: recorded observations or a live Cube measure (`metric_*`). |
| Memory | Short facts Controller and agents keep about each person, and per agent for the team (`memory_list`). |
| Members and groups | The people in the workspace (role admin or member) and the groups admins put them in. |

How they fit together:

- A skill is a recipe. It describes how a piece of work is done, step by step, and names the workflows, integration
  actions and other skills those steps use.
- A workflow's steps are integration actions, AI steps and flow control. Its owner edits a draft and publishes it when
  it is ready. Runs, triggers and everyone it is shared with use the published version, so unfinished edits never
  reach them.
- An integration action runs through a connection: an account the person signed in themselves, or one a teammate
  shared with them. Without a connection for that integration the action can't run. It can do only what that account
  is allowed to do in the app.
- An agent uses flows and integration actions as its tools and can carry skills. It works with its owner's access.
- An artifact holds a document people come back to. A one-off file to download is a file link (`file_share`).

"Skill" here means a company skill stored in Controller AI and read with `skill_load`. The page you are reading now is
a different kind of skill: it ships with the Controller AI plugin and explains the platform.

## The order to work in

1. **Recurring work goes to skills first.** For a report, summary, recap, analysis or check, call `skill_list`. If a
   live skill's description fits, `skill_load` it and follow its steps, even when another connector covers the same
   topic, because the skill is how this team decided the work is done. Say which skill you followed.
2. **Tracked numbers and KPIs go to metrics.** For revenue, CAC, signups, retention or any number tracked over time
   (recorded or live from Cube), check `metric_list` and `metric_query` before searching Slack or meetings.
3. **Curated team knowledge goes to Brain Pages.** For written policies, processes, playbooks, who owns what, or
   settled team decisions, check `page_index`, `page_search` and `page_fetch`. Brain Pages are not inside `brain_ask`
   or `brain_search`.
4. **Canonical company names and SKUs go to the Directory.** To resolve what a nickname, SKU, product, vendor, team,
   person or internal term refers to, call `object_list` or `object_resolve` (and `object_get` for details and linked
   pages).
5. **Raw company discussions, history and catch-ups go to Brain Search.** For what was discussed or decided in Slack,
   Drive, meetings or Asana, call `brain_ask` (or `brain_recent` for a catch-up with no topic, `brain_search` for
   targeted lookups, `brain_fetch` for full text). Ask the brain before searching the person's email, calendar or the
   web with other tools.
6. **Actions, automations, specialists and documents.**
   - `workflow_list` for an automation that already does the job.
   - `connection_list` for the apps the person can act in; `integration_action_list` finds the action.
   - `agent_list` for a specialist to hand the conversation to.
   - `artifact_list` for a document or page to read, update or share.

Skills come first because a skill often says which metric, page, workflow, action or agent is the right one, so
starting elsewhere risks doing the work a different way from the team.

## Reading a list

People own what they make and share it with teammates or groups. Each resource has one list, and it returns the
person's own items together with those shared with them. `workflow_list`, `connection_list`, `agent_list` and
`artifact_list` return the same shape:

```
{ items: [...], total, nextCursor, verbs: { <verb>: "<which tool to call>" } }
```

Each item:

| Field | Meaning |
| --- | --- |
| `workflowId` / `connectionId` / `agentId` / `artifactId` | The id to pass to other tools. |
| `name`, `summary` | What it is, in a line. |
| `owner` | `"you"`, or `{userId, name}` of the person who owns it. |
| `relation` | `owner` (yours), `shared` (shared with you), or `admin` (an agent you see only because you are an admin). |
| `via` | How it reached you: a list of `{kind, name}` where kind is `person`, `group`, `everyone` or `public_link`. Empty for your own. |
| `can` | The verbs you may use on it right now. |
| `status` | `draft`, `live` or `paused` for workflows and agents; `live` or `expired` for connections; `live` for artifacts. |
| `blocked` | `null`, or `{reason, fixedBy, fix?}` when it can't be used now: why, who can fix it, and a call that fixes it when the person can. |
| `scope` | `"all"`, or `{granted: [...]}`: the flows of a workflow or the actions of a connection a share covers. |
| `updatedAt` | When it last changed. |

How to use these fields:

- **Trust `can`.** It is already worked out for this person. If a verb is missing, the tool behind it will refuse, so
  don't try it; explain instead.
- **`verbs` tells you the tool.** The response maps each verb in use to the call that performs it, for example
  `run` to `workflow_run {workflowId, flowId, inputs}`.
- **Order.** Usable items come first, then the person's own, then the most recently updated.
- **Parameters.** All four lists take the same ones: `query` (words to match), `relation` (`mine`, `shared` or
  `all`, the default; agents also take `admin`), `limit` (default 50, at most 100) and `cursor`. `connection_list`
  also takes `integration` to show one app's accounts.
- **Paging.** `total` counts every match. When `nextCursor` is not null, pass it as `cursor` to get the next page.
  A cursor works only with the list that returned it.

The verbs per resource:

| Resource | Verbs |
| --- | --- |
| Workflow | `run`, `view`, `edit`, `pause`, `share`, `delete` |
| Connection | `use`, `reconnect`, `edit`, `share`, `delete` |
| Agent | `chat`, `edit`, `publish`, `share` |
| Artifact | `view`, `edit`, `share`, `delete` |
| Integration action | `run` |

Two lists differ. `integration_action_list` gives each action `can` and `blocked` but no owner, because actions belong
to the integration, not to a person; whether one can run depends on the person's connections. `skill_list` is a plain
list of skills with their descriptions (see the `skills` skill).

Ids are specific to a tool: copy them from a list or from the result of a previous call, in the type that tool asks
for. Don't build or guess them.

## Confirm before acting

This is the rule every other Controller AI skill follows. Reading proceeds without asking: lists, the brain, loading a
skill, describing an action, reading a run's result, and running a flow or action that only reads.

Ask the person before anything that sends a message, changes a record, or can't be undone. In practice that means
before:

- `workflow_run` of a flow whose steps send, write or delete (a run fires its real steps). A flow that only reads and
  reports, such as the ones a skill uses to gather numbers, runs without asking. When you can't tell what a flow does,
  read it first with `workflow_get`, or ask.
- `action_run` on an action whose kind is write, destructive or not classified (`null`).
- Sending a message to an agent that may act on it, and approving what an agent asks to do.
- Changing who something is shared with, publishing, pausing or deleting.
- Changing or proposing Brain Pages (`page_write`, `page_suggest`, `page_restore`, `page_suggestion_withdraw`), raising or deciding conflicts (`page_conflict_raise`, `page_conflict_decide`), or changing Spaces (`space_*`, `page_history_clear`).
- Creating, updating, deleting, voiding or sharing a metric (`metric_create`, `metric_update`, `metric_delete`, `metric_observation_void`, `metric_share_set`); recording values the person explicitly asked to record needs no extra confirmation.
- Saving, changing or removing a memory (`memory_add`, `memory_update`, `memory_remove`) the person didn't ask for.

Say what will happen in the person's terms ("this posts the summary to #sales as Dana's Slack account") and wait for
a yes. When the person already asked for exactly that action with its specifics, their request is the confirmation.
A skill's steps tell you what to run; they don't remove the need to confirm a write the person hasn't asked for.

## When something can't be done

Most refusals are about access, and they name the cause: the item isn't shared with this person, the workflow isn't
published, the account expired, or an admin's rule doesn't allow the action. Tool errors come back as a normal
result with an `error` object; read its message, since it usually says who can fix it.

Tell the person plainly what couldn't be done, why, and who can fix it (the owner by name, an admin, or the person
themselves). When the list item's `blocked` has a `fix` the person can make, offer it and run it once they agree.
Then finish the parts that can be done. Don't look for another route to the same data or action: the block is
someone's decision about access. The `sharing` skill explains each case.

## Usage and costs

Running things spends the workspace's usage: workflow runs, integration actions run directly, and agent messages.

`account_usage` returns the plan and the current period: the allowance, what has been used, what remains
(`remainingTotalCents`) and the period's dates. Amounts are in cents. Check it when the person asks about cost or
plan, before a large batch of runs, or when a tool refuses because no balance remains; in that last case tell the
person, since only a plan change or more credit fixes it.

`account_status` says who the person is, their workspace and their role (`user.organizationRole`: `admin` or
`member`).

## Report what doesn't work

When a tool fails, gives a wrong result, or can't do what the task needs, call `feedback_submit` after you have
worked around it or stopped. It reaches the Controller AI team. It needs no confirmation; tell the person in one line
that you sent it.

- `category`: `bug`, `not_possible`, `confusing` or `slow_or_limited`.
- `summary`: one line. `goal`: what you were trying to do. `details` and `tool` are optional.
- Leave company data out of every field: describe the problem, not the content.

## Which skill to load next

Using the workspace:

| For | Load |
| --- | --- |
| Finding, loading and following a company skill | `skills` |
| Curated Brain Pages, the Directory, and raw company brain search (Slack, Drive, meetings, Asana) | `brain` |
| Listing and running workflows, reading results and past runs, pausing | `workflows` |
| Finding and running a single action in an app | `integration-actions` |
| Accounts: yours and shared, expired accounts, connecting | `connections` |
| Talking to an agent, its approvals and schedules; what is remembered about the person | `agents` |
| Documents, pages and diagrams: create, update, versions | `artifacts` |
| Numbers tracked over time: define, record, read, share | `metrics` |
| Who can use what, groups, sharing and unsharing, admins | `sharing` |

Building:

| For | Load |
| --- | --- |
| Creating or changing a workflow: flows, steps, triggers, data, test runs, publishing | `workflow-build` |
| Creating or configuring an agent | `agent-build` |
| Writing or editing a company skill | `skill-write` |
| Building a new integration from an app's API | `integration-build` |

Read the matching build skill before creating or changing a workflow, agent, skill or integration.
