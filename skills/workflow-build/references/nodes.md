# Nodes: find, add, configure, wire

How to turn "this flow needs a step that does X" into a working node: find the right integration action, add it,
bind an account, set its props in the right order, wire it, and give it a known output type. Every tool here takes
`workflowId` (a string of digits) and edits the development draft only; nothing reaches live until publish.

## Contents
- What a node is
- Find the integration action
- Pick the account (connection)
- Add the node
- Read readiness and follow it
- Set props (literal, option-backed, optional, dynamic)
- Reload selectors
- Wire nodes
- Give the node an output type
- Native steps (no account needed)
- Pitfalls

## What a node is

A node is one configured step in a flow. It is an instance of an **integration action**: the integration's slug
(for example `registry_slack`) plus the action's key (for example `registry_slack-send-message-to-channel`). The platform's own
steps (Return response, If/Else, Ask AI, data records, HTTP) are integrations too and are added the same way.

The action defines the node's props, whether it needs an account, and what it returns. A node becomes usable in
stages, and each stage unlocks the next:

1. the action is chosen,
2. a connection is bound (when the action needs one),
3. props are set in dependency order (some props change which other props exist),
4. it is wired to the nodes it reads from,
5. its output type is known, so later nodes can read its fields.

Work through the stages in this order instead of writing all props in one batch: a prop written against stale
metadata is the most common cause of a node that looks configured and fails at run time.

## Find the integration action

1. `integration_search {query, kind?, limit?}` finds integrations and native steps by app name or capability.
   `kind` restricts matches to integrations that publish actions or trigger events.
2. `integration_action_list {integration?, query?, limit?}` returns the exact slug and key pairs. Give at least one of
   `integration` (list that integration's actions) or `query` (rank actions by intent; with both, ranking is narrowed
   to the integration). Each action says whether it can run and, if not, what blocks it: an admin rule or no account.
3. `integration_action_get {integration, key}` reads the action's static prop schema without contacting the provider.
   Read which props are required, which have remote options and which reload other props: that decides the order
   you will configure them in.

Use the exact slug and key the catalog returned. Keys are opaque, and display names collide across integrations, so
a key guessed from a name usually does not exist.

When no integration offers the operation, say so. The HTTP request action (`registry_http-http-request`) is for
calling a plain API the person asked for, not a way around a missing integration or a missing account. A new
integration is built with the `integration-build` skill.

## Pick the account (connection)

`connection_list {integration?, relation?}` lists the person's own connections and those shared with them in one
list. Each item has its owner, `relation` (theirs or shared), `via` (how it reached them), `can` (verbs) and
`blocked` (for example an expired account and who can reconnect it).

- One usable connection of their own: use it.
- Several: follow the person's stated preference, otherwise ask which account.
- Only a shared one: name it and its owner and ask before binding it, because the step will act as that account.
- None: add the node without a connection, then call `connection_connect_url {nodeSlug}` and show the returned link.
  The link is for the person to open in a browser and expires after 30 minutes. It is a handoff, not a finished
  authorization: call `connection_list` for that integration again to confirm, then bind the new id.

Never ask for a password, token or API key in chat.

Bind with `node_connection_set {nodeId, connection}`. This sets a fixed account: every run of the step uses it. A
step can also be set in the web app to use each person's own login; no MCP tool sets that mode, and such a step
never reports a missing connection.

Changing a node's connection invalidates every option that was looked up through the old account. Re-read the props
and re-select option-backed values afterwards.

## Add the node

`node_add {workflowId, flow, key, node?, name?, after?, output?, afterBranch?, connection?, props?, enableProp?}`

- `key` is the action key; `node` (the integration slug) is inferred from the key when omitted.
- `after` wires the new node to an upstream node at creation. `output` picks which output of `after` to wire
  (default the main one; `"error"` for its error path). Omit `after` for the first node of an empty flow.
- When `after` is a Router or If/Else, also pass `afterBranch` with the branch id from `branch_list`; that branch is
  wired to the new node.
- `name`: name the node after its purpose or the value it produces. The name is also the label later steps see.
- `props` may carry simple static values you already inspected; `enableProp` lists optional props to switch on.
  Leave remote options, reload selectors and their dependents for after creation, when you can read live metadata.
- `connection` is the connection id, when you already have it.

The result includes the new `nodeId`, `propsReadback` (what was actually stored) and `readiness`. Read both and fix
only what was rejected or is still missing.

Add nodes in execution order with `after`, so each new node is wired as it is created. Related edits:
`node_rename {nodeId, name}`, `node_duplicate {nodeId}` (same flow, no incoming edges), `node_delete {nodeId}`.
Prefer repairing a node in place: downstream bindings and subflow mappings point at its id, so replacing it breaks
them. Replace a node only when the action itself must change.

## Read readiness and follow it

`node_status {nodeId}` reports exactly what still blocks the node:

| Field | Meaning |
| --- | --- |
| `missingConnection` | The action needs an account and none is bound |
| `missingRequiredProps` | Required props that exist but have no value |
| `disabledRequiredProps` | Required props that only appear after another selector is set |
| `pendingReloadProps` | Selectors to set before the dependent props can be trusted |
| `dynamicSelectorNotes` | A selector holds an expression, so its dependents still reflect the last fixed choice (not a blocker; read it) |
| `outputTypeStatus` | `concrete`, `unresolved`, or `none` (a step with no output) |
| `readyForExpressions` | Connection and required/reload props are complete |
| `readyForRun` | The node can execute |
| `readyForDownstreamExpressions` | It can run and its output type is concrete; require this before later nodes read its fields |
| `next` | A hint for the next step; apply it with the matching tool |

Clear blockers in this order: connection, required reload selectors, the props they reveal, other static and
option-backed props, wiring that an expression needs, expressions, output type. Readiness does not check wiring;
`workflow_validate` does.

## Set props

Start with `node_prop_list {nodeId}`: it returns the visible props and the optional ones from the catalog, with
current values and stored expressions in readable form. Write only props that appear there.

`node_prop_set {nodeId, prop, ...}` takes exactly one value source:

| Source | Use for |
| --- | --- |
| `value` | A literal: text, number, boolean, null, object or array |
| `valueJson` | JSON text that must be kept exactly as written |
| `js` | An expression computed at run time (see expressions.md) |
| `rawExpressionJson` | Round-tripping an existing compiled expression; not for authoring |

The tool verifies what was stored and returns it. Treat a write as done only after that readback shows the value
you meant.

**Option-backed props** take their values from a list. `node_prop_options {nodeId, prop, query?, page?,
prevContext?, for?}` returns it and may contact the provider through the node's connection. `query` searches option
labels; continue a long list with `page` or the `prevContext` object the previous page returned; `for` previews
options under earlier values you have not saved yet, as `"prop=value"` entries. Each prop's `optionsAvailability`
tells you whether a list exists: `available`, `blocked_upstream` (an earlier selector, named in `blockedBy`, must be
set first), or `dynamic_upstream` (an earlier selector holds an expression, so no fixed list exists; write a known
exact id, or an expression).

When you set an option-backed prop, pass the option's value in `value` and its label in `label` (an array aligned
with the values; one element for a single choice). Many providers can only be searched by label, so a bare id
cannot be verified later.

**Optional props.** `node_optional_prop_list {nodeId}` lists the props that can be switched on or off.
`node_prop_set` on an optional prop switches it on automatically. `node_optional_prop_set {nodeId, prop, enabled}`
switches one explicitly; `enabled:false` also removes its stored value and may remove props that depended on it.

**Dynamic values.** A literal is stored as a literal: text such as `flow.name` or `{{name}}` in `value` stays text.
Anything computed goes through `js`.

## Reload selectors

Some props change the schema of the props after them: pick a spreadsheet and its columns appear; pick an action
type and its fields appear. Set such a selector alone, then re-read `node_prop_list` and `node_status` before
touching the dependents, because fields can appear, disappear or reset.

`node_prop_reload {nodeId}` contacts the provider and re-resolves the dependent props from the current values
without re-setting the selector. It returns `readiness` and `readinessDelta`, so you can see what changed.

A selector that will be dynamic at run time still needs one fixed choice first: set a concrete value, configure the
props it reveals, then switch the selector to an expression. The dependents keep the shape of the last fixed choice.

## Wire nodes

`node_connect {flow, from, to, output?}` draws an edge and makes the source's output available to the target as an
input. `output:"error"` wires the error path of a node that has continue-on-error switched on.
`node_disconnect {edge}` removes one edge; edge ids come from `flow_get`.

Router and If/Else outputs are wired per branch: `branch_connect`, or `node_add` with `afterBranch` (see
flow-control.md).

Wire before writing an expression that reads the upstream node: a value is only in scope once the edge exists.
After structural edits, run `flow_layout {flowId}` once so the canvas stays readable in the app.

## Give the node an output type

Later nodes can only read fields of an output whose type is known. Native steps and many actions have a fixed type.
An integration action whose response shape depends on the account or the chosen object starts `unresolved`. Resolve
it one of three ways, best first:

1. **Run it once.** `run_node {nodeId, inputs?}` executes the real action on development; a successful run adopts the
   observed shape onto that node (`outputTypeAdoption` in the result). This fires the real action, so agree a safe
   target first (see testing.md).
2. **Set the action's own output or data-type selector**, when it has one.
3. **Declare a sample.** `node_output_type_declare {nodeId, sample}` takes the provider's documented response as an
   object or a non-empty array of objects. Use it when running the action is unsafe or the person declined. The
   declared type is unverified until a real run confirms it; say so in your report.

Never make up a response shape: an invented field compiles and then resolves to nothing at run time.

`node_get {nodeId}` shows the node's action, inputs, outputs (with the output ids other tools ask for) and
connection. After a type is adopted or declared, re-read `node_status` and the expression context of the nodes
that read it.

## Native steps

These need no account. Discover their keys with `integration_search` like any other action.

| Step | Integration | What it does |
| --- | --- | --- |
| Return response | `registry_flow` | Fills the flow's declared outputs |
| Run flow, Run flow on list | `registry_flow` | Calls another flow once, or once per list item |
| If/Else, Router, Join Paths | `registry_flow` | Branching and converging |
| Set value | `registry_flow` | Named values from expressions, evaluated once per run |
| Run code | `registry_flow` | A sandboxed JavaScript function for exact reshaping |
| Wait | `registry_flow` | Pauses for a number of seconds (up to 30 days) |
| Ask AI | `registry_askai` ("Use AI") | One model call (see ai-steps.md) |
| Data records | `registry_data` | Create, get, update, update multiple, delete (see data.md) |
| Agent | `registry_agent` | Agent files and Slack posts as an agent (see ai-steps.md) |
| HTTP request | `registry_http` | A plain HTTP call |

**Run code** takes `inputDataType` (a selector that reloads), `input`, `code` (a function body that reads `input`),
`outputDataType` (default `text`) and `timeoutSeconds` (default 5, maximum 60). It has no network, files, packages
or timers. Use it for exact, testable transformations that the expression language cannot express.

Flow-control steps are covered in flow-control.md.

## Pitfalls

- **Guessing keys or prop names.** Take slugs, keys, prop names and option values from the tools' results.
- **Batching dependents with their selector.** Set the selector, re-read, then set what it revealed.
- **Trusting a write without the readback.** The stored value is what counts; `propsReadback` and `node_prop_list`
  show it.
- **An "active" connection is not a tested one.** The status says a sign-in exists; only a real request proves the
  provider still accepts it.
- **Reading fields from an unresolved output.** Check `readyForDownstreamExpressions`, not only `readyForRun`.
- **Replacing instead of repairing.** A new node has a new id; everything that referenced the old one must be
  reconnected and revalidated.
- **The Update record step writes every enabled field.** Enable only the fields that should change, and inspect the
  resolved values in a test run before relying on it.
