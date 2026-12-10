# Triggers: start a flow on a schedule, a webhook, an email or an app event

How to make a workflow start by itself: find the event, configure it, create the trigger, map the event into the
flow's inputs, test it with a replay, and understand what runs before and after publishing. Trigger tools take
`workflowId` and are for the workflow's owner.

## Contents
- How triggers work
- The ids, and which tool wants which
- Step by step: discover, configure, create, map, test
- Schedules
- Enable, disable, delete
- Development dispatch of real events
- Triggers, publishing and pause
- Why didn't it run?
- Pitfalls

## How triggers work

**One trigger starts exactly one flow.** A trigger is an event source (an integration slug plus an event key, with
its connection and props) attached to one flow. The kinds are:

| Kind | Integration slug | Event key |
| --- | --- | --- |
| Schedule | `registry_scheduled` | `registry_scheduled-new-scheduled-event` |
| Webhook | `registry_webhook` | `registry_webhook-new-webhook` |
| Email (a dedicated address) | `registry_email` | `registry_email-new-email-received` |
| App event | the app's integration | found with `trigger_search` |

**The event does not reach the flow by itself.** Each trigger has its own small canvas with a mapping node. That
node has one prop per input of the target flow, and each prop needs an expression that reads the event. Without the
mapping, the trigger fires and the flow runs with empty inputs. So the flow's inputs must exist before you map.

**Capture starts at creation; real runs start at publish.** Creating a trigger deploys a real source: a webhook
URL, an email address, a schedule, or polling of the app. From then on events are recorded. An ordinary event runs
the **published** release, so before the first publish a recorded event runs nothing. On development, an event runs
only when you replay it, or when development dispatch is switched on for that trigger (see below).

**A recorded event gives the trigger its type.** To map fields of an event you first pick a recorded event as the
sample; its shape becomes the trigger's output type. Some app triggers already come typed: then `trigger_create`
returns an `outputType` and you can map right away.

An agent that should act on a timer does not need a workflow; it gets an agent schedule (see the `agent-build`
skill).

## The ids

`trigger_create` returns several ids. They are not interchangeable, so keep them apart:

| Id | Looks like | Used by |
| --- | --- | --- |
| `triggerId` (canvas) | opaque text | `trigger_get`, `trigger_rename`, `trigger_set_enabled`, `trigger_test_events_set`, `trigger_delete` |
| `backendTriggerId` | a number | `trigger_event_list` and `trigger_replay`, passed in their `triggerId` argument |
| `triggerNodeId` | opaque text | `trigger_event_select` |
| `runSubflowNodeId` | opaque text | the mapping props (`node_prop_list`, `node_prop_set`, `expr_context`) |
| `eventId` | a number | `trigger_event_get`, `trigger_event_select`, `trigger_replay` |

`trigger_list {workflowId}` and `trigger_get {triggerId}` return them again if you lose track.

## Step by step

### 1. Agree when it should start

`trigger_create` needs `sourceBasis`, which states where the choice of trigger came from:
`explicit-in-request` (the person said it), `user-answer` (they answered your question), or
`inferred-from-existing-workflow` (you are preserving a trigger that is already there). No other value is accepted.
If the person did not say when the automation should run, ask one focused question first. For "every day at 9"
also ask for the timezone.

### 2. Find the event

`trigger_search {workflowId, query?, node?, eventsPerNode?, limit?}` lists integrations that can trigger and their
event keys. `node` returns the complete event list of one integration. Copy the slug and the event key exactly.

### 3. Resolve the props

`trigger_component_props {node, event, connection?, configured?, dynamicPropsId?}` returns the props, a correctly
shaped `propsExample`, `readyForCreate`, and `unresolvedOptionProps` (required choices still open). It may contact
the provider.

- Pass `connection` when the app needs an account (see "Pick the account" in nodes.md); omit it otherwise.
- For a prop with a list of choices, call `trigger_prop_options {node, event, prop, connection?, configured?,
  dynamicPropsId?, query?, page?, prevContext?}` and put the chosen option's **value** into `configured`.
- Call `trigger_component_props` again with the growing `configured` object until `readyForCreate` is true.
- The response's `id` identifies the current dynamic prop schema. Pass the latest one back as `dynamicPropsId` on
  each following call and on create, and keep every earlier value in `configured`.

Do not fill an open choice with a plausible-looking placeholder.

### 4. Create

`trigger_create {workflowId, flow, node, event, sourceBasis, connection?, props?, dynamicPropsId?}`

This deploys the real source and starts recording events. It is not idempotent: if a call seems to have failed,
check `trigger_list` before trying again, or you may end up with two triggers. Keep everything it returns: the ids
above, `webhookUrl` or `emailAddress` when the source has one, `schedule`, `outputType`, and `nextSteps`, which
lists what remains in order.

### 5. Make sure the flow has inputs

Declare the inputs the event should fill (`flow_input_add`). The mapping props appear only for inputs that exist.

### 6. Get a sample event and select it

Let one real event reach the source: post to the webhook URL, send an email to the address, create a record in the
app and wait for the next poll (polling triggers check at most about once a minute), or wait for the schedule.

- `trigger_event_list {triggerId: <backendTriggerId>, limit?}` lists recorded events, newest first (5 by default,
  up to 50), as short previews.
- `trigger_event_get {eventId}` returns one event's payload (very large payloads come back as a preview).
- `trigger_event_select {triggerNodeId, eventId}` makes that event the sample. This sets the trigger's output type
  and can invalidate mapping expressions written against an earlier sample.

Look at the payload before selecting it: pick an event that represents the normal case.

### 7. Map the event into the flow

On the `runSubflowNodeId` node: `expr_context` to see the event's fields, `node_prop_list` to see one prop per
flow input, then `node_prop_set {..., js}` for each. This node is created and wired by `trigger_create`; do not
add or connect one by hand.

### 8. Test on development

1. Run the target flow directly with `run_flow` and realistic inputs, so the flow itself is proven.
2. `trigger_replay {triggerId: <backendTriggerId>, eventId | payload, target?}` sends one recorded event (or a
   custom `payload`) through the trigger. `target` defaults to `dev`.
3. Read the resulting run (`execution_tree`, see testing.md) and check that the flow received the mapped inputs.

A development replay never reaches live, but the steps it runs are real: messages are sent, records change, usage
is spent. Agree a safe target first.

### 9. Publish, then verify

Before publishing, run `trigger_audit {workflowId}`: it covers every trigger in the workflow, not only the one you
touched, and reports which will start firing, which have development dispatch on, and any risk of double runs.
Publishing is described in the skill's main file. Afterwards an optional live check is
`trigger_replay {..., target:"live", confirmLive:true}`, which runs the published release for real and needs the
person's explicit go-ahead.

## Schedules

The schedule's `cron` prop is an object: `{"cron": "0 9 * * 1-5", "timezone": "Europe/Berlin"}` for a cron
expression, or `{"intervalSeconds": 900}` for a fixed interval. Always give the timezone explicitly. Without one,
the schedule uses the owner's profile timezone, and UTC if that is not set, which is rarely what "at 9" meant.

## Enable, disable, delete

- `trigger_set_enabled {triggerId, enabled}` switches a trigger on or off **in the draft**. The published trigger
  keeps its previous state until the next publish.
- `trigger_delete {triggerId}` removes the trigger from the draft; again the published one stays until publish.
  It has no confirmation step.
- `trigger_rename {triggerId, name}`.

"Stop for now" is a disable. "We no longer want this to start by itself" is a delete: a disabled trigger still
exists and can be switched back on. Do not delete the flow to get rid of its trigger; deleting a flow removes its
steps and its triggers.

When fixing a trigger's mapping, keep the trigger. Replacing it creates new ids and possibly a new webhook URL or
email address, which the sender then has to update.

## Development dispatch of real events

`trigger_test_events_set {triggerId, allowed, acknowledgeDualRun?}` makes real incoming events also run the
**draft** flow, not only replays. When the published release already runs on the same events, switching it on is
refused unless `acknowledgeDualRun:true` (only valid with `allowed:true`).

This is rarely needed. It runs a half-built flow on real traffic, and once the workflow is published with the
trigger enabled, each real event runs twice: once on the draft and once on live, both with real effects and both
spending usage. Use replay for normal testing. Switch this on only when the person asks for it after hearing what
it does, and switch it off (`allowed:false`) when the setup work ends, including when it is abandoned.

`workflow_publish` refuses while an enabled trigger has it on. The right response is to switch it off and publish
again. `acknowledgeDualDispatch:true` on publish is only for the uncommon case where the person knowingly wants
both.

Each acknowledgement belongs to one decision: `acknowledgeDualRun` to switching dispatch on,
`acknowledgeDualDispatch` to publishing with it on, `confirmLive` to one live replay. Never add one on your own
initiative.

## Triggers, publishing and pause

- **Before the first publish:** events are recorded, nothing runs live.
- **Publish:** enabled triggers in the published release start running their flows on real events.
- **Draft changes after that** (new trigger, changed mapping, disable, delete) wait for the next publish.
- **Paused workflow** (`workflow_set_paused`): events are still recorded but start no runs. Development replays
  still work. Publishing does not un-pause.
- **Idle source:** a schedule or polling source that no enabled trigger uses, neither in the published release nor
  in the draft, stops firing and records nothing (issue `source_idle`). It resumes by itself when an enabled
  trigger uses it again.

`trigger_list` and `trigger_get` show where a trigger stands: `devCanvasEnabled`, and under `deployment`
`liveCanvasEnabled`, `inLiveVersion`, `devDispatchArmed` and `dualDispatchLive`, plus recorded-event counts, the
last development and live runs, and `issues`.

## Why didn't it run?

Check in this order; each step rules out one layer.

1. `trigger_list`: is the trigger enabled, and attached to the intended flow? Read its `issues`.
2. `workflow_status`: is the workflow published, not paused, and is the draft ahead of live?
3. `trigger_event_list`: was an event recorded at all?
4. `trigger_event_get`: does the payload look like the selected sample?
5. `execution_list`: did a run start?
6. `execution_tree`: where did it stop?

No recorded event points to the source: delivery, the sender's configuration, or an idle source. A recorded event
with no run points to enablement, publish state or pause. A run with empty inputs points to the mapping. Works on
development but not live: compare the published trigger state, and remember that live runs read the live data
store (see data.md).

## Pitfalls

- **Assuming the payload fills the inputs.** Map every input on the mapping node.
- **Passing the canvas id to the event tools.** `trigger_event_list` and `trigger_replay` want the numeric
  `backendTriggerId`.
- **Taking a recorded event for a run.** Recording proves delivery, not execution.
- **Inferring the production schedule from a test.** The timing of a sample is a test artifact; ask.
- **Retrying `trigger_create`.** Check the list first.
- **Leaving development dispatch on.** It causes double runs after publish.
- **Publishing after touching one trigger without auditing the rest.** A start left enabled in another flow goes
  live with the same publish.
