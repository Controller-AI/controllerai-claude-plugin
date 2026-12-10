# Flow control: skip, branch, loop, call, join, handle errors

How a flow decides what runs: guards that skip one step, If/Else and Router branches, loops over a list, calls to
other flows, joining paths, returning a value, and continuing after a failure. Note that the `branch_*` tools manage
the routes of a Router or If/Else node. They have nothing to do with versions of a workflow.

## Contents
- Choose the right primitive
- Guard one step (only-when)
- If/Else and Router (the `branch_*` tools)
- Loop over a list
- Call another flow (subflow)
- Join paths
- Return a value
- Wait and Set value
- Errors and continue-on-error
- What to test
- Pitfalls

## Choose the right primitive

| The person wants | Use | What happens at run time |
| --- | --- | --- |
| Skip one step when a condition is false | An only-when guard on that node | The node is skipped (`only_when_false`); later steps still run |
| Exactly one of several paths | If/Else | Branches are checked in order; the first match runs, otherwise Else |
| Every path that applies | Router | Each route is checked independently; all matches run, possibly several |
| The same work for each item of a list | Run flow on list (a loop) | A separate flow runs once per item, one after another, up to a cap |
| Reuse a piece of work | Run flow (a subflow) | Another flow is called with mapped inputs and returns its outputs |
| One step after whichever path ran | Join Paths | Paths converge into one node |
| The flow hands back a result | Return response | Fills the flow's declared outputs |
| Keep going when a step fails | Continue-on-error | The error is captured; the run ends `completed_with_error` |

Pick by the behaviour the person described, not by which is easiest to build. "Send a note if the status changed"
is a guard. "High priority goes to escalation, everything else to the queue" is If/Else. "International orders get
a customs check and high-value orders get a fraud check" is a Router, because one order can be both.

Conditions are expressions; see expressions.md for the language and for how compound conditions are written as
groups.

## Guard one step

`node_only_when_set {nodeId, js | groups | clear}` takes exactly one of:

- `js`: one boolean expression;
- `groups`: rows of conditions, AND inside a row, OR between rows, for example
  `[["flow.email.isNotEmpty()", "flow.units < 5"], ["flow.override === true"]]`;
- `clear:true`: removes the guard (not the node).

Check the condition first with `expr_validate {nodeId, js, mode:"onlyWhen"}` (no `prop`).

A false guard skips only that node. Steps after it still run and read nothing from it. When later steps must be
skipped too, guard them as well or use If/Else.

## If/Else and Router

Add the node like any other (`node_add` with the If/Else or Router key from `integration_search`). Then manage its
routes with the branch tools, all of which take the control node's `nodeId`:

1. `branch_list {nodeId}` returns the branches in evaluation order with their conditions, targets and ids. Read it
   first: you need the `branchId`s, and it shows what already exists.
2. `branch_update {nodeId, branchId, name?, js? | conditionJson?}` sets or changes a condition or a name.
3. `branch_add {nodeId, name?, js? | conditionJson?, allowDuplicate?}` adds a route. On an If/Else it is added
   before Else.
4. Wire each branch to its first step: `branch_connect {nodeId, branchId, to}` for an existing node, or
   `node_add {..., after:<controlNodeId>, afterBranch:<branchId>}` to create the step and wire it in one call.
5. `branch_reorder {nodeId, order}` sets the evaluation order of an If/Else. `order` lists every condition branch
   id once; Else stays last. A Router has no order, so it has no reorder.
6. `branch_delete {nodeId, branchId}` removes a route and its edge.

`conditionJson` has the same shape as a guard's `groups`.

How to think about each:

- **If/Else:** order is behaviour. Put the most specific condition first. Else is the fallback and takes no
  condition; do not write the opposite of the other branches for it.
- **Router:** routes do not exclude each other. If two can be true and only one should run, it is an If/Else.
- **A missing business rule is a question, not a guess.** If the person did not say what makes an order "high
  priority", leave the condition unset and ask. A condition invented from a sample value will look right in one
  test and be wrong in production.

Read `branch_list` again after edits. A branch without a condition or without a target is unfinished even if a test
run happens to pass.

## Loop over a list

Per-item work lives in its own flow that receives one item. Build the whole arrangement in one call:

`flow_for_each_scaffold {workflowId, flow, name, itemType, from + sourceOutput | listJs, listField?, itemField?,
itemName?, maxItems?, continueOnError?}`

- `flow`: the parent flow that has the list. `name`: the name of the new per-item flow.
- Where the list comes from, one of:
  - `from` (the node that produces it) with `sourceOutput` (that node's output id, from `node_get`). Add
    `listField` when the list is a field nested inside the output.
  - `listJs`: an expression that returns the list, for cases the first form cannot express. Not with `listField`.
- `itemType`: `text`, `number`, `date`, `boolean`, an existing `custom.*` type, a new `custom.*` type (then give
  its fields in `itemField` as `id:type[:display]` entries), or `dataRecord.custom.*` for stored records.
- `itemName`: the display name of the item input in the new flow.
- `maxItems`: the most items one run may process (default 500, maximum 10000). A longer list fails the loop before
  any item runs; it is never cut short silently. Set it deliberately when the real list can be longer.
- `continueOnError`: whether the loop goes on to the next item after one item fails.

The call creates the per-item flow, its typed item input, the loop node and the wiring together, and returns
warnings and `nextSteps`. Follow them in order. Then:

1. Build the real work inside the per-item flow. There the item is `flow.<itemInput>`.
2. If the parent needs results, declare outputs on the per-item flow and add a Return response there.
3. In the parent, the loop node returns one record per item: `index`, `status`, `error`, and the per-item flow's
   outputs under `outputs`.

Later changes go through `node_prop_set` on the loop node (props `maxItems`, `continueOnIterationError`).

Choose `continueOnError` with the person: on, one bad item does not stop the rest, and the steps after the loop
must cope with failed records; off, the first failure stops the loop. It only covers failures inside an item's run.
It cannot help when the list itself fails to resolve.

## Call another flow

1. Give the called flow its inputs and outputs first (`flow_input_add`, `flow_output_add`).
2. Add a Run flow node in the caller (`node_add` with the Run flow key).
3. `node_subflow_set {nodeId, flow}` points it at the target and generates one mapping prop per input of that flow.
4. Read them with `node_prop_list` and set each with `node_prop_set {..., js}`.

The mapping props are generated from the target's inputs as they are at that moment. After adding, removing or
renaming an input on the called flow, call `node_subflow_set` again and remap.

## Join paths

When exclusive branches should continue into one shared step, connect each branch's last node to a Join Paths node
and put the shared step after it. Wiring several branches straight into an ordinary node, or duplicating the shared
step on every branch, both lead to steps that never run or run twice.

Its `mode` prop decides how inputs combine (setting it reloads the other props, so re-read them afterwards):

- `passThrough` (default): passes on one field per connected path. Use it after a Router, where more than one
  path can have run.
- `chooseActivePath`: passes on the value of the single path that ran. Use it after an If/Else. It asks for
  `pathDataType`, the type every incoming path provides, so the branches must end in the same type. If no path
  ran, the flow stops at the join unless `continueIfNoActivePath` is on, in which case it continues with empty data.

## Return a value

A flow's outputs are filled only by a Return response node. Declaring an output does not fill it.

1. Declare the outputs first: `flow_output_add {flowId, display, type, name?, description?}`. The Return node's
   props are generated from the declared outputs, so an output added later needs the node re-read.
2. Add the Return response node after the step that produces the values.
3. Set one prop per output with `node_prop_set {..., js}`.

Give every path that can end the flow its own Return, including the "nothing found" path, so callers get a clear
result instead of empty outputs. Avoid two Returns on the same path.

## Wait and Set value

- **Wait** pauses the run for `seconds` (up to 2,592,000, which is 30 days).
- **Set value** computes named values from expressions once per run. Use it to name an intermediate result that
  several later steps read, instead of repeating the expression.

## Errors and continue-on-error

By default a failed step fails the run and nothing after it executes. That is the right behaviour for anything the
rest of the flow depends on.

`node_continue_on_error_set {nodeId, enabled}` changes this for one node. With it on:

- the node gets an Error output; wire a handler to it with `node_connect {..., output:"error"}` if the failure
  needs its own step (optional);
- steps on the main path still run and see no value from the failed node;
- the run ends `completed_with_error` instead of `failed`.

Turning it off removes the Error output and anything wired to it.

Use it for steps whose failure should not block the main result: a notification, a log line, optional enrichment.
Keep it off for steps that validate, charge, purchase, transfer or confirm, and do not switch it on to make a
failing run look green: the failure is still there, only quieter. On a loop node, node-level continue-on-error
lets the parent flow carry on past a loop that failed as a whole; it does not resume the remaining items.

## What to test

Run the flow (see testing.md) once per path the design implies:

- guard true and guard false;
- each If/Else branch and Else; for a Router, a case that matches several routes and one that matches none;
- an empty list, one item, several items, and a failing item if `continueOnError` is on;
- the error path of every node with continue-on-error.

Then read `execution_tree`: every skipped node should have a reason you expect. `only_when_false` means its guard
was false. `upstream_skipped` means it sits behind a branch or route that was not taken, or behind a step that failed.
A loop that finished is not proof that every item succeeded; read the per-item records.

## Pitfalls

- **If/Else used to skip one step.** A guard is simpler and keeps the rest of the path intact.
- **Router used where only one path may run.** Overlapping routes all fire.
- **Simulating order on a Router.** It has none; use If/Else when order matters.
- **Reading `item` inside the per-item flow.** It is a flow input there.
- **Changing a called flow's inputs without resetting the target.** The caller's mapping goes stale.
- **A flow that "returns nothing".** Check for a missing Return node, an unset output prop, or a path that never
  reaches a Return.
- **Continue-on-error on a critical step.** Downstream steps then run on missing data.
