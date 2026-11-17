# Testing: run, read the run, debug, check before publishing

How to prove a flow works: the four run tools, what a development run really does (it fires real actions), how to
read a run with the `execution_*` tools, how to find why a node failed, and what to check before publishing. These
tools are for the workflow's owner. People a workflow is shared with run it with `workflow_run` instead (the
`workflows` skill).

## Contents
- A test run is a real run
- Which run tool
- Inputs
- Run one node
- Run a flow
- Learn what an action returns (`run_discover`)
- Read a run
- Debug a failing or wrong run
- Before publishing
- Pitfalls

## A test run is a real run

Development is not a sandbox: every step does its real work and spends usage; only the data store is separate. The
rule for agreeing a safe target first is in the skill's main file ("Test runs are real"). If the person does not want
an action to run yet, don't skip verification silently: declare the step's output type from the provider's
documented response (`node_output_type_declare`, see nodes.md), say that it is unverified, and name the first real
run as the check.

## Which run tool

| Tool | Runs | Proves |
| --- | --- | --- |
| `run_node` | One node, on the draft, without the nodes before it | That node's configuration and account; its output type |
| `run_flow` | A whole flow, on the draft (or the published release on request) | Wiring, expressions that read other nodes, branches, the returned outputs |
| `run_discover` | One action on a throwaway node | What an action returns, before you add it to a flow |
| `trigger_replay` | A recorded event through a trigger | The trigger's mapping (see triggers.md) |

Start small, then widen: a node run to get the configuration right, then the flow run, which is the only one that
proves values passed from step to step.

## Inputs

`run_inputs {workflowId, nodeIdOrFlowId, flow?}` lists what a run accepts without running anything. Pass
`flow:true` when the id is a flow.

- For a flow: every declared input with its `id`, `name`, `displayName`, `dataType`, whether it is a list, and a
  `used` flag that says whether any step reads it.
- For a node: the flow inputs it references (`flowInputs`) and its wired inputs (`nodeInputs`).

Pass values in `inputs` as an object keyed by input id, name or display name. Values are type-checked, and
required inputs must be present.

- `null`, `""`, `false` and `0` are values you supplied, not "nothing".
- Dates are ISO-8601 text.
- Use realistic values. A test with `"test"` in every field proves little about filters, dates and branches.

## Run one node

`run_node {workflowId, nodeId, inputs?, waitSeconds?}` always runs on the draft.

The result has:

- `status`, `errorMessage`, and `skipReason` when the node did not run;
- `resolvedConfigs`: for each prop, the value it resolved to (`configValueProcessed`), whether it came from an
  expression, any `resolutionWarnings`, and an error if resolving failed. This is the most useful part: it shows
  what the action actually received;
- `output`: what the action returned;
- `outputTypeAdoption`: whether the observed output shape was adopted as the node's type. `adopted` or
  `already_typed` is the good case. `no_observed_output` means the run returned nothing to learn a shape from:
  expected for a step that only sends or deletes, and for a step that should return data a reason to rerun with
  inputs that do return something (if another real run is acceptable). An `error` here is something to report;
- `runScope`: what kind of run this was. `upstreamNodesExecuted` is false; `endToEndValidationRequired` is true
  when the node has wired inputs, which is the tool telling you to confirm with a flow run;
- `workflowExecutionId` and `nodeExecutionId` for reading it again later.

A node run does not execute the nodes before it. Flow inputs can be supplied, and a node that reads flow inputs
must be given all of them or the run stops before executing with `ISOLATED_FLOW_CONTEXT_REQUIRED`.

## Run a flow

`run_flow {workflowId, flowId, inputs?, target?, confirmLive?, waitSeconds?}`

- `target` is `dev` by default: it runs the draft.
- `target:"live"` runs the published release and needs `confirmLive:true` (and only then). It is the same as a real
  production run. Use it once, supervised, after a publish, when the person asked for a live check.

The result has `status`, `errorMessage`, `output` (the flow's declared outputs, as filled by its Return response
step), `nodeExecutions`, `outputTypeAdoptions` and `workflowExecutionId`. A successful development run adopts
output types for the nodes that ran; a live run does not change the draft.

**Waiting.** Both run tools wait up to `waitSeconds` (default 60, maximum 120). If the run is not done by then, the
result says `finished:false` and gives the execution id. The run is still going. Read it later with
`execution_get`; do not start it again, because a second start is a second real run with a second set of messages
and writes.

**How a run ends:**

| Status | Meaning |
| --- | --- |
| `completed` | Finished without a failure |
| `completed_with_error` | A step failed and was allowed to (continue-on-error); the expected result when you test an error path |
| `failed` | A step failed and stopped the run |
| `cancelled` | Stopped before finishing |
| `pending`, `running`, `paused` | Not finished yet; read it again later |

## Learn what an action returns

`run_discover {workflowId, node, key, connection, props?, enable?}` runs one action on a temporary node in a
scratch flow and deletes that node afterwards. `connection` is a connection id, or `"none"` for an action that
needs no account. It returns `observedOutputType`, the `output`, `resolvedConfigs` and the execution id.

Use it to see an action's response shape while deciding how to build. Keep in mind:

- it calls the real action and spends usage, so do not probe an action that sends, deletes or charges just to see
  its output; use a safe target or the provider's documentation;
- it types nothing in your flow. The node you later add still gets its type from its own run or a declared sample.

Testing the configured node in place is usually the better route.

## Read a run

Start from the `workflowExecutionId` a run tool returned, or find the run with `execution_list {workflowId, limit?}`
(recent runs, 10 by default, up to 100; each row shows status, what started it, input, output and error).

| Tool | Gives |
| --- | --- |
| `execution_tree {workflowExecutionId, flowId?, status?, limit?, cursor?}` | Every node's status across all flows of the run, in pages (50 per page, up to 200). Filter with `status` (a list) or `flowId`; continue with `nextCursor` as `cursor`, keeping the same filters and limit |
| `execution_get {workflowExecutionId}` | The whole run in one flat view |
| `execution_flow_get {flowExecutionId}` | One flow's nodes with their resolved configuration |
| `execution_node_get {nodeExecutionId}` | One node: status, output, resolved configuration |

Use the tree to find where to look and the node read to see what happened there.

A skipped node carries a reason: `only_when_false` (its guard was false) or `upstream_skipped` (it sits behind a
branch or route that was not taken, or behind a step that failed).

## Debug a failing or wrong run

Work from the front of the run, not from the last error. Later failures are usually consequences.

1. **Check what ran.** `workflow_status` tells you whether the draft is ahead of live. A development run tested the
   draft; a trigger or a shared run used the published release. A fix made in the draft changes nothing live
   until published.
2. **Find the first node that is not what you expect** in `execution_tree`: failed, skipped without a reason you
   intended, or missing altogether.
3. **Read that node** with `execution_node_get`, in this order:
   - resolved configuration: did each prop get the value you meant? An empty value on a prop that should be
     computed is the fault, even when the node is green;
   - output: did the action return the shape and values the next steps read?
   - status and error: did the provider or the platform reject the call, and what did it say?
   - what feeds it: did the nodes it reads from run, and are they wired to it?
4. **Fix the cause by its kind:**

| What you see | Look at |
| --- | --- |
| Input missing or wrong | Wiring, the branch connection, the test input you passed |
| A computed prop resolved empty | The expression's binding and field path, or the source really had no value (expressions.md) |
| Invalid option or account | The node's connection, props set out of order, an option from a different account (nodes.md) |
| Provider rejected the call | The connection (it may need reconnecting), permissions of that account, quota, the payload |
| Green node, wrong result | The choice of action, its props, the prompt of an AI step |
| Unexpected skip | The guard, branch conditions and their order, an earlier failure (flow-control.md) |
| Record lookup returns nothing | Which store the run used, field ids, how an omitted filter value behaves (data.md) |
| Flow returns empty outputs | The Return response step: missing, not reached on this path, or its props resolved empty |
| Works in a test, not from the trigger | Publish state, trigger mapping, live data store (triggers.md, data.md) |

5. **Re-read before editing**: props, status and expression context may have changed since you built the node.
6. **Rerun the smallest thing that failed, then the whole flow.** Rerun only after the earlier run has ended and
   you understand why it failed.

Report a provider's authentication failure by connection and error message. Do not ask for or repeat a credential.

## Before publishing

Publishing makes the draft the release that triggers, shared runs and agent tools use. Check, and tell the person
what you found:

1. `workflow_validate {workflowId}`: no errors (`valid:true`). Read warnings too. It covers props, connections,
   wiring, expressions, types, subflows, branches and triggers.
2. A flow run on the draft for each path that matters, read through to the outputs and to the effect where it
   lives: query the store for a data write, look at the provider's result for an integration action. A run id is
   not proof of the effect.
3. No step relies on an output type that was only declared, or say clearly which ones still do.
4. `trigger_audit {workflowId}`: you know which triggers will start firing, and none has development dispatch
   switched on.
5. Data: any record the published flows need to find is in the **live** store (data.md).
6. Test leftovers are cleaned up: test recipients replaced by the real ones, test records removed.
7. `workflow_status {workflowId}`: confirms what will change (draft ahead of live) and whether the workflow is
   paused. Publishing does not un-pause it.

Publishing itself, its acknowledgements and the check afterwards are in the skill's main file.

## Pitfalls

- **Treating development as safe.** It sends, writes and charges like live.
- **Green means done.** A `completed` run with empty outputs or an empty resolved prop is a failure until explained.
- **Red means broken.** `completed_with_error` is the correct result when you test a handled error path.
- **Proving an upstream value with a node run.** Only a flow run executes the steps before it.
- **Starting an unfinished run again.** Poll `execution_get`; a rerun duplicates the effects.
- **A finished loop taken as all items done.** Read the per-item records.
- **A development pass taken as live proof.** Live has its own release, trigger state and data.
- **Quoting a cost per run.** No tool reports it; `account_usage` has the workspace totals for the period.
