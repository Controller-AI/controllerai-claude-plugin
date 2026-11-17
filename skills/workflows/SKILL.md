---
name: workflows
description: Workflows and flows in Controller AI (automations, runs, triggers, schedules): what they are and how to find, read, run and pause them. Use when someone asks to run an automation or flow, what a workflow does or needs, what a run returned, why it failed, when it runs next, or to pause one, their own or shared with them. To create or change one, use workflow-build.
---

# Workflows

## What a workflow is

A **workflow** is an automation one person owns. It holds one or more **flows**, plus the data and triggers they use.

A **flow** is the part you run. It works like a function:

- **Inputs**: named, typed values it needs (a date, an email address, a list of ids). Some are required.
- **Steps**: what it does in order, such as reading from a connected app, asking an AI model, storing a record or
  posting a message. Steps that touch an app do so through a connection, usually an account the owner chose.
- **Outputs**: named values it returns when it finishes.

A workflow has two versions. The **development draft** is where the owner builds and tests; every edit lands there.
The **published release** is what runs for real: `workflow_publish` copies the draft to live, and nothing the owner
changes afterwards reaches live until they publish again. A workflow that has never been published can't be run by
anyone except its owner in testing.

A flow starts in one of these ways:

- A person runs it (`workflow_run`).
- A **trigger** starts it by itself: a schedule, a webhook, an incoming email, or an event in a connected app. Each
  trigger starts exactly one flow.
- An agent uses it as a tool, or another flow calls it.

Owners share a published workflow with people or groups, either every published flow or chosen ones. A shared flow
runs **as the owner's automation**: its steps use the accounts the owner chose, so the person running it does not need
their own. The exception is a step the owner set to use the runner's own account; then the runner needs a connection
for that app (see the `connections` skill).

What you can do depends on your relation to the workflow:

| You are | You can |
| --- | --- |
| The owner | Everything: run, read every run in detail, pause, share, edit, publish, delete |
| Someone it is shared with | See the flows shared with you, run them, read the results of your own runs |

A person it is shared with never sees the steps, the accounts, the draft or other people's runs. That is by design:
they use the automation, the owner looks after it.

## Find a workflow

`workflow_list` returns the person's own workflows and those shared with them, in one list.

- `query`: words from the name or description.
- `relation`: `mine`, `shared` or `all` (default `all`).
- `limit` (default 50, max 100) and `cursor` (the previous page's `nextCursor`).

It uses the shared list shape (the `controller-ai` skill explains `owner`, `relation`, `via`, `can`, `blocked` and
`verbs`). What is specific to workflows:

- `status`: `draft` (never published), `live` or `paused`.
- `can`: owners get `run`, `view`, `edit`, `pause`, `share`, `delete`; people it is shared with get `run` and `view`.
- `scope`: `"all"`, or the flows the share covers.
- `flows`: up to five published flows with their input names; `moreFlows` counts the rest.
- `summary`: the description, cut short. `workflow_get` has the full one.

Read `can` and `blocked` before promising anything. If `run` is missing, look at `blocked`: "not published yet",
"paused by its owner" and "no shared flow is in the published release" are things only the owner can fix, so tell the
person who that is (`fixedBy`) rather than trying another route. For the person's own workflow, `fix` names the call
(publish, or resume).

An unpublished workflow of the person's own shows `flows: []`, because the list only reads published flows.

If nothing fits the request, say so. Don't run a workflow that only looks similar.

## Read what a flow takes and returns

`workflow_get` with `workflowId` shows what the person may see.

For someone it is shared with, it returns the **run view**:

- `description`, `owner`, `status`, `can`, `blocked`, `scope`.
- `flows`: each flow they can run, with `flowId`, `name`, `inputs` (`name`, `label`, `type`, `required`,
  `description`, and `enum` or `default` when set) and `outputs` (`name`, `type`, `description`).
- `yourRecentRuns`: their own last five runs (`executionId`, `flowId`, `status`, `startedAt`).
- `next`: the call to make to run it, or `null` when it is blocked.

The owner gets the workflow's details by default (description, labels, triggers, the apps it uses) and can pass
`view: "run"` to see exactly what people it is shared with see. That is the quickest way for an owner to check their
own published flows and inputs too.

Use the run view to answer "what does this do", "what does it need" and "what will I get back". Collect inputs from
it: ask the person for required values you don't have instead of guessing them.

## Run a flow

`workflow_run` starts a run of the **published release**. It never runs the draft.

- `workflowId`: an integer here (other workflow tools take the same id as a string).
- `flowId`: from `workflow_get`, `workflow_list` or the skill step that sent you here.
- `inputs`: an object keyed by input name (the label also works). Values are type-checked and required inputs are
  enforced; when something is wrong, the error lists what the flow takes.
- `waitSeconds`: how long to wait for it to finish, 0 to 120 (default 60).

It returns `executionId`, `status`, `finished`, and when finished the `outputs` or the `error`. Only the outcome comes
back, never the steps inside.

If `finished` is false the run is still going. Call `workflow_run_result` with the `executionId` (and `waitSeconds`,
default 30) until it finishes. Never call `workflow_run` again to "check": that starts a second run, and anything the
flow sends or writes happens twice.

Who can run: the owner, or anyone with a share that covers that flow. Typical refusals and what they mean:

- "isn't shared with you": ask the owner to share it.
- "isn't in the published release" or "has no published release yet": the owner has to publish.
- "paused by its owner": the owner has to resume it.
- not enough usage balance: the workspace has used up its balance; `account_usage` shows the plan and what is left.

## What a run does, and when to confirm

A run is real. Whatever the flow's steps do happens: messages are sent, records are created or changed in connected
apps, files are written, AI models are called. It also spends the workspace's usage balance. There is no dry run and
no undo from here.

So before running, work out what the flow will do from its name, description, inputs and outputs, and apply the
confirmation rule in the `controller-ai` skill:

- **It only reads and returns something** (look up a customer, build a report, summarize last week): run it.
- **It sends, posts, creates, updates or deletes something**, or you can't tell: say in one line what will happen and
  to whom, with the inputs you'll use, and wait for a yes. "This will post the weekly summary to #sales now. Go
  ahead?" is enough. If the person already asked for exactly that run, that is the yes.

After a run, report the outputs as they came back. Don't present an unfinished run as done.

## Runs and failures

A run ends as `completed`, `completed_with_error` (it finished, but a step failed on a path the owner chose to
tolerate), `failed` or `cancelled`. Until then it is `pending`, `running` or `paused`.

**If the workflow is shared with you**, you can see your own runs only:

- `workflow_get` → `yourRecentRuns` for the last five.
- `workflow_run_result` with an `executionId` for the status, outputs or error of a run you started.

When one fails, give the person the error text and what you ran it with. If the error is about the inputs, fix them
and run again once the person agrees. Otherwise the cause is inside the workflow, which only its owner can open:
name the owner and pass on the `executionId` so they can find the run.

**If you own the workflow**, you can read every run, including ones teammates, triggers and agents started:

- `execution_list` (`workflowId`, `limit`): recent runs with status, how each started (`manual`, `api`, `trigger`,
  `agent`), inputs, output and error message.
- `execution_tree` (`workflowId`, `workflowExecutionId`): the status of every step, across flows. Filter with
  `status` or `flowId`; page with `cursor`.
- `execution_node_get` (`workflowId`, `nodeExecutionId`): one step's output and the values it actually ran with.
- `execution_get` and `execution_flow_get` for the whole run or one flow in it.

To explain a failure, find the first step that didn't do what was expected (failed, or skipped when it shouldn't
have been), not the last error: later failures are usually consequences. A run that completed with empty output is
worth the same look. Explaining a failure is reading; fixing it means changing the workflow, which is `workflow-build`.

No tool reports what a single run cost. `account_usage` shows the workspace's plan and usage for the period.

## Pause and resume

`workflow_set_paused` with `workflowId` and `paused: true` stops the published release from starting new runs. Only
the owner can do it. While paused:

- Triggers still receive their events, but run nothing.
- `workflow_run`, agents using it as a tool and API calls are refused with a "paused by its owner" message.
- Runs that already started finish normally.
- The owner can still build and test in the development draft.

`paused: false` resumes it. Publishing does not resume a paused workflow; it has to be resumed on purpose.

Pausing is the right move when a live workflow is misbehaving (posting wrong data, looping, failing every hour) and
the fix will take time. It is reversible and deletes nothing. Because it also stops teammates and agents who rely on
the workflow, say that when you suggest it. Resuming does not run the events that arrived while it was paused.

## When it runs next

A flow runs by itself only if a trigger starts it, the trigger is enabled, and the workflow is published and not
paused.

Triggers are visible to the owner only:

- `workflow_status` (`workflowId`): whether it is published, paused, whether the draft is ahead of live
  (`needsPublish`), and `triggerCount` / `enabledTriggerCount`. Its `note` puts this in words.
- `workflow_outline` (`workflowId`): the triggers and the flow each one starts.
- `trigger_list` (`workflowId`), then `trigger_get` (`workflowId`, `triggerId`): each trigger's state and any
  problems with it.

A schedule runs in the time zone saved on the trigger, else the owner's profile time zone, else UTC, so say which one
when you tell someone a time. No tool returns a "next run at" time; work it out from the schedule, and say when you
can't.

Someone a workflow is shared with can't see its triggers. If they ask when it runs, say that the owner can tell them,
and offer to run it now if they may.

## Building or changing a workflow

Creating a workflow, editing flows or steps, adding a trigger, testing the draft, publishing and fixing a broken run
are the owner's work and are covered by the `workflow-build` skill. If the person doesn't own the workflow, the
change has to come from its owner.

## Related skills

- `skills`: the company's written methods; a skill step often names the flow to run.
- `connections`: the accounts steps run as, and what to do when one is missing or expired.
- `sharing`: sharing a workflow with people and groups, and removing a share.
- `agents`: agents that use workflows as tools.
- `integration-actions`: doing one step in an app directly, when no workflow is needed.
