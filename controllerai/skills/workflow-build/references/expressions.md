# Expressions

Expressions compute a node's prop values and conditions at run time: a flow input, an upstream node's output, a loop
item, stored records, a date calculation, a text template, a yes/no rule. This file covers the language, what is in
scope, the four `expr_*` tools, common patterns and the mistakes that produce a green run with empty values.

## Contents
- The language in one page
- What is in scope
- Tools, in the order you use them
- Conditions (guards and branch rules)
- Patterns
- Proving a value at run time
- Pitfalls

## The language in one page

An expression looks like JavaScript but is a small, typed language compiled for the workflow engine. A program is
optional `const` declarations followed by one final expression.

It is **not** JavaScript. There are no loops, assignments, `new` or `Date`, array or object literals, regular
expressions, optional chaining (`?.`), `JSON.stringify` / `JSON.parse`, or library methods. `&&` and `||` work only
inside a list predicate (below). Arithmetic, comparisons, templates, the ternary `a ? b : c` and `!` on a boolean
work. The operations that exist are the ones `expr_operation_list`
returns for each type; anything else is rejected by the compiler with a message that usually names the alternative.

**Everything is typed.** An expression can only read a value whose type is known. Types are:

- primitives `text`, `number`, `boolean`, `date`, and `file`;
- `custom.<name>`, a shape with named fields (a record layout, or a typed AI response);
- `dataRecord.custom.<name>`, a stored record of that shape, which also has `id`, `createdAt`, `updatedAt`;
- `list.<type>`, a list of any of these.

When an expression "cannot be written", the cause is almost always upstream: the source node's output type is not
known yet (see "Give the node an output type" in nodes.md), or the source is not wired.

**A literal and an expression are stored differently.** `node_prop_set` with `value` stores text exactly as given,
so `flow.name` or `${name}` inside a literal stays text. Computed values always go through `js`.

## What is in scope

| Name | What it is |
| --- | --- |
| `flow.<name>` | A declared input of the flow this node is in |
| `inputs.<name>` | The output of an upstream node that is wired into this node |
| `process` | This node's own result: `process.data`, `process.error` |
| `item` | The current loop item, only where the context lists it |
| `workflowData("custom.x")` | The stored records of a collection, on the rail the run uses (development or live) |
| `now` | The current date and time |
| `isLiveVersion` | `true` in the published release, `false` in a development run |
| `const name = ...` | Your own named intermediate values |

The exact names are generated from display names and de-duplicated, so they cannot be guessed from a label.
`expr_context` returns them; copy them from there.

Some upstream outputs arrive wrapped: the value is under `.data` (and the failure under `.error`, for an error
output). `expr_context` tells you when this applies by giving the ready-to-use accessor (`dataJs`, `errorJs`) and a
note. Use the accessor it gives; do not add `.data` on your own.

## Tools, in the order you use them

Each takes `workflowId` and the `nodeId` of the node the expression belongs to.

1. **Wire first.** A source that is not connected is not in scope. `expr_context` lists such sources under
   `unwiredUpstreamOutputs`: that is a hint to connect them (`node_connect`, or `branch_connect` for a Router or
   If/Else output), not something you can read yet.
2. **`expr_context {nodeId, prop?, methods?}`** returns what this node can read: each input with its exact
   expression (`js`), type and fields; `process`; `item` and `workflowData` where available; the constants; the
   schemas involved; and, with `prop`, what type that prop expects. An input whose type could not be determined
   carries a `remediation` telling you how to fix it. `methods:true` adds the full operation list.
3. **`expr_operation_list {type?}`** lists the operations per base type (`text`, `number`, `boolean`, `date`,
   `custom`, `list`, `file`). A list type such as `list.custom.lead` maps to `list`.
4. **`expr_validate {nodeId, js, prop?, mode?}`** compiles the expression against the node's real scope without
   saving. Pass `prop` so the result type is checked against that prop. For a condition, pass `mode:"onlyWhen"` and
   no `prop`.
5. **Save it.** `node_prop_set {nodeId, prop, js}` for a prop (it compiles, writes and reads back);
   `node_only_when_set` for a guard; `branch_add` / `branch_update` for a branch condition.
6. **`expr_decompile {nodeId, prop}`** returns a stored expression as readable source. Use it to read what is
   there before changing it, and to confirm what was saved.

Read the context again after anything that changes scope: rewiring, renaming a flow input, changing a data type,
changing a dynamic selector, or resolving an upstream output type.

## Conditions

A guard (`node_only_when_set`) or a branch rule (`branch_add`, `branch_update`) is a boolean expression.

`&&` and `||` are not accepted in a condition (or anywhere outside a list predicate). Compound rules are written as
groups: a list of rows, where the conditions inside a row must all hold (AND) and any one row is enough (OR). Each
condition is its own expression string and is compiled separately.

```json
[["flow.email.isNotEmpty()", "flow.units < 5"], ["flow.override === true"]]
```

means (email present AND units below 5) OR override. Pass it as `groups` to `node_only_when_set` or as
`conditionJson` to the branch tools. A single simple condition can go in `js`.

Inside a list predicate (`.filter(row => ...)`), `&&` joins several conditions; `||` only joins single conditions
and can't be mixed with `&&`. Elsewhere, write scalar AND as `a ? b : false` and OR as `a ? true : b`.

Make a missing value fail a comparison on purpose, with a same-type fallback: `(flow.unitsLeft ?? 5) < 5` is false
when the number is missing.

## Patterns

These show structure. Take every name and operation from `expr_context` and `expr_operation_list`.

**Text template.** A backtick template returns text.

```js
`Hello ${flow.firstName.trim()}, order ${inputs.order.id} is ready`
```

**Fallback of the same type.** `??` takes a literal of the value's type; it isn't available on dates or on
structured values (branch on `.isEmpty()` instead). `0` and `false` are real values; a fallback only replaces a
missing one.

```js
flow.count ?? 0
flow.label ?? "unknown"
```

**Yes/no rule.**

```js
flow.email.isNotEmpty()
inputs.score >= 80
```

**Either-or value.** `cond ? a : b` returns a number when both branches are numbers, a boolean when both are
booleans, and text otherwise. Keep both branches the same type when a later step needs a number or boolean.

**Dates.** A `date` value takes date operations directly. Text must be converted first with `.toDate()`; epoch
text needs its unit, `.toDate("epoch_seconds")` or `.toDate("epoch_millis")`. Shift with `.plusDays(n)`,
`.plusHours(n)` and the like (a negative number goes back; the amount is a literal). Format with
`.format("YYYY-MM-DD")`.

```js
inputs.createdAt.toDate() > now.plusDays(-7)
```

**Stored records.** Filter right after `workflowData`, then sort by a field.

```js
workflowData("custom.lead")
  .filter(row => row.status === "active")
  .sortBy("createdAt", "desc")
```

The collection must exist on the rail the run uses, and it holds only that rail's records (see data.md).

**Optional filter input.** A filter compares against whatever value arrives, including an empty one, so an omitted
optional input does not switch the filter off by itself. When leaving the value out should mean "no constraint",
say so explicitly:

```js
workflowData("custom.lead").filter(
  row => row.ownerId === flow.ownerId,
  { ignoreEmptyConstraints: true }
)
```

This options object is the one object literal the language accepts. Decide this per filter with the person, and
test both the supplied and the omitted case.

**Lists.** `.filter`, `.some`, `.find` and `.every` take the same kind of predicate, which compares a field of each
item. `.map` picks one field per call. `.first()`, `.last()` and `.item(n)` pick items; `.sum()`, `.average()` and
`.length` aggregate; `.join(", ")` makes text. A list field supports membership: `row.tags.includes(flow.tag)`.

**JSON text for an HTTP body.** There are no object literals, so build the document as a template of complete JSON
tokens. `.jsonEncode()` returns a JSON-safe token for a text or boolean (already quoted where needed);
`.stringify()` serializes a custom object or a list.

```js
`{"message":${flow.name.jsonEncode()},"payload":${flow.user.stringify()}}`
```

**Loop item.** In the loop node's mapping, where the context lists `item`, use `item` (or `item.email` for an
object). Inside the per-item flow the item is an ordinary flow input: `flow.<itemInput>`, never `item`.

**Loop results.** The loop node returns one record per item, with `index`, `status`, `error` and the item flow's
outputs under `outputs`. Keep failed iterations out of a total by filtering on status before reading outputs.

## Proving a value at run time

A successful compile proves syntax and types. It does not prove the value is there when the flow runs.

- `run_node` runs only that node. It proves the node's own configuration, and its `resolvedConfigs` show the value
  each prop resolved to. It does not run upstream nodes, so it cannot prove an `inputs.<name>` expression.
- `run_flow` runs the wiring and proves upstream-derived values.
- `execution_node_get` shows the resolved configuration of any node in a finished run.

When a search or filter unexpectedly returns nothing, look at the resolved comparison values before rewriting the
expression. See testing.md.

## Pitfalls

- **Writing before wiring.** The binding does not exist until the edge does.
- **Deriving a name from a label.** Bindings are generated; copy them from `expr_context`.
- **`&&` / `||` in a condition.** Use groups (or a boolean ternary).
- **A literal that looks like an expression.** `value: "flow.name"` stores the text `flow.name`.
- **Fallbacks that swallow real values.** `?? 0` is fine; replacing a real `0` or `false` with a default is not.
- **Assuming an omitted input closes or opens a filter.** It is compared like any value; decide and test.
- **`item` inside the per-item flow.** There it is `flow.<input>`.
- **Guessing an operation.** If it is not in `expr_operation_list`, it does not exist; restructure with a branch,
  a typed input, Set value or Run code rather than forcing the syntax.
- **Fixing syntax when the data is missing.** An empty resolved value on a valid expression is a data or wiring
  question; trace the source, then decide.
